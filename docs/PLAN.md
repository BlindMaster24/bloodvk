# bloodvk roadmap

Status: v0.1.0 released; active development on Blood 0.0.25. [x] done, [~] partial, [ ] pending.

## Done
- Pinned VK API 5.199 schema snapshot and generator for 17 method roots (183 structs, 24 enums, 17 typed api funcs, catalog).
- Client with error envelope parsing, percent-encoded params, typed helpers and generated api methods.
- Long Poll: check_long_poll, LongPollState, poll_once with failed 1/2/3 refresh, poll_and_dispatch_once.
- Callback API: parse_callback secret validation, confirmation responses, envelope conversion, handle_callback webhook helper.
- Runtime: Dispatcher middleware, typed/generic handlers, FSM MemoryStorage, rich filters, Action.SendMessage/Call + helpers.
- Messages/events: send_text/send_keyboard/send_reply/edit_text/delete_message/get_by_id/get_history/execute/set_activity, message_event parsing + answer_event, message text/payload helpers, keyboards/buttons/attachments.
- 40+ tests; CI pinned to Blood v0.0.25.

## Next
- [ ] More event models (group_join/leave, wall/photo/like events).
- [ ] Callback API HTTP server helper and secret rotation.
- [ ] Photo/doc upload multipart flows.
- [ ] SQLite FSM storage, scenes, rate limiting/backoff.
