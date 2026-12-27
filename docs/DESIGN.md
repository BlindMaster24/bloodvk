# bloodvk design

- Shared principles: explicit typed models, zero `std.Unsafe`, pure transforms/parsers and IO at edges, deterministic code generation with pinned schema provenance.
- Generated code lives in `src/generated/` and is reproducible from the snapshot in `schema/`.
- Test strategy: meaningful behavior tests, reference vectors for crypto/codecs, malformed-input tests, local HTTP server or stub tests, golden/fixture tests for generated codecs.

## References
- VK API schema: https://github.com/VKCOM/vk-api-schema (MIT)
- VK API docs: https://dev.vk.com/en/api
- Bots Long Poll API: https://dev.vk.com/en/api/bots-long-poll/getting-started
- Callback API: https://dev.vk.com/en/api/callback/getting-started
- Community bots kernel: https://dev.vk.com/en/api/bots/getting-started
