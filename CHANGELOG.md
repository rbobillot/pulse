# Changelog

## [0.7.0](https://github.com/rbobillot/pulse/compare/v0.6.0...v0.7.0) (2027-01-02)


### ⚠ BREAKING CHANGES

* `me.after` and `me.watch` return a value. Where Blood wants a `()`, as in a bare `match` arm, write `{ let _ = me.after(..) }`.

### Features

* take back a reminder or a watch with me.forget ([#27](https://github.com/rbobillot/pulse/issues/27)) ([4ad541d](https://github.com/rbobillot/pulse/commit/4ad541d7eb1369a5fe5312a142bfe438af68328c)), refs [#26](https://github.com/rbobillot/pulse/issues/26)

## [0.6.0](https://github.com/rbobillot/pulse/compare/v0.5.0...v0.6.0) (2026-12-28)


### Features

* let actors of several types know each other ([#24](https://github.com/rbobillot/pulse/issues/24)) ([f4cc324](https://github.com/rbobillot/pulse/commit/f4cc324fa6438098c9a89f998d8baad39c47914d)), refs [#23](https://github.com/rbobillot/pulse/issues/23)

## [0.5.0](https://github.com/rbobillot/pulse/compare/v0.4.0...v0.5.0) (2026-12-28)


### Features

* ask an actor for the address of another ([#20](https://github.com/rbobillot/pulse/issues/20)) ([08a6bd4](https://github.com/rbobillot/pulse/commit/08a6bd41cce2e4f5f73ef649f6f77636344d5f5a)), refs [#10](https://github.com/rbobillot/pulse/issues/10)

## [0.4.0](https://github.com/rbobillot/pulse/compare/v0.3.0...v0.4.0) (2026-12-27)


### Features

* an actor can send itself a message for later ([#18](https://github.com/rbobillot/pulse/issues/18)) ([2bf2164](https://github.com/rbobillot/pulse/commit/2bf2164de3ee5e2088d14bf6971eb0b386466eec)), refs [#9](https://github.com/rbobillot/pulse/issues/9)

## [0.3.0](https://github.com/rbobillot/pulse/compare/v0.2.0...v0.3.0) (2026-12-27)


### Features

* tell an actor when another one ends ([#14](https://github.com/rbobillot/pulse/issues/14)) ([89a29cf](https://github.com/rbobillot/pulse/commit/89a29cf8de030a4755a75def417e53d093369760))

## [0.2.0](https://github.com/rbobillot/pulse/compare/v0.1.0...v0.2.0) (2026-12-27)


### Features

* actors that start actors and keep addresses ([#12](https://github.com/rbobillot/pulse/issues/12)) ([883ef11](https://github.com/rbobillot/pulse/commit/883ef112a358185c9ce291231a6ade939a0df773))

## 0.1.0 (2026-12-27)

The first release: [what is in it](https://github.com/rbobillot/pulse/releases/tag/v0.1.0).
