# Plan: LiveInject — User Messages Injected Into Running Agent Loop

## Overview

Extend the message queue so that messages sent by the user while the agent is
running are injected into the LLM context at each iteration boundary, rather
than being held until the run completes. The agent sees new user input without
interrupting or restarting; the user sees their messages consumed in real time.

---

## Current State

### What already exists

- **Per-session message queue** (`crates/chat/src/lib.rs:2198`): when a user
  sends a message during an active run, it is pushed to
  `message_queue: Arc<RwLock<HashMap<String, Vec<QueuedMessage>>>>`.
- **Post-run drain**: after the run completes, the queue is consumed under
  `MessageQueueMode::Followup` (one message replayed per subsequent run) or
  `MessageQueueMode::Collect` (all messages concatenated into one new run).
- **Queued message UI**: the frontend moves queued messages into a
  `#queuedMessages` tray with a "Queued" badge and a cancel button
  (`page-chat.js:903–928`). Messages are promoted back to chat on `final`
  or `error` events.
- **Cancellation**: `chat.abort` cancels the running task;
  `chat.cancel_queued` clears the in-memory queue.

### What is missing

`run_agent_loop_streaming()` (`crates/agents/src/runner.rs:1243`) has no
access to the queue. It takes all inputs by value at call time and has no
channel or shared reference through which new messages can arrive.

---

## Proposed Design

### Configuration

Add a new `MessageQueueMode` variant:

```toml
# moltis.toml
[chat]
message_queue_mode = "liveInject"   # new; existing: "followup" | "collect"
```

Under `liveInject`, the existing queue is passed (by `Arc` reference) into the
runner. At each iteration boundary the runner drains it, injects the messages
into the LLM context, and continues. Post-run drain finds the queue empty.

The existing modes are unchanged.

### Injection point

Each injection happens at the top of the agent loop, **after** the previous
iteration's `ToolCallEnd` events have been emitted and **before** the
`BeforeLLMCall` hook fires. This is the only valid API turn boundary: after
`Tool` result messages have been appended and before the next LLM call.

```
[previous iteration]
  → stream LLM
  → emit ToolCallStart / ToolCallEnd events
  → append Assistant + Tool messages to context

[injection point — top of next iteration, iteration >= 2 only]
  → drain queue
  → if messages present: push ChatMessage::User (framed + merged), emit UserInjected

  → BeforeLLMCall hook
  → stream LLM
  ...
```

**Injection is skipped on iteration 1.** On the first pass, the last message
in the conversation is the original `User` turn; appending another `User`
immediately would violate API turn-alternation rules and the framing would be
meaningless (no tools have run yet). Any messages queued during the pre-loop
setup window are simply picked up on iteration 2. If the LLM produces no tool
calls on iteration 1, those messages stay in the queue and are consumed by the
normal post-run drain (Followup or Collect behaviour unchanged).

### Merging

Multiple queued messages are merged into a single `ChatMessage::User` turn to
satisfy LLM API turn-alternation requirements. The merge format is
double-newline separation.

### Message format in context

Because injected messages were sent while tool calls were running — not after
the user saw their results — a brief framing prefix is prepended so the LLM
understands the temporal relationship:

```
[The user sent the following while your previous tool calls were running:

first message text

second message text]
```

The brackets signal metadata/framing rather than a direct user statement. The
prefix is only added when injecting (iteration >= 2 with non-empty queue); the
content is otherwise unmodified user text.

### New `RunnerEvent` variant

```rust
UserInjected { text: String }
```

One event is emitted per original queued message (before merge), so the UI can
promote each message from the tray individually with accurate ordering.

### Unsent buffer injection

Deferred. The frontend would need to push current input-box contents to the
server — a new data flow not currently present. Out of scope for this plan.

---

## Changes Required

### `crates/config/src/schema.rs`

Add variant to `MessageQueueMode`:

```rust
pub enum MessageQueueMode {
    #[default]
    Followup,
    Collect,
    LiveInject,   // new
}
```

### `crates/config/src/validate.rs`

Add `"liveInject"` to the valid string values in `check_semantic_warnings()`.

### `crates/agents/src/runner.rs`

1. Add parameter to `run_agent_loop_streaming`:
   ```rust
   live_queue: Option<Arc<RwLock<VecDeque<QueuedMessageText>>>>,
   ```
   where `QueuedMessageText` is a simple `String` (text already extracted by
   the caller).

 2. At the top of the loop, after emitting `RunnerEvent::Iteration(n)`, before
    `BeforeLLMCall`. Injection is skipped on iteration 1 (no prior tool calls;
    last message is User, not Tool):
    ```rust
    if iterations > 1 {
        if let Some(q) = &live_queue {
            let drained: Vec<String> = {
                let mut guard = q.write().await;
                guard.drain(..).collect()
            };
            if !drained.is_empty() {
                for text in &drained {
                    if let Some(cb) = on_event {
                        cb(RunnerEvent::UserInjected { text: text.clone() });
                    }
                }
                let body = drained.join("\n\n");
                let framed = format!(
                    "[The user sent the following while your previous tool calls were running:\n\n{body}]"
                );
                messages.push(ChatMessage::User {
                    content: UserContent::Text(framed),
                });
            }
        }
    }
    ```

3. Add `UserInjected { text: String }` to `RunnerEvent` enum.

### `crates/chat/src/lib.rs`

1. Add a per-session `live_queue` map alongside `message_queue`:
   ```rust
   live_queues: Arc<RwLock<HashMap<String, Arc<RwLock<VecDeque<String>>>>>>,
   ```
   Created lazily on first use; dropped after the run completes.

2. In the `chat.send()` path, when `try_acquire_owned()` fails and mode is
   `LiveInject`: push the extracted message text to `live_queues[session_key]`
   in addition to (or instead of) the deferred queue entry. The deferred entry
   is still needed for the UI `queued` broadcast.

3. In `run_with_tools()`: if mode is `LiveInject`, create or retrieve the
   session's `live_queue` arc and pass it into `run_agent_loop_streaming()`.
   After the run, remove the entry from `live_queues`.

4. In the `event_forwarder` task: handle `RunnerEvent::UserInjected { text }`
   → broadcast `{ state: "user_injected", text }`.

### `crates/web/src/assets/js/websocket.js`

Add to `chatHandlers`:
```js
user_injected: handleChatUserInjected,
```

Implement `handleChatUserInjected(p)`: locate the message in the
`#queuedMessages` tray by matching text and promote it to the main chat at the
current position, removing the "Queued" badge.

### `crates/web/src/assets/js/page-chat.js`

Adjust `moveFirstQueuedToChat()` (currently called on `final`) to be a no-op
for messages that were already promoted via `user_injected`. Guard against
double-promotion.

---

## Key Files Summary

| File | Change |
|------|--------|
| `crates/config/src/schema.rs` | Add `LiveInject` variant |
| `crates/config/src/validate.rs` | Register `"liveInject"` string |
| `crates/agents/src/runner.rs` | Add `live_queue` param; drain + inject at iteration top; add `UserInjected` event |
| `crates/chat/src/lib.rs` | Add `live_queues` map; feed it on `chat.send()`; pass to runner; handle new event |
| `crates/web/src/assets/js/websocket.js` | Add `user_injected` handler |
| `crates/web/src/assets/js/page-chat.js` | Guard tray promotion against double-move |

---

## Implementation Order

1. `schema.rs` + `validate.rs` — add `LiveInject` variant (trivial, unblocks everything)
2. `runner.rs` — add `live_queue` parameter and injection logic (core change, testable in isolation)
3. `chat/src/lib.rs` — wire `live_queues`, feed on send, pass into runner, broadcast new event
4. `websocket.js` + `page-chat.js` — `user_injected` UI handler and tray promotion guard
5. Integration test: send two messages mid-run, verify both appear in LLM context and tray is cleared

---

## Testing

### Existing infrastructure

**Runner (`crates/agents/src/runner.rs:1858`):**
- Mock providers are hand-written `LlmProvider` impls with an `AtomicUsize`
  call counter. Call 0 returns tool calls; call 1 returns final text. This
  pattern is used in ~15 tests and is directly reusable.
- `on_event` collection: every test that checks events uses an inline
  `Arc<Mutex<Vec<RunnerEvent>>>` + closure. No shared helper exists yet.
- No existing tests involve mid-run message injection.

**Chat (`crates/chat/src/lib.rs:7511`):**
- `queue_enqueue_and_drain` (line 8713) — basic queue mechanics
- `followup_drain_sends_only_first_and_requeues_rest` (line 8807) — drain
  logic being adapted for LiveInject
- `queue_collect_concatenates_texts` (line 8739) — `"\n\n"` join already
  tested; LiveInject reuses the same merge
- `same_session_runs_are_serialized` (line 8523) — semaphore model confirmed
- `abort_releases_permit` (line 8564) — confirms abort drops permit while live
  queue reference is held

The one integration-style test (`explicit_sh_bypasses_provider_and_executes_directly`,
line 8326) builds a real `LiveChatService` and calls `chat.send()`. The new
integration test follows the same shape.

### New test helpers

Two helpers to add alongside the new tests, reusable across the suite:

1. **`collect_events()`** — extracts the `Arc<Mutex<Vec<RunnerEvent>>>` +
   `OnEvent` closure boilerplate into a helper returning
   `(OnEvent, impl Fn() -> Vec<RunnerEvent>)`.

2. **`CapturingProvider`** — a mock provider that records the full
   `messages: Vec<ChatMessage>` it receives on each call, alongside the
   existing `AtomicUsize` counter. This is the key missing piece: without it
   there is no way to assert that injected messages actually reached the LLM
   with the correct framing and position.

### New tests

**Runner unit tests (no I/O):**

| Test | Asserts |
|------|---------|
| `test_live_inject_single_message_between_iterations` | One queued message appears as a `User` turn after `Tool` results; `UserInjected` event emitted; framing prefix present |
| `test_live_inject_multiple_messages_merged` | Three queued messages arrive as one `User` turn with `"\n\n"` separators inside the framing prefix |
| `test_live_inject_skipped_on_iteration_one` | Queue is non-empty but iteration == 1; no `User` turn injected, no `UserInjected` event |
| `test_live_inject_empty_queue_is_noop` | Queue exists but is empty; behaviour identical to `None` queue |
| `test_live_inject_none_queue_skips_injection` | `live_queue: None`; existing multi-iteration behaviour unchanged (backwards compat) |

**Chat unit tests (queue mechanics):**

| Test | Asserts |
|------|---------|
| `test_live_inject_mode_deserializes` | `"liveInject"` deserialises from TOML to `MessageQueueMode::LiveInject` |
| `test_live_queue_drained_at_iteration_not_after_run` | Queue is empty before the run completes (vs. Followup where it is consumed after) |

---

## Verification

1. `cargo test -p moltis-agents` — existing runner tests pass
2. `cargo test -p moltis-chat` — queue tests pass
3. `cargo +nightly clippy` — no warnings
4. Manual: start a long-running agent task, send two messages while it runs,
   verify both appear in the chat (not the tray) before the run completes
5. Manual: messages arrive at the LLM as a single merged User turn between
   tool result messages — confirm in `raw_llm_responses` debug output
6. Manual: mode `followup` and `collect` are completely unaffected
7. Manual: `chat.cancel_queued` still clears pending messages in `liveInject` mode
