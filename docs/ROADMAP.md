# bloodvk versioning roadmap (target 1.0)

Policy: Semantic Versioning; pre-1.0 breaking changes require CHANGELOG migration notes; 1.0.0 freezes public API.

Current surface: v0.1.0 released (17 generated method roots, 183 structs, 24 enums, 53+ meaningful tests; ~112 public fn declarations).

| Version | Theme | Scope | Exit criteria |
| --- | --- | --- | --- |
| 0.1.0 (released) | Foundation | Schema snapshot, generator, client, Long Poll, Callback API, dispatcher/filters/FSM, builders | Green CI, release |
| 0.2.0 | Core API expansion | Expand roots to ~60 methods (messages/groups/users/wall/photos/docs/friends), ~600 structs, typed event models, upload flows, +30 tests | >=85 tests; regenerated code compiles |
| 0.3.0 | Production bot | Callback API server helper + secret rotation, SQLite FSM/scenes, rate limiting/backoff/execute batching, +25 tests | >=110 tests |
| 0.4.0 | Full targeted API | Full closure of targeted VK API 5.199 surface, docs/examples/bench, fuzz/property tests, +20 tests | >=130 tests |
| 1.0.0 | API freeze | Public API audit, docs/migration, security review, CI matrix | No roadmap blocker; >=140 tests; release approved |

Release gate for every tag: blood check/test/lint clean, examples build, CI green, CHANGELOG + DEVLOG updated, tag/release published.
