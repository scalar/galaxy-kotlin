# Changelog

## [0.4.0](https://github.com/scalar/galaxy-kotlin/compare/v0.3.0...v0.4.0) (2026-12-11)


### ⚠ BREAKING CHANGES

* **api:** 2 breaking changes to the SDK surface.
    - request-shape `post /celestial-bodies body|Satellite.orbit` — untyped in before, typed in the other (review: direction-dependent; read the hunk)
    - response-shape `post /celestial-bodies→|Satellite.orbit` — untyped in before, typed in the other (review: direction-dependent; read the hunk)

### Features

* **api:** update SDK surface (4 changes) ([7a8f742](https://github.com/scalar/galaxy-kotlin/commit/7a8f742e74e099601f1eccbbbd8ecf4f0bfe2048))


### Chores

* **api:** update generated SDK content ([7a4faca](https://github.com/scalar/galaxy-kotlin/commit/7a4facabec23e4b50fd8dc042fec8f9086304704))

## [0.3.0](https://github.com/scalar/galaxy-kotlin/compare/v0.2.0...v0.3.0) (2026-11-25)


### ⚠ BREAKING CHANGES

* **api:** 2 breaking changes to the SDK surface.
    - Response of `planets.list` changed from `paginated_resource` to an unnamed `application/json` body.
    - Removed schema `paginated_resource`.
* **api:** 5 breaking changes to the SDK surface.
    - Removed operation `planets.listAllData` (`GET /planets`).
    - Removed operation `planets.delteImage` (`POST /planets/{planetId}/image`).
    - Removed schema `ListAllDataResponseHeaders`.
    - Removed schema `DelteImageResponseHeaders`.
    - Removed schema `DelteImageStatus400ResponseHeaders`.

### Features

* **api:** remove operation planets.listAllData (+9 more changes) ([1286a0b](https://github.com/scalar/galaxy-kotlin/commit/1286a0be0d5c798fad69a5e5866b9f163aff21bb))
* **api:** update response of planets.list (+2 more changes) ([54ddaf5](https://github.com/scalar/galaxy-kotlin/commit/54ddaf5b260b4eb5fb93ee5d455f26e95d0bff5b))


### Chores

* **api:** regenerate SDK ([36ea605](https://github.com/scalar/galaxy-kotlin/commit/36ea6052ae7a5eec5f75d3ec5979b17b729880e0))
* **api:** update generated SDK content ([2f2d74a](https://github.com/scalar/galaxy-kotlin/commit/2f2d74a2ffe531e08a3baf93c096f3cdac466bdb))

## [0.2.0](https://github.com/scalar/galaxy-kotlin/compare/v0.1.0...v0.2.0) (2026-10-23)


### Features

* **api:** initial SDK generation ([cdcf811](https://github.com/scalar/galaxy-kotlin/commit/cdcf811aa44cbdfdfccdf7d421f528d894c72e7e))
