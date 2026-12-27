# Development log

## 2026-12-27
- Created repository, pinned upstream schema snapshot with PROVENANCE.md, added workspace manifests, CI (Blood 0.0.23, package fetch, store cache, daily cache prune keeping newest three), hello example, AGENTS/README/DESIGN/PLAN docs.
- Merged snapshot JSON to schema/vk-api-5.199.json and built tools/vk_gen.blood: 1067 defs/569 methods -> 13 selected methods closure (211 defs) generating 173 structs, 21 enums, 13 Request structs + catalog; 5 generated-code tests pass; gates green.
