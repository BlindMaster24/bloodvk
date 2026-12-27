# VK API schema provenance

- Upstream: https://github.com/VKCOM/vk-api-schema
- Commit: 333481bd082ad747d4873ef4a77f9247097eeef0
- License: MIT (see `vk-api-schema/LICENSE`).
- Snapshot: JSON schema files under `schema/vk-api-schema/` copied verbatim; upstream shell scripts and package metadata were intentionally excluded so repo tooling stays Blood-native.
- Fetched: 2026-12-27.
- Derived data: `schema/vk-api-5.199.json` merges the snapshot's objects/responses definitions and methods (sorted keys) into one JSON file for Blood-native `std.json` tooling; the per-section JSON snapshot stays canonical.
