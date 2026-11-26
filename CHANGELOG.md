# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

### [0.11.6](https://github.com/BlackGlory/cache-js/compare/v0.11.5...v0.11.6) (2026-11-26)

### [0.11.5](https://github.com/BlackGlory/cache-js/compare/v0.11.4...v0.11.5) (2026-09-20)


### Features

* add `ICacheClientOptions.basicAuth` ([87a7747](https://github.com/BlackGlory/cache-js/commit/87a774783bdef724f93608312d35d904757925d2))

### [0.11.4](https://github.com/BlackGlory/cache-js/compare/v0.11.3...v0.11.4) (2026-05-24)

### [0.11.3](https://github.com/BlackGlory/cache-js/compare/v0.11.2...v0.11.3) (2026-05-24)


### Features

* add support for `ICacheClientRequestOptions` ([766fc98](https://github.com/BlackGlory/cache-js/commit/766fc9856a076dab816a3a3fd2a87e0c23b57abd))

### [0.11.2](https://github.com/BlackGlory/cache-js/compare/v0.11.1...v0.11.2) (2025-07-22)

### [0.11.1](https://github.com/BlackGlory/cache-js/compare/v0.11.0...v0.11.1) (2025-07-22)


### Features

* make the timeout apply to connect and reconnect ([7a7a05a](https://github.com/BlackGlory/cache-js/commit/7a7a05aca5d701b30972aa355332e4609a09459d))

## [0.11.0](https://github.com/BlackGlory/cache-js/compare/v0.10.4...v0.11.0) (2025-05-29)


### ⚠ BREAKING CHANGES

* Replaced `timeout: number` with `signal: AbortSignal`
* Node.js v16 => Node.js v22

### Features

* replace `timeout: number` with `signal: AbortSignal` ([fa383db](https://github.com/BlackGlory/cache-js/commit/fa383db8dc7a8dad7f1ec782a9379af5d26e286a))


* upgrade dependencies ([6285cc9](https://github.com/BlackGlory/cache-js/commit/6285cc9f14e888fba538c9400ee0cc9cf8b64bd9))

### [0.10.4](https://github.com/BlackGlory/cache-js/compare/v0.10.3...v0.10.4) (2025-05-25)


### Features

* add support for Cache v0.10 ([0eeaedd](https://github.com/BlackGlory/cache-js/commit/0eeaeddf63ce76f18c528853be4474bfce8039fc))

### [0.10.3](https://github.com/BlackGlory/cache-js/compare/v0.10.2...v0.10.3) (2023-06-10)


### Bug Fixes

* export src ([8b77419](https://github.com/BlackGlory/cache-js/commit/8b7741912de4fd0a496ae018905377d32a901dff))

### [0.10.2](https://github.com/BlackGlory/cache-js/compare/v0.10.1...v0.10.2) (2023-03-29)


### Features

* export `IItem` ([2e3139d](https://github.com/BlackGlory/cache-js/commit/2e3139d35f403ea3ba69016181e649a2c0247564))

### [0.10.1](https://github.com/BlackGlory/cache-js/compare/v0.10.0...v0.10.1) (2023-03-28)


### Bug Fixes

* retryIntervalForReconnection ([d28d69f](https://github.com/BlackGlory/cache-js/commit/d28d69f524fb3ea6f119a6c4514c38d1a56f046c))

## [0.10.0](https://github.com/BlackGlory/cache-js/compare/v0.9.2...v0.10.0) (2023-03-28)


### ⚠ BREAKING CHANGES

* It requires Cache@^0.9.0

### Features

* upgrade to Cache@^0.9.0 ([a81b626](https://github.com/BlackGlory/cache-js/commit/a81b626a19546ff92731bd58d3bd3f6ff730dc6c))

### [0.9.2](https://github.com/BlackGlory/cache-js/compare/v0.9.1...v0.9.2) (2023-02-05)

### [0.9.1](https://github.com/BlackGlory/cache-js/compare/v0.9.0...v0.9.1) (2023-02-05)

## [0.9.0](https://github.com/BlackGlory/cache-js/compare/v0.8.1...v0.9.0) (2023-02-05)


### ⚠ BREAKING CHANGES

* It requires Cache^0.8.0

* upgrade to Cache^0.8.0 ([cce207a](https://github.com/BlackGlory/cache-js/commit/cce207a85ba7965e15050dd4b367d67892841f32))

### [0.8.1](https://github.com/BlackGlory/cache-js/compare/v0.8.0...v0.8.1) (2023-02-04)


### Features

* add Cache^0.7.0 support ([7924fa0](https://github.com/BlackGlory/cache-js/commit/7924fa048be7d49ed706224d062c6e13b23ecae2))

## [0.8.0](https://github.com/BlackGlory/cache-js/compare/v0.7.0...v0.8.0) (2023-01-31)


### ⚠ BREAKING CHANGES

* CommonJS => ESM

* commonjs => esm ([2d297a3](https://github.com/BlackGlory/cache-js/commit/2d297a3a38b50c5cc2586d53527dcd98cd633350))

## [0.7.0](https://github.com/BlackGlory/cache-js/compare/v0.6.0...v0.7.0) (2022-12-19)


### ⚠ BREAKING CHANGES

* It requires Cache 0.6.0

### Features

* upgrade ([81e5029](https://github.com/BlackGlory/cache-js/commit/81e5029b119ea860ae6ae4a75e7027f8459e896f))

## [0.6.0](https://github.com/BlackGlory/cache-js/compare/v0.5.0...v0.6.0) (2022-12-12)


### ⚠ BREAKING CHANGES

* - The minimal version of Node.js is 16
- It requires Cache v0.5.0

### Features

* add `getWithMetadata` back ([d35c396](https://github.com/BlackGlory/cache-js/commit/d35c396891aa106ddbce1258ffbbd65ad20acda8))

## [0.5.0](https://github.com/BlackGlory/cache-js/compare/v0.4.2...v0.5.0) (2022-12-11)


### ⚠ BREAKING CHANGES

* It requires Cache 0.4.0

### Features

* upgrade ([7f50fa0](https://github.com/BlackGlory/cache-js/commit/7f50fa0bd9f6ea435d99e5f31215105d87f630a5))

### [0.4.2](https://github.com/BlackGlory/cache-js/compare/v0.4.1...v0.4.2) (2022-09-30)

### [0.4.1](https://github.com/BlackGlory/cache-js/compare/v0.4.0...v0.4.1) (2022-08-01)

## [0.4.0](https://github.com/BlackGlory/cache-js/compare/v0.3.1...v0.4.0) (2022-07-28)


### ⚠ BREAKING CHANGES

* It requires cache 0.3.0

### Features

* add retryIntervalForReconnection option ([211d9b8](https://github.com/BlackGlory/cache-js/commit/211d9b8c86d0f6819f760e4d4e821a5b4c34ddab))
* upgrade ([63e6d0e](https://github.com/BlackGlory/cache-js/commit/63e6d0eabaf9308a728b624ef6b1e25fef4c32de))

### [0.3.1](https://github.com/BlackGlory/cache-js/compare/v0.3.0...v0.3.1) (2022-06-08)

## [0.3.0](https://github.com/BlackGlory/cache-js/compare/v0.2.0...v0.3.0) (2022-06-01)


### ⚠ BREAKING CHANGES

* The signature of `close` method changed

### Bug Fixes

* timeout ([4b0e148](https://github.com/BlackGlory/cache-js/commit/4b0e148fe43f8ec05e7d1f423039c3cd629f2074))


* use extra-websocket, extra-native-websocket ([d5a65ff](https://github.com/BlackGlory/cache-js/commit/d5a65fff2edbef6b17b778e1d66ad037d06aa03b))

## [0.2.0](https://github.com/BlackGlory/cache-js/compare/v0.1.3...v0.2.0) (2022-05-26)


### ⚠ BREAKING CHANGES

* upgrade to cache 0.2.0

### Features

* upgrade to cache 0.2.0 ([3bb85e0](https://github.com/BlackGlory/cache-js/commit/3bb85e047a1be57bab3323b61f3e32e869599813))

### [0.1.3](https://github.com/BlackGlory/cache-js/compare/v0.1.2...v0.1.3) (2022-04-15)


### Bug Fixes

* make constructor private ([8adf498](https://github.com/BlackGlory/cache-js/commit/8adf498eccaeb714f696e7dc69965f512be4e9bf))

### [0.1.2](https://github.com/BlackGlory/cache-js/compare/v0.1.1...v0.1.2) (2022-04-14)


### Features

* use expectedVersion ([6646755](https://github.com/BlackGlory/cache-js/commit/6646755b4b56679f558afdec464d66b9518d6fdd))

### [0.1.1](https://github.com/BlackGlory/cache-js/compare/v0.1.0...v0.1.1) (2022-04-14)


### Bug Fixes

* bundle ([a867ed0](https://github.com/BlackGlory/cache-js/commit/a867ed0b1af700cf9230c37be64f75b405e3570c))

## 0.1.0 (2022-04-14)


### Features

* add bulkGet ([b3d44e6](https://github.com/BlackGlory/cache-js/commit/b3d44e6e9850a13e99ccc0428e4daae3843a03c4))
* init ([726dcef](https://github.com/BlackGlory/cache-js/commit/726dcef37be7148061222fdcad398a10b28ffdb6))
