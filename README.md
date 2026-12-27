# bloodvk

VK API framework for Blood with generated API models/methods, Long Poll bots and Callback API support.

Work in progress toward `v0.1.0`. See [docs/PLAN.md](docs/PLAN.md) and [docs/DESIGN.md](docs/DESIGN.md).

## Layout
- `src/` library sources, `src/generated/` generated code, `schema/` pinned schema snapshot, `tools/` generator, `tests/`, `docs/`, `examples/`.

## Quick start
```sh
blood check
blood test
blood lint
blood build bloodvk.examples.hello.main -o hello
./hello
```

## References
- VK API schema: https://github.com/VKCOM/vk-api-schema (MIT)
- VK API docs: https://dev.vk.com/en/api
- Bots Long Poll API: https://dev.vk.com/en/api/bots-long-poll/getting-started
- Callback API: https://dev.vk.com/en/api/callback/getting-started
- Community bots kernel: https://dev.vk.com/en/api/bots/getting-started

## License
MIT (project code); upstream schema snapshots keep their own licenses (see `schema/PROVENANCE.md`).
