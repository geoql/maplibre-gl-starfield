# Changelog

## [0.1.5](https://github.com/geoql/maplibre-gl-starfield/compare/v0.1.4...v0.1.5) (2026-12-12)


### Bug Fixes

* **release:** keep the published peer ranges, and let GitHub sign the release ([8628db7](https://github.com/geoql/maplibre-gl-starfield/commit/8628db733f76c69b9dad83d8aec5f211edcf66f1))
* **release:** keep the published peer ranges, and let GitHub sign the release ([2ceea30](https://github.com/geoql/maplibre-gl-starfield/commit/2ceea30b59224de47e1bfa1dbba8fa25a4fe4d8f))


### Miscellaneous

* **deps:** upgrade every dependency to its latest release ([#43](https://github.com/geoql/maplibre-gl-starfield/issues/43)) ([405b260](https://github.com/geoql/maplibre-gl-starfield/commit/405b2602bcb21e550be39ae01afc70c38393ef9b))

## [0.1.4](https://github.com/geoql/maplibre-gl-starfield/compare/v0.1.3...v0.1.4) (2026-10-28)


### Documentation

* link live demo and related projects ([#25](https://github.com/geoql/maplibre-gl-starfield/issues/25)) ([f8a1882](https://github.com/geoql/maplibre-gl-starfield/commit/f8a1882a08205a4b8c8cb56f78eda84574ec0925))

## [0.1.3](https://github.com/geoql/maplibre-gl-starfield/compare/v0.1.2...v0.1.3) (2026-10-25)


### Features

* **demo:** enable ga4 ([#24](https://github.com/geoql/maplibre-gl-starfield/issues/24)) ([3ab88b2](https://github.com/geoql/maplibre-gl-starfield/commit/3ab88b2ac34be50f97b17f4596f1a83068e6dd3f))


### Miscellaneous

* move the demo to cloudflare workers, pnpm and latest deps ([#22](https://github.com/geoql/maplibre-gl-starfield/issues/22)) ([5b8b9dd](https://github.com/geoql/maplibre-gl-starfield/commit/5b8b9dd11ec372cf4194138d9fecbba29226fb60))

## [0.1.2](https://github.com/geoql/maplibre-gl-starfield/compare/v0.1.1...v0.1.2) (2026-08-15)


### Bug Fixes

* **example:** use namespace import for maplibre-gl v6 ([7a7699c](https://github.com/geoql/maplibre-gl-starfield/commit/7a7699c2ba7e929a687caeb773d533a1a25de710))


### Miscellaneous

* bump maplibre-gl-js package ([a6d7586](https://github.com/geoql/maplibre-gl-starfield/commit/a6d758644d618bb4270c7f232a2f36bb0ab86b0c))
* update commit-msg husky hook ([991e9ef](https://github.com/geoql/maplibre-gl-starfield/commit/991e9efd9d0efcde5ceb71b36e767a8c96434c33))

## [0.1.1](https://github.com/geoql/maplibre-gl-starfield/compare/v0.1.0...v0.1.1) (2026-02-23)


### Features

* **sun:** add fadeAltitude option, fix WebGL2 types, update coordinate docs ([1584854](https://github.com/geoql/maplibre-gl-starfield/commit/15848543abbd74f1b52c3f5413a4e7b18d343f1a))


### Miscellaneous

* **deps:** bump three, oxlint, oxfmt, maplibre-gl ([8a3dc53](https://github.com/geoql/maplibre-gl-starfield/commit/8a3dc53f69c5ad3cda293c20815e9a9f1d722df7))

## [0.1.0](https://github.com/geoql/maplibre-gl-starfield/compare/v0.0.2...v0.1.0) (2026-02-19)


### ⚠ BREAKING CHANGES

* update layer glsl

### Features

* add sun layer 🌞 ([920b7d8](https://github.com/geoql/maplibre-gl-starfield/commit/920b7d839ce67997484a251585890ecc8463f995))


### Bug Fixes

* correct atmosphere-blend values for dawn, dusk, and night presets ([cf32a91](https://github.com/geoql/maplibre-gl-starfield/commit/cf32a91005e479eba58caa484ab30c03ff21969e))


### Miscellaneous

* add GLSL text loader and type declarations ([1cbed1a](https://github.com/geoql/maplibre-gl-starfield/commit/1cbed1af54c38e6451bc89a777a8be882fb7f37c))
* bump dependencies ✨ ([e3156bb](https://github.com/geoql/maplibre-gl-starfield/commit/e3156bbef014609dfb0d55697fa200b211baacf1))
* **deps:** bump dependencies ✨ ([66c90ba](https://github.com/geoql/maplibre-gl-starfield/commit/66c90ba1f15afcd463cb1939b37cb7f78a8a499f))
* update maplibre-gl ([9116ccd](https://github.com/geoql/maplibre-gl-starfield/commit/9116ccd2d31b0bb6ffc18fb2598d70e362a4b707))


### Code Refactoring

* extract galaxy and star shaders to .glsl files ([0ae1e6d](https://github.com/geoql/maplibre-gl-starfield/commit/0ae1e6dd6f50593c1438c02cbe4f5ba07e188319))
* extract shared GLSL includes (simplex noise, fbm, brightness-to-color) ([2517ffc](https://github.com/geoql/maplibre-gl-starfield/commit/2517ffcbf8fa4be4be64624df251ebdf929b557b))
* extract sun shaders to .glsl files with #include directives ([0bb2f1b](https://github.com/geoql/maplibre-gl-starfield/commit/0bb2f1b8865024c8e659e6cf2374bf8dd97bb7ba))
* replace inline GLSL with shader file imports and #include resolver ([fec4512](https://github.com/geoql/maplibre-gl-starfield/commit/fec4512c1784d3c42e51c8ee40a1ba17a56f30f5))
* update layer glsl ([0e65e3b](https://github.com/geoql/maplibre-gl-starfield/commit/0e65e3b7f5b547ee4c246da025718a402be123f5))

## [0.0.2](https://github.com/geoql/maplibre-gl-starfield/compare/v0.0.1...v0.0.2) (2026-02-08)


### Features

* add starfield custom layer implementation ([1dcd4be](https://github.com/geoql/maplibre-gl-starfield/commit/1dcd4be40755ad1e8ede67e95fb0c98eeee9311a))
* add vite example with globe demo ([abfcea4](https://github.com/geoql/maplibre-gl-starfield/commit/abfcea4d022b391886fd91579ef71abbf19d31ae))


### Bug Fixes

* use correct EOX tile URL and resolve base path for galaxy texture ([2449a99](https://github.com/geoql/maplibre-gl-starfield/commit/2449a995310db30e28ab1170562e94ee16ec15bb))


### Documentation

* add license and readme ([bb1218e](https://github.com/geoql/maplibre-gl-starfield/commit/bb1218ec9a0ed40d3193ad56c3e5fa20bff789c2))
* update README ([6e598c8](https://github.com/geoql/maplibre-gl-starfield/commit/6e598c8a3b103c5122e379993e48bd68543e9e38))


### Miscellaneous

* add editor and repo configuration ([a83868c](https://github.com/geoql/maplibre-gl-starfield/commit/a83868c1b7b64793042c40d3e144e2fab4115124))
* add git hooks and commit conventions ([2561708](https://github.com/geoql/maplibre-gl-starfield/commit/2561708d4b6d2c4562665556301548e0700b2ae7))
* add jsr registry configuration ([56d8693](https://github.com/geoql/maplibre-gl-starfield/commit/56d86939b3578d5a952c295962c34be54df06a3e))
* add linting and formatting configuration ([528fdc5](https://github.com/geoql/maplibre-gl-starfield/commit/528fdc55d32912a04baa54210e527653f20fe9bb))
* add typescript and build configuration ([a050047](https://github.com/geoql/maplibre-gl-starfield/commit/a0500473c01d01121eb2eb295eb54409e3707e73))
* initialize project with package.json and lockfile ([4f226be](https://github.com/geoql/maplibre-gl-starfield/commit/4f226be8e6d0c05bd75c00b4f96719108994f305))
