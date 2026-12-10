# Changelog

## [0.5.0-beta](https://github.com/amritk/dev-typescript/compare/v0.4.0...v0.5.0-beta) (2026-12-10)


### ⚠ BREAKING CHANGES

* **api:** 4 breaking changes to the SDK surface.
    - env-vars `SCALAR_BW0_GP_BASE_URL` — environment variable read only by before (breaking: removed; SCALAR_BW0GP_BASE_URL, SCALAR_BW0GP_CUSTOM_HEADERS, SCALAR_BW0GP_WEBHOOK_SECRET (and 1 more) appeared in its place, likely a rename)
    - env-vars `SCALAR_BW0_GP_CUSTOM_HEADERS` — environment variable read only by before (breaking: removed; SCALAR_BW0GP_CUSTOM_HEADERS, SCALAR_BW0GP_WEBHOOK_SECRET, SCALAR_BW0GP_BASE_URL (and 1 more) appeared in its place, likely a rename)
    - env-vars `SCALAR_BW0_GP_LOG` — environment variable read only by before (breaking: removed; SCALAR_BW0GP_LOG, SCALAR_BW0GP_BASE_URL, SCALAR_BW0GP_CUSTOM_HEADERS (and 1 more) appeared in its place, likely a rename)
    - …and 1 more breaking change (see the commit body)

### Features

* **api:** add comets ([7b76a3e](https://github.com/amritk/dev-typescript/commit/7b76a3e495efad4db850b1636e20d4cb94bf6789))
* **api:** add moons ([b1fce02](https://github.com/amritk/dev-typescript/commit/b1fce02e009133ae83c2e9083fc024992521e7af))
* **api:** initial SDK generation ([0496efe](https://github.com/amritk/dev-typescript/commit/0496efefdd69660d4343600a23cc62a466c9777b))
* **api:** remove env-vars `SCALAR_BW0_GP_BASE_URL` (+9 more changes) ([d81b255](https://github.com/amritk/dev-typescript/commit/d81b25536e77f2dce06be66424b402dbf44a3688))


### Chores

* **api:** regenerate SDK ([7c7d8cf](https://github.com/amritk/dev-typescript/commit/7c7d8cfd01a050344fa2356654a8d6f273d9035f))


### Documentation

* mention moons ([b5c14cf](https://github.com/amritk/dev-typescript/commit/b5c14cf4570d8f5340f71dd220793870d8f6a5d2))
* mention moons ([#14](https://github.com/amritk/dev-typescript/issues/14)) ([a8e49ea](https://github.com/amritk/dev-typescript/commit/a8e49eacff813d64af93019351c3b0d820d4bd63))

## 0.4.0 (2026-08-01)

* stainless release
