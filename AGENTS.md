# bloodvk agent guide

VK API framework for the Blood programming language. The root package is the `bloodvk` library, `examples/` is the runnable member, and `tools/` holds schema generators.

## Layout
- `src/` — hand-written library sources.
- `src/generated/` — generated types and methods (never edit by hand).
- `schema/` — pinned upstream schema snapshot and PROVENANCE.md.
- `tools/` — schema parser and generator.
- `tests/`, `docs/`, `examples/`.

## Conventions
- No simplifications: implement the complete, correct design; never trade correctness, safety, or coverage for brevity. Defer only with an entry in `docs/PLAN.md`.
- Zero `std.Unsafe`; explicit `needs`/`fails`; pure transforms and IO at edges.
- Write `pub` on exported items and fields, `priv` on hidden ones.
- Tests must be meaningful and assert observable behavior; include malformed-input and error-path tests. No placeholder tests.
- Run `blood check`, `blood test`, `blood lint` before each commit; keep `docs/DEVLOG.md` updated with why and verification.
- Commit often in small ordered commits; prefer English in code, comments and docs.
