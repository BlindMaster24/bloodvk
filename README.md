# bloodvk

VK API framework for the Blood programming language, generated from a pinned snapshot of the VK API JSON Schema (VK API 5.199, VKCOM/vk-api-schema).

`v0.1.0` (pre-alpha). See [CHANGELOG.md](CHANGELOG.md). See [docs/PLAN.md](docs/PLAN.md) and [docs/DESIGN.md](docs/DESIGN.md).

## Features implemented

- Schema pipeline: pinned `schema/vk-api-schema/` snapshot, merged `schema/vk-api-5.199.json`, Blood-native `tools/vk_gen.blood`.
- Generated models for a 13-method bot/client closure: 173 structs (allOf inheritance merged, required bools, refs, arrays, maps/JSON fallback), 21 string enums with wire names, 13 typed Request structs and the operation catalog with primary/all response types.
- HTTP client on `pkg/http`: method URL `https://api.vk.com/method/{method}`, `access_token` + `v=5.199` query, percent-encoded params, VK error envelope parsing from HTTP 200 (`VkClientError`), typed helpers (`groups_get_long_poll_server`, `users_get`).
- Long Poll helpers: `fetch_long_poll_server`, `build_poll_url`, `check_long_poll` with `Updates`/`Failed` outcomes.
- aiogram-like runtime: `Dispatcher` with middleware chain, typed message handlers (`message_new`/`message_reply`/`message_edit`) and generic update handlers, filters (`Command`, `TextContains`, `Payload`, `PayloadPrefix`, `State`, `Custom`), `EventContext`, `Action.SendMessage` via `messages.send`, FSM service with in-memory storage and `FsmChange`.

- Long Poll state machine + poll_and_dispatch_once, Callback API parsing/secret/confirmation/handle_callback, message_event answers, arbitrary Action.Call, rich filters (attachments, from/peer ids), message helpers (send/edit/delete/history/by-id/reply/execute/activity), 40+ tests.

## Layout

- `src/` library sources; `src/generated/` generated models/enums/requests/catalog (do not edit by hand).
- `schema/` pinned upstream snapshot, merged JSON and PROVENANCE.md.
- `tools/` Blood-native VK schema generator.
- `tests/`, `examples/`, `docs/`.

## Quick start

```sh
blood check
blood test
blood lint
blood build bloodvk.examples.hello.main -o hello
./hello
blood build bloodvk.examples.echo_bot.main -o echo_bot
VK_GROUP_TOKEN=... VK_GROUP_ID=... ./echo_bot
```

## Minimal bot

```blood
let client = bloodvk.Client.new(token)
let d = bloodvk.dispatcher.Dispatcher.new()
d.on_message(bloodvk.filters.MessageFilter.Command { name: "start" }, on_start)
let srv = bloodvk.fetch_long_poll_server(client, group_id)?
match bloodvk.check_long_poll(srv.server, srv.key, srv.ts, 25i64, 2i64)? {
    .Updates { ts, updates } => { /* create dispatcher updates */ }
    .Failed { code } => { /* refresh server on 1/2/3 */ }
}
```

## References

- VK API schema: https://github.com/VKCOM/vk-api-schema (MIT)
- VK API docs: https://dev.vk.com/en/api
- Bots Long Poll API: https://dev.vk.com/en/api/bots-long-poll/getting-started
- Callback API: https://dev.vk.com/en/api/callback/getting-started
- Community bots kernel: https://dev.vk.com/en/api/bots/getting-started

## License

MIT (project code); upstream schema snapshot keeps its own license (see `schema/PROVENANCE.md`).
