# Changelog

## [Unreleased]

- Upgraded pinned Blood toolchain to 0.0.28: workspace.blood, package.lock at commit c3b7430d145ebedb7248e0b92a86780d14c8c211, CI setup-blood pin; no OpenSSL backend usage (tls.Unaudited remains), docs and resource metadata synced; check/test/lint/build green.

- Upgraded to Blood 0.0.27: package.lock at commit 635fdfc3b31d, CI setup-blood pin, `source: .Blood` root Grants, direct `tls` dependency with `tls.Unaudited` in examples/echo_bot.blood, examples direct `http` dependency; 57 tests pass with check/lint/build green.

- send_attachment helper and roadmap/changelog refresh.

## [0.1.0] - 2026-12-27

First public pre-alpha release, on Blood 0.0.23.

### Added
- Pinned VK API JSON Schema snapshot (VKCOM/vk-api-schema commit 333481bd, VK API 5.199, MIT) and derived merged schema/vk-api-5.199.json with PROVENANCE.
- Blood-native VK schema generator (tools/vk_gen.blood): closure for 17 selected methods -> 183 structs, 24 string enums, 17 Request structs, 17 typed bloodvk.api client functions and operation catalog with all response variants (messages.edit/delete/getById, messages.send/sendMessageEventAnswer/getHistory/getConversationMembers, groups.getById/getLongPollServer/getLongPollSettings/setLongPollSettings/getMembers, users.get, photos.getMessagesUploadServer/saveMessagesPhoto, docs.getMessagesUploadServer/save).
- HTTP client on pkg/http: GET method URL https://api.vk.com/method/{method}, access_token + v=5.199 query, percent-encoded params, error envelope parsing from HTTP 200 (VkClientError Api/Transport/BadResponse/Decode), typed helpers groups_get_long_poll_server/users_get.
- Long Poll helpers: fetch_long_poll_server, build_poll_url, check_long_poll (Updates/Failed).
- aiogram-like runtime: Dispatcher with middleware chain, typed MessageEvent handlers (message_new/reply/edit) and generic UpdateHandler, filters (Command, TextContains, Payload, PayloadPrefix, State, Custom, BasicFilter), EventContext, Action.SendMessage via messages.send, FSM FsmStorage/MemoryStorage/FsmStrategy/FsmChange.
- Keyboard/attachment helpers: inline_keyboard, reply_keyboard, keyboard_add_row, button_callback(+color), button_link, button_location, button_vkpay, render_keyboard, attachment_photo/doc, join_attachments.
- Examples: hello and echo_bot (Long Poll with server refresh on failed 1/2/3); CI builds both.
- 23 meaningful tests.

### Known limitations (post-0.1.0)
Only the 17 selected methods are generated (remaining VK API can be called with Client.call); remaining event models, Callback API webhook server/secret verification, execute batching/rate backoff, upload helpers, SQLite FSM and scenes remain on docs/PLAN.md.
