# Development log

## 2026-12-27
- Created repository, pinned upstream schema snapshot with PROVENANCE.md, added workspace manifests, CI (Blood 0.0.23, package fetch, store cache, daily cache prune keeping newest three), hello example, AGENTS/README/DESIGN/PLAN docs.
- Merged snapshot JSON to schema/vk-api-5.199.json and built tools/vk_gen.blood: 1067 defs/569 methods -> 13 selected methods closure (211 defs) generating 173 structs, 21 enums, 13 Request structs + catalog; 5 generated-code tests pass; gates green.
- Added http package dependency; built Vk Client on pkg/http (GET method URL, access_token/v=5.199 query, percent encoding, VK error envelope parsing from HTTP 200, DECODE) with typed groups_get_long_poll_server and users_get; 5 client tests with http.Client.Stub. Suite 11 tests.
- Added VK runtime core: fsm.blood (FsmStorage/MemoryStorage, FsmStrategy UserInChat/Chat/User), events.blood (Long Poll UpdateEnvelope, MessageEvent for message_new/reply/edit, object_i64), core.blood (EventContext, HandlerOutput, Action.SendMessage, MiddlewareOutcome), filters.blood (Command/TextContains/Payload/PayloadPrefix/State/Custom + BasicFilter), dispatcher.blood (middleware chain, typed message handlers, generic update handlers, messages.send action execution, FSM persistence); 5 tests.
- Added polling.blood: build_poll_url, fetch_long_poll_server, check_long_poll (Updates/Failed), LongPollResult; 3 tests.
- Added examples/echo_bot.blood (Long Poll echo loop with env token), README feature/usage docs, CI build step for echo_bot.
- Extended generator: expanded roots to 17 methods (+messages.edit/delete/getById, groups.getMembers) -> 183 structs, 24 enums; generated typed bloodvk.api client methods with enum_query/query_join helpers; 2 generated API tests. Suite 21 tests.
