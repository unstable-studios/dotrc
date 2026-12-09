# Changelog

## [1.3.1](https://github.com/unstable-studios/dotrc/compare/dotrc-worker-v1.3.0...dotrc-worker-v1.3.1) (2026-12-09)


### Bug Fixes

* **deps:** update npm (patch/minor) — all together ([#81](https://github.com/unstable-studios/dotrc/issues/81)) ([33181ae](https://github.com/unstable-studios/dotrc/commit/33181aef7c82202f3c8ac7229f4278596e659692))

## [1.3.0](https://github.com/unstable-studios/dotrc/compare/dotrc-worker-v1.2.0...dotrc-worker-v1.3.0) (2026-02-09)


### Features

* **server:** implement self-hosted Rust HTTP server ([#74](https://github.com/unstable-studios/dotrc/issues/74)) ([483188d](https://github.com/unstable-studios/dotrc/commit/483188dd583f9e0800ab8b153bd3bdbeb9899edc))
* **worker:** add integration test suite with miniflare ([#68](https://github.com/unstable-studios/dotrc/issues/68)) ([a56f0f4](https://github.com/unstable-studios/dotrc/commit/a56f0f4c50a55f5964c8c69f667802af3c98a41c))
* **worker:** add structured logging, request IDs, and performance index ([#70](https://github.com/unstable-studios/dotrc/issues/70)) ([d78ef50](https://github.com/unstable-studios/dotrc/commit/d78ef503297e5fd98c21795f00ebde3c0cc5545d))
* **worker:** implement Slack integration adapter ([#73](https://github.com/unstable-studios/dotrc/issues/73)) ([2ae5164](https://github.com/unstable-studios/dotrc/commit/2ae5164a489cfa594b5594227a5d7971df97c95b))
* **worker:** security hardening for production readiness ([#69](https://github.com/unstable-studios/dotrc/issues/69)) ([93e161e](https://github.com/unstable-studios/dotrc/commit/93e161eea956f26c2a6fb5deeee0b8ceef388e08))

## [1.2.0](https://github.com/unstable-studios/dotrc/compare/dotrc-worker-v1.1.0...dotrc-worker-v1.2.0) (2026-02-09)


### Features

* **worker:** implement R2 storage, attachment endpoints, and batch API ([#66](https://github.com/unstable-studios/dotrc/issues/66)) ([65ba6bb](https://github.com/unstable-studios/dotrc/commit/65ba6bb84915048c03cc8c58ca2a3ce0c2c3d36e))

## [1.1.0](https://github.com/unstable-studios/dotrc/compare/dotrc-worker-v1.0.0...dotrc-worker-v1.1.0) (2026-02-09)


### Features

* **worker:** implement access grant API endpoints ([#56](https://github.com/unstable-studios/dotrc/issues/56)) ([6126912](https://github.com/unstable-studios/dotrc/commit/6126912bbd545cde3e3b2318eca3167171cfc31e))
* **worker:** implement lazy user/scope auto-creation ([#54](https://github.com/unstable-studios/dotrc/issues/54)) ([d970f8f](https://github.com/unstable-studios/dotrc/commit/d970f8fe6a197ca27a625472dd0f5183a8d3f28b))
* **worker:** implement link creation API endpoints ([#57](https://github.com/unstable-studios/dotrc/issues/57)) ([b691cf7](https://github.com/unstable-studios/dotrc/commit/b691cf736cccb43a5d2e07110e51ae7ab6d26399))

## [1.0.0](https://github.com/unstable-studios/dotrc/compare/dotrc-worker-v0.3.0...dotrc-worker-v1.0.0) (2025-12-23)


### ⚠ BREAKING CHANGES

* implement trusted auth via providers ([#20](https://github.com/unstable-studios/dotrc/issues/20))

### Features

* **core:** add DotRC error types ([#18](https://github.com/unstable-studios/dotrc/issues/18)) ([34b020f](https://github.com/unstable-studios/dotrc/commit/34b020fcca87ec5c5d7f3bb31dac2eba32ed0d65))
* Implement persistence layer for dotrc-worker with D1 and R2 storage ([#29](https://github.com/unstable-studios/dotrc/issues/29)) ([1ce5d27](https://github.com/unstable-studios/dotrc/commit/1ce5d27cbb913c0a9cd108bd782c5aa611160ca9))
* implement trusted auth via providers ([#20](https://github.com/unstable-studios/dotrc/issues/20)) ([b82b2d1](https://github.com/unstable-studios/dotrc/commit/b82b2d1c8bcb33f3b1cb3e57fcd5ff1c8da43416))
* **wasm:** implement JSON-based WASM bindings ([#5](https://github.com/unstable-studios/dotrc/issues/5)) ([fb047b2](https://github.com/unstable-studios/dotrc/commit/fb047b2201f843d6539d21a066d88324a4dac10f))
* **worker:** implement jwt verification in worker ([#23](https://github.com/unstable-studios/dotrc/issues/23)) ([a8f1aed](https://github.com/unstable-studios/dotrc/commit/a8f1aed35f064359dcff8d47136bb18eeca22b70))
* **worker:** implement worker layer ([#7](https://github.com/unstable-studios/dotrc/issues/7)) ([8d9734d](https://github.com/unstable-studios/dotrc/commit/8d9734d96696d925355a988ad7e45c7daabb03f6))


### Documentation

* bootstrap release-please ([#3](https://github.com/unstable-studios/dotrc/issues/3)) ([f6fdcc2](https://github.com/unstable-studios/dotrc/commit/f6fdcc27cba1421f2c2c196c874020b5a5c761f9))

## [0.3.0](https://github.com/unstable-studios/dotrc/compare/dotrc-worker-v0.2.0...dotrc-worker-v0.3.0) (2025-12-22)


### ⚠ BREAKING CHANGES

* implement trusted auth via providers ([#20](https://github.com/unstable-studios/dotrc/issues/20))

### Features

* **core:** add DotRC error types ([#18](https://github.com/unstable-studios/dotrc/issues/18)) ([34b020f](https://github.com/unstable-studios/dotrc/commit/34b020fcca87ec5c5d7f3bb31dac2eba32ed0d65))
* implement trusted auth via providers ([#20](https://github.com/unstable-studios/dotrc/issues/20)) ([b82b2d1](https://github.com/unstable-studios/dotrc/commit/b82b2d1c8bcb33f3b1cb3e57fcd5ff1c8da43416))

## [0.2.0](https://github.com/unstable-studios/dotrc/compare/dotrc-worker-v0.1.0...dotrc-worker-v0.2.0) (2025-12-21)


### Features

* **wasm:** implement JSON-based WASM bindings ([#5](https://github.com/unstable-studios/dotrc/issues/5)) ([fb047b2](https://github.com/unstable-studios/dotrc/commit/fb047b2201f843d6539d21a066d88324a4dac10f))
* **worker:** implement worker layer ([#7](https://github.com/unstable-studios/dotrc/issues/7)) ([8d9734d](https://github.com/unstable-studios/dotrc/commit/8d9734d96696d925355a988ad7e45c7daabb03f6))

## [0.1.0](https://github.com/unstable-studios/dotrc/compare/dotrc-worker-v0.1.0...dotrc-worker-v0.1.0) (2025-12-21)


### Documentation

* bootstrap release-please ([#3](https://github.com/unstable-studios/dotrc/issues/3)) ([f6fdcc2](https://github.com/unstable-studios/dotrc/commit/f6fdcc27cba1421f2c2c196c874020b5a5c761f9))

## 0.1.0 (2025-12-20)

### Features

- First release using release-please
- Cloudflare Workers adapter (placeholder)
