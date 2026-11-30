# Changelog

## [1.8.2](https://github.com/Bria-AI/bria-skill/compare/v1.8.1...v1.8.2) (2026-11-30)


### Bug Fixes

* **skills:** Upscale Exact's output limit is the API's 70 MP ([#102](https://github.com/Bria-AI/bria-skill/issues/102)) ([3f703a9](https://github.com/Bria-AI/bria-skill/commit/3f703a9b9b6e6cd796a63480ed66ed04ab94fec9))

## [1.8.1](https://github.com/Bria-AI/bria-skill/compare/v1.8.0...v1.8.1) (2026-11-30)


### Bug Fixes

* **skills:** Upscale Exact output up to 72 MP ([#100](https://github.com/Bria-AI/bria-skill/issues/100)) ([9808ce9](https://github.com/Bria-AI/bria-skill/commit/9808ce9ba176967238395f2e5a99b6525b7456c1))

## [1.8.0](https://github.com/Bria-AI/bria-skill/compare/v1.7.0...v1.8.0) (2026-11-30)


### Features

* **skills:** upscale with Bria Upscale Exact on /v2/image/upscale/exact ([#98](https://github.com/Bria-AI/bria-skill/issues/98)) ([1f285b0](https://github.com/Bria-AI/bria-skill/commit/1f285b0a882337899f34ab0a3f6879c0d376e1e5))

## [1.7.0](https://github.com/Bria-AI/bria-skill/compare/v1.6.2...v1.7.0) (2026-10-21)


### Features

* **skills:** add Fibo 2 style to image generate ([#95](https://github.com/Bria-AI/bria-skill/issues/95)) ([a5373b4](https://github.com/Bria-AI/bria-skill/commit/a5373b4e44dc1a4c0b753ce61b7a11ab09092e96))

## [1.6.2](https://github.com/Bria-AI/bria-skill/compare/v1.6.1...v1.6.2) (2026-10-20)


### Bug Fixes

* **skills:** list Fibo 2's 21 aspect ratios for generate and multi-image edit ([#93](https://github.com/Bria-AI/bria-skill/issues/93)) ([184a837](https://github.com/Bria-AI/bria-skill/commit/184a8379436b38fecf578471339978ef2f3c3f48))

## [1.6.1](https://github.com/Bria-AI/bria-skill/compare/v1.6.0...v1.6.1) (2026-10-14)


### Bug Fixes

* **erase:** context aware by default in the skill and helpers ([#89](https://github.com/Bria-AI/bria-skill/issues/89)) ([f89ec38](https://github.com/Bria-AI/bria-skill/commit/f89ec383a966d654e87b63eea7589c74031fcbd8))

## [1.6.0](https://github.com/Bria-AI/bria-skill/compare/v1.5.1...v1.6.0) (2026-10-14)


### Features

* **erase:** context aware and pixel perfect modes ([#87](https://github.com/Bria-AI/bria-skill/issues/87)) ([c314bdc](https://github.com/Bria-AI/bria-skill/commit/c314bdc2835f3bf796efb276a1cc99f28375b0e5))

## [1.5.1](https://github.com/Bria-AI/bria-skill/compare/v1.5.0...v1.5.1) (2026-10-11)


### Bug Fixes

* **remove-background:** guided 404 means unavailable, not "not enabled yet" ([#85](https://github.com/Bria-AI/bria-skill/issues/85)) ([bc8550f](https://github.com/Bria-AI/bria-skill/commit/bc8550f8e5e15c858b265947f7dde945c5f69f78))

## [1.5.0](https://github.com/Bria-AI/bria-skill/compare/v1.4.1...v1.5.0) (2026-10-09)


### Features

* AG-204 ([#83](https://github.com/Bria-AI/bria-skill/issues/83)) ([5172718](https://github.com/Bria-AI/bria-skill/commit/5172718046494f3f3cbda661076a5d8e9444f854))

## [1.4.1](https://github.com/Bria-AI/bria-skill/compare/v1.4.0...v1.4.1) (2026-10-04)


### Bug Fixes

* **skills:** state the 2048 px ceiling, and stop matching on the number ([#81](https://github.com/Bria-AI/bria-skill/issues/81)) ([321161e](https://github.com/Bria-AI/bria-skill/commit/321161e41a543f4fe4d362cd95242c451b8d2911))

## [1.4.0](https://github.com/Bria-AI/bria-skill/compare/v1.3.9...v1.4.0) (2026-09-30)


### Features

* ad-resize skill ([#80](https://github.com/Bria-AI/bria-skill/issues/80)) ([c7863ac](https://github.com/Bria-AI/bria-skill/commit/c7863acc7b69ec3d1021db60b1e4bcf7f056b6f1))
* product-holding-and-virtual-tryon-skills ([#70](https://github.com/Bria-AI/bria-skill/issues/70)) ([71ee22b](https://github.com/Bria-AI/bria-skill/commit/71ee22bf492df8e67f6e602b2a783667a75138d9))

## [1.3.9](https://github.com/Bria-AI/bria-skill/compare/v1.3.8...v1.3.9) (2026-09-28)


### Bug Fixes

* correct repository org case for provenance ([#76](https://github.com/Bria-AI/bria-skill/issues/76)) ([7be4ca0](https://github.com/Bria-AI/bria-skill/commit/7be4ca0919f16ab59e238514e5dac38edf208f52))

## [1.3.8](https://github.com/Bria-AI/bria-skill/compare/v1.3.7...v1.3.8) (2026-09-28)


### Bug Fixes

* delayer the ad via /v2/ads/delayer, the path that serves JSON ([b08a855](https://github.com/Bria-AI/bria-skill/commit/b08a855e288f801a28ed21ec9c00a2ee25fdff7e))
* delayer the ad via /v2/ads/delayer, the path that serves JSON ([5b70ec6](https://github.com/Bria-AI/bria-skill/commit/5b70ec639be0d8c469b2b2ba25dc18a9cfb3f8c4))
* make a red publish job mean the publish actually failed ([#72](https://github.com/Bria-AI/bria-skill/issues/72)) ([eda60ef](https://github.com/Bria-AI/bria-skill/commit/eda60effa923c27b9e12cc8b71172186cd4f8639))
