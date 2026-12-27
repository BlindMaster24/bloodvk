# bloodvk roadmap

Status legend: [x] done, [~] in progress, [ ] pending.

## Phase 1 — Schema and code generation
- [x] 1.1 Repo scaffold, CI and pinned VK API JSON schema snapshot (VKCOM/vk-api-schema, API 5.199, MIT).
- [~] 1.2 Blood schema reader over derived vk-api-5.199.json: 1067 definitions, 569 methods; closure for 13 selected methods selects 211 definitions with 0 missing.
- [~] 1.3 Deterministic generator: 173 structs (allOf merged, required bools, refs, arrays, enums, maps/JSON fallback for multi-type/oneOf), 21 string enums, 13 typed Request structs and operation catalog with primary/all response types; error model and multi-type unions pending.
- [~] 1.4 JSON roundtrip tests for long-poll server object, user optional fields, enum wire names, request structs and 13-method catalog (5 tests) plus hello (1 test).

## Phase 2 — Transport and API client
- [~] 2.1 HTTP client core on pkg/http: method URL, access_token+v=5.199 query, percent-encoded params, timeouts; typed groups.getLongPollServer/users.get; token redaction/error msgs and rate backoff pending.
- [~] 2.2 VkClientError enum (Api code/message/captcha_sid, Transport, BadResponse, Decode), error envelope parsing from HTTP 200; execute batching/backoff pending.
- [ ] 2.3 Typed Client/call helpers for core sections: users, groups, messages, photos, docs, boards, wall, friends, likes.

## Phase 3 — Community bots: Long Poll and Callback
- [ ] 3.1 groups.getLongPollServer/getLongPollSettings/setLongPollSettings wrappers.
- [~] 3.2 UpdateEnvelope for Long Poll/Callback events + typed MessageEvent for message_new/reply/edit + object_i64 helpers; remaining VK event models and ts/key refresh loop pending.
- [ ] 3.3 Callback API webhook: verification code, secret check, event parsing, confirmation response.
- [~] 3.4 Dispatcher core: middleware chain, typed message handlers, generic update handlers, filters (Command/TextContains/Payload/PayloadPrefix/State/Custom), EventContext, Action.SendMessage via messages.send, FSM MemoryStorage persistence; 5 tests; attachments filters/scenes/state middleware pending.

## Phase 4 — Messaging utilities
- [ ] 4.1 Keyboards (inline, reply, one_time, keyboard buttons) and button payload/url/location/vkpay/callback builders.
- [ ] 4.2 Attachments builders (photo, doc, audio, video, poll, link, market, graffiti, sticker) and message templates.
- [ ] 4.3 Upload flows: photos.getMessagesUploadServer, photos.saveMessagesPhoto, docs.getMessagesUploadServer, docs.save, upload CDN POST.
- [ ] 4.4 Random id generator, message forwarding helpers, mention/payload parsing, track/clicker links.

## Phase 5 — FSM, test world and release
- [ ] 5.1 Storage contract + Memory and SQLite storages; user/chat/peer strategies; scenes.
- [ ] 5.2 Offline test helpers (fake VK API server/client stub, update builders, call log).
- [ ] 5.3 Examples (echo long poll, keyboard, attachment upload, callback webhook), API docs, CHANGELOG, tag v0.1.0, awesome-blood entry.
