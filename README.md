# exact-spike

Spike: build Expo Exact `apps/hello` (web + Android) on GitHub CI at pinned
`expo/exact` SHA `cf1e9ecc0d4daeab4d8885ff78cb083fc08897a9` (2026-12-27) and
compare with TenunJS. Spike only — no adoption decision, no deploy.

Workflow: `.github/workflows/spike.yml` (clone pinned Exact, bun install,
cargo install CLI, `exact setup`, hello check + deliberate error, static web
build, Android build, artifacts + sizes in step summary).

Results: pending first CI run.
