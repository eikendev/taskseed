# Changelog

## [0.3.2](https://github.com/eikendev/taskseed/compare/v0.3.1...v0.3.2) (2026-12-19)


### Build

* **actions:** bump zizmorcore/zizmor-action ([#25](https://github.com/eikendev/taskseed/issues/25)) ([3e9d04f](https://github.com/eikendev/taskseed/commit/3e9d04fabb5a28ca8e8ad0be4582a662469823b8))
* **actions:** bump zizmorcore/zizmor-action ([#27](https://github.com/eikendev/taskseed/issues/27)) ([4cc7a73](https://github.com/eikendev/taskseed/commit/4cc7a73ed1079bdba853a12aa2ef6a42cc6e7060))
* **actions:** bump zizmorcore/zizmor-action ([#29](https://github.com/eikendev/taskseed/issues/29)) ([8ac052a](https://github.com/eikendev/taskseed/commit/8ac052a870f711a40c2fcd0654d5b014a195e58c))
* **actions:** bump zizmorcore/zizmor-action ([#30](https://github.com/eikendev/taskseed/issues/30)) ([4c901a4](https://github.com/eikendev/taskseed/commit/4c901a4dfa3f988cc234fe2803acbff2e494a87b))
* add gohawk to lint tools ([37d5873](https://github.com/eikendev/taskseed/commit/37d58732a7a973cb8ba627ccf6e13dfa6f5e0ec7))
* **go:** bump github.com/emersion/go-webdav from 0.7.0 to 0.8.0 in the go-dependencies group across 1 directory ([#31](https://github.com/eikendev/taskseed/issues/31)) ([f33bfe4](https://github.com/eikendev/taskseed/commit/f33bfe457495e2bbc3e01604153948c1c0d53087))
* **go:** bump the go-dependencies group across 1 directory with 2 updates ([#28](https://github.com/eikendev/taskseed/issues/28)) ([4a0968f](https://github.com/eikendev/taskseed/commit/4a0968f47a3a3c9650fe8179c318b07dd4483faf))
* **go:** bump the go-dependencies group across 2 directories with 4 updates ([#32](https://github.com/eikendev/taskseed/issues/32)) ([9587fca](https://github.com/eikendev/taskseed/commit/9587fcae415aa0a99310219c216e70af2af7b655))
* pin lint tools in a tools module ([64ff517](https://github.com/eikendev/taskseed/commit/64ff517d7e01413cc8c96ce33abb7fa6fdd5a3ef))

## [0.3.1](https://github.com/eikendev/taskseed/compare/v0.3.0...v0.3.1) (2026-10-03)


### Build

* **go:** bump github.com/go-playground/validator/v10 ([#23](https://github.com/eikendev/taskseed/issues/23)) ([0bb7bd3](https://github.com/eikendev/taskseed/commit/0bb7bd3e38f59ab3ec6c99166af18eab58ef4a14))
* require go 1.27 ([#22](https://github.com/eikendev/taskseed/issues/22)) ([bf8ea3c](https://github.com/eikendev/taskseed/commit/bf8ea3c4ca0f309aa68bcb90d5130be6967a0c69))

## [0.3.0](https://github.com/eikendev/taskseed/compare/v0.2.5...v0.3.0) (2026-09-19)


### Features

* attest provenance of release artifacts ([77ed593](https://github.com/eikendev/taskseed/commit/77ed593f929bb641aa710591ee593ad28438f64a))
* build static binaries for amd64 and arm64 ([cad2adb](https://github.com/eikendev/taskseed/commit/cad2adbfeaa1fe13a35531c571a7aa90fbad8e20))

## [0.2.5](https://github.com/eikendev/taskseed/compare/v0.2.4...v0.2.5) (2026-08-22)


### Build

* exclude generated files from gofumpt ([3401d72](https://github.com/eikendev/taskseed/commit/3401d721c77336d555388b95baf88f9d7ca7df55))

## [0.2.4](https://github.com/eikendev/taskseed/compare/v0.2.3...v0.2.4) (2026-03-21)


### Bug Fixes

* **caldav:** avoid trimming instance id suffix ([3564340](https://github.com/eikendev/taskseed/commit/3564340533f8f651ccd5f7bfb1b6317fb775d1fe))
* **config:** return nil on invalid weekday ([9e7dccc](https://github.com/eikendev/taskseed/commit/9e7dccc9357830b09394bf6f244f9fd4c082db04))
* **schedule:** default to utc when tz is nil ([a87a497](https://github.com/eikendev/taskseed/commit/a87a4973c9880f5fdfdac8d1302734ae715b5bea))


### Build

* enforce go fix check in test ([8fcafd0](https://github.com/eikendev/taskseed/commit/8fcafd0e772f1e31ed74f8a0683bc433b78e023f))

## [0.2.3](https://github.com/eikendev/taskseed/compare/v0.2.2...v0.2.3) (2026-02-17)


### Bug Fixes

* call go generate before building ([fe291e7](https://github.com/eikendev/taskseed/commit/fe291e739ed1a2b28bec3a733f4df6f564339eab))

## [0.2.2](https://github.com/eikendev/taskseed/compare/v0.2.1...v0.2.2) (2026-02-16)


### Bug Fixes

* trigger build with clean version command ([a1d4759](https://github.com/eikendev/taskseed/commit/a1d47590d34d681da57ec6e4a69b9a675f1e80d1))


### Documentation

* clean up changelog ([f6a3222](https://github.com/eikendev/taskseed/commit/f6a322247b46c0c6951da2e483bbc48ce362c2d7))
* update build badge link ([bf349bf](https://github.com/eikendev/taskseed/commit/bf349bf6a3722ac8c1facbce882f6daef4d156d6))

## [0.2.1](https://github.com/eikendev/taskseed/compare/v0.2.0...v0.2.1) (2026-02-16)


### Documentation

* initialize changelog ([dea1035](https://github.com/eikendev/taskseed/commit/dea1035af25016e2016aa3758667b61f7e70ff21))
