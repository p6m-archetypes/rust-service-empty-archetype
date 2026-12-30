# What this archetype renders

This archetype is a platform overlay: it retrofits an existing Rust application with the p6m
platform layer (Dockerfiles, a Tiltfile, CI workflows and Kubernetes manifests) and generates no
project. This page states what every render guarantees. Each claim below is an anchor that a proof
in `proofs/platform_layer.prova.lua` covers, and CI runs `prova attest` (every claim proven) and
`prova specs backfill` (every proof backed by a claim).

The overlay standards (E1 to E7) are the `prova-p6m-standards` package's claims, held by
`proofs/overlay.prova.lua`. They aren't restated here.

<!-- claim: platform-layer-only -->
A render, for REST or for gRPC with resources, lays down the platform layer: a `.dockerignore`, a
`Tiltfile`, the local and production Dockerfiles under `.platform/docker`, and the build workflow.
It writes none of the application's own files: no `Cargo.toml`, README, top-level Dockerfile,
`.justfile`, `src/` or `crates/`.

<!-- claim: fully-rendered -->
No template marker survives a render, in any file or path.

<!-- claim: manifests-parse -->
Every Kubernetes manifest under `.platform/kubernetes`, and every workflow under
`.github/workflows`, parses as YAML.
