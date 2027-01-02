# Changelog

## [7.0.1](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/compare/v7.0.0...v7.0.1) (2027-01-02)


### Bug Fixes

* **deps:** update dependency ch.sbb.polarion.extensions:ch.sbb.polarion.extension.generic.app to v17.0.4 ([#184](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/184)) ([7b14bd2](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/7b14bd22477b69ea80cc3e41dedcef3da153af7e))
* **deps:** update dependency ch.sbb.polarion.extensions:ch.sbb.polarion.extension.interceptor-manager to v8.0.1 ([#185](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/185)) ([c25bc08](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/c25bc080e40d3110897a90a99e950edc801081e9))
* **deps:** update dependency com.fasterxml.jackson.core:jackson-core to v2.23.1 ([#186](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/186)) ([bc7341f](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/bc7341f5468d4c5fc0f0b8fd0d20260dc8f257c1))
* **deps:** update dependency org.apache.maven.plugins:maven-source-plugin to v3.5.0 ([#192](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/192)) ([2fce70d](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/2fce70d71cde168e552441d2c34f70a896abe777))
* **deps:** update mockito monorepo to v5.25.0 ([#182](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/182)) ([8a0d523](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/8a0d52331adff8032e7729cf18a00a522696a580))
* give platform-repository the provided scope ([#181](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/181)) ([6f608c7](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/6f608c74cd6efe06683bb6bb58e547bd42806d3e)), refs [#180](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/180)

## [7.0.0](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/compare/v6.2.1...v7.0.0) (2026-12-07)


### ⚠ BREAKING CHANGES

* the hooks require Polarion 2612 and interceptor-manager 8.0.0 or later.

### Features

* build against Polarion 2612 ([#177](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/177)) ([79b1087](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/79b1087b3ae459a5368ad0f0aeeaeb8639a6a3e2)), closes [#176](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/176)

## [6.2.1](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/compare/v6.2.0...v6.2.1) (2026-12-05)


### Bug Fixes

* **deps:** update dependency ch.sbb.polarion.extensions:ch.sbb.polarion.extension.generic.app to v16.6.0 ([#171](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/171)) ([7381f38](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/7381f38380636b38ef553ae5b12cf7cb91f03c7a))
* **deps:** update dependency ch.sbb.polarion.extensions:ch.sbb.polarion.extension.interceptor-manager to v7.4.0 ([#172](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/172)) ([1b9b017](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/1b9b0179dbe16f62e918cb2d50a05b8be2aeabb0))

## [6.2.0](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/compare/v6.1.0...v6.2.0) (2026-12-02)


### Features

* publish to JFrog instead of Maven Central ([#169](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/169)) ([fab66b5](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/fab66b572139da2b3397f64c5e0fcc76cb7239b3)), closes [#168](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/168)


### Bug Fixes

* address code scanning findings in hooks ([#164](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/164)) ([ae94bfd](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/ae94bfd6f2e1f04445587ed26265e64dd3e654dc)), closes [#163](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/163)
* **deps:** update dependency ch.sbb.polarion.extensions:ch.sbb.polarion.extension.generic.app to v16.2.0 ([#144](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/144)) ([2b723dc](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/2b723dc9b9ae078239b1504f91ebb537feeeef4b))
* **deps:** update dependency ch.sbb.polarion.extensions:ch.sbb.polarion.extension.generic.app to v16.3.0 ([#150](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/150)) ([d2f8f5d](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/d2f8f5d73d998111e1d29df7a7b25ff2b702bf19))
* **deps:** update dependency ch.sbb.polarion.extensions:ch.sbb.polarion.extension.generic.app to v16.4.0 ([#157](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/157)) ([9b8a607](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/9b8a607874eb97af47fc23b03ab403b1f5fd9e06))
* **deps:** update dependency com.fasterxml.jackson.core:jackson-core to v2.22.3 [security] ([#141](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/141)) ([c09d197](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/c09d1972aba195c125e6c6444506dd3dc9459470))
* **deps:** update dependency com.fasterxml.jackson.core:jackson-core to v2.22.4 ([#151](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/151)) ([4eb896d](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/4eb896dae95d869c88b3248bb7396150e754e1c6))
* **deps:** update dependency com.fasterxml.jackson.core:jackson-core to v2.23.0 ([#159](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/159)) ([0042e67](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/0042e67c7fbb0358b48d9fd43c7dcefa39ae087c))
* **deps:** update dependency com.google.guava:guava to v33.7.2 [security] ([#154](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/154)) ([23e93ce](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/23e93cefb744eba24263b35f7c47f3d83d628437))
* **deps:** update dependency org.jacoco:jacoco-maven-plugin to v0.8.16 ([#156](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/156)) ([125c9b9](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/125c9b9aade866cf6b9e9bb4e75008e5aaa14588))
* **deps:** update dependency org.sonarsource.scanner.maven:sonar-maven-plugin to v5.8.0.7211 ([#139](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/139)) ([2ad840f](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/2ad840f524b81202dbd1adbcc61c79de09aa091d))
* **deps:** update dependency org.sonarsource.scanner.maven:sonar-maven-plugin to v5.9.0.7382 ([#161](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/161)) ([be8e58b](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/be8e58b14a949cc6b41774a2ed15ae2ac6df4354))
* **deps:** update mockito monorepo to v5.24.0 ([#143](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/143)) ([47a1616](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/47a1616e0f87711ce3273fc3e983a212a2d63e0a))
* publish to Maven Central with Maven 3.10 ([#149](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/149)) ([541089a](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/541089a681ca3cd65472e285420b45118ca1e6d2))
* skip unresolvable linked objects in DeleteDummyWorkitemsHook ([#136](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/136)) ([da02fb1](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/da02fb1c2afd857de2cd880e4c8488fd3074ce94)), closes [#135](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/135)

## [6.1.0](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/compare/v6.0.1...v6.1.0) (2026-09-15)


### Features

* add excludedProjects setting to DeleteDummyWorkitemsHook ([#129](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/129)) ([4e5ab0d](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/4e5ab0df35bf6ea3f27174343d87b4e35405bc36)), closes [#128](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/128)
* declare the required setting entries of every hook ([#131](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/131)) ([c0f7b93](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/c0f7b93606484de90f8f621ca5c96401c630ac68)), closes [#130](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/130)


### Bug Fixes

* **deps:** update dependency ch.sbb.polarion.extensions:ch.sbb.polarion.extension.generic.app to v16.1.0 ([#125](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/125)) ([83dad6b](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/83dad6b0af8104365b7ab87f775a9df74eef7ab4))
* **deps:** update dependency ch.sbb.polarion.extensions:ch.sbb.polarion.extension.interceptor-manager to v7.1.1 ([#105](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/105)) ([8fd5a31](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/8fd5a31e2b634a6eb5acb4a257eb8cc8df94b180))
* **deps:** update dependency ch.sbb.polarion.extensions:ch.sbb.polarion.extension.interceptor-manager to v7.2.0 ([#121](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/121)) ([3b70d42](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/3b70d42dfe283ac72dfb03b5342755966e851442))

## [6.0.1](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/compare/v6.0.0...v6.0.1) (2026-07-15)


### Bug Fixes

* **deps:** update dependency ch.sbb.polarion.extensions:ch.sbb.polarion.extension.interceptor-manager to v7.1.0 ([#100](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/100)) ([8b555f9](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/8b555f9646d754fb2cd10ec0b18e93a8cf6da185))

## [6.0.0](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/compare/v5.1.0...v6.0.0) (2026-06-17)


### ⚠ BREAKING CHANGES

* Polarion 2606 support ([#81](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/81))

### Features

* Polarion 2606 support ([#81](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/81)) ([12ec13a](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/12ec13aad369dc8bcc61bfd24664f7892fdb5eb8))


### Bug Fixes

* **deps:** update ch.sbb.polarion.extension.interceptor-manager.version to v6.0.2 ([#78](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/78)) ([cb6ba33](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/cb6ba33bc9b23660d1b41d6baeda41bf9fa5f02b))

## [5.1.0](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/compare/v5.0.0...v5.1.0) (2026-04-30)


### Features

* add bypass roles for users to skip the delete hook ([#71](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/71)) ([8f9c54a](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/8f9c54ac82271a4fd167b009c83c874cda3cd2a4)), closes [#70](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/70)
* add Guava dependency with version management in pom.xml ([#69](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/69)) ([884458b](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/884458b1e38e10676fee2bf19fb23304b74e3a3a))


### Bug Fixes

* **deps:** update dependency ch.sbb.polarion.extensions:ch.sbb.polarion.extension.interceptor-manager to v6.0.1 ([cecaf17](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/cecaf17357d315640bb6460d6f8325da825657c3))

## [5.0.0](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/compare/v4.0.1...v5.0.0) (2026-01-14)


### ⚠ BREAKING CHANGES

* polarion 2512 support ([#59](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/59))

### Features

* generic v12.1.0 ([#60](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/60)) ([f44d0a9](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/f44d0a9fc2fefb1c150c81b34906fbe9a4a88420))
* polarion 2512 support ([#59](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/59)) ([ef67571](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/ef6757123918f818e2adaf3a3090840550ba3b88))


### Bug Fixes

* **deps:** update dependency ch.sbb.polarion.extensions:ch.sbb.polarion.extension.interceptor-manager to v6 ([#63](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/63)) ([7fb5a17](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/7fb5a177195d0871e07c82bba96d8f76fcce5c24))

## [4.0.1](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/compare/v4.0.0...v4.0.1) (2025-09-29)


### Bug Fixes

* enable Maven Central deployment with proper GPG plugin configuration ([629ead0](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/629ead0e3730e09a5c24ed983d38bbbfda5696f0)), closes [#51](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/51)

## [4.0.0](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/compare/v3.3.0...v4.0.0) (2025-07-11)


### ⚠ BREAKING CHANGES

* Polarion 2506 support ([#45](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/45))

### Features

* Polarion 2506 support ([#45](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/45)) ([416a5f3](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/416a5f3dab1cf4fc9c5e8d261432c233baa7e208)), closes [#44](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/44)


### Bug Fixes

* artifacts upload to GitHub release assets ([#31](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/31)) ([d332aaf](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/d332aafbf9dfb72e26163629f0a9688e078f7f41)), closes [#30](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/30)
* **deps:** update dependency ch.sbb.polarion.extensions:ch.sbb.polarion.extension.interceptor-manager to v4 ([#34](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/34)) ([87172f2](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/87172f2f9a78806bf904a79086a568452bd2a77b))
* **deps:** update dependency ch.sbb.polarion.extensions:ch.sbb.polarion.extension.interceptor-manager to v5 ([#46](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/46)) ([1aa70bf](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/1aa70bfbb28b5dc2ea15fbefeffabfba0af5327c))
* false positive DeleteDummyWorkItemsHook triggering ([#40](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/40)) ([7b432ab](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/7b432ab3144f572b3b04bf9f761acbfdbd3e769c)), closes [#39](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/39)

## [3.3.0](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/compare/v3.2.0...v3.3.0) (2025-04-25)


### Features

* add negative list for work item types ([#27](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/27)) ([3614dac](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/3614dacd6d5e423783a1179b3abe64c6e0a297f5)), closes [#25](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/25)

## 3.2.0 (2025-04-09)


### Features

* CheckSafetyHazard, DeleteDummyWorkitems, InconsistentTestCaseBl… ([#7](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/7)) ([bbc214f](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/bbc214fef69cbec99d2ea32fb0c5d7abbd646059))


### Bug Fixes

* adapte release-please permissions ([#20](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/20)) ([7207f37](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/7207f3764d9637c0049d65b58696f276141ca3a0))


### Miscellaneous Chores

* release as 3.2.0 ([#18](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/issues/18)) ([a9a4a6c](https://github.com/SchweizerischeBundesbahnen/ch.sbb.polarion.extension.interceptor-manager.hooks/commit/a9a4a6c6186c03098b2a4450074fe773b3b9aac5))

## Changelog

## Changelog before migration to conventional commits

| Version | Changes                                                                                        |
|---------|------------------------------------------------------------------------------------------------|
| v3.1.1  | Some settings parameters renamed for InconsistentTestCaseBlockHook                             |
| v3.1.0  | InconsistentTestCaseBlockHook now allows to set explicitly the list of prohibited step results |
| v3.0.0  | Hooks have been converted to use with Interceptor v3.0.0                                       |
| v2.1.0  | Hooks have been converted to use with Interceptor v2.1.0                                       |
| v2.0.0  | Hooks have been converted to use with Interceptor v2.0.0+                                      |
| v1.1.2  | CheckSafetyHazardHook and InconsistentTestCaseBlockHook refactored                             |
| v1.1.1  | LiveDocBlockEditHook refactored and documentation is adjusted                                  |
| v1.1.0  | Delete dummy workitems hook refactored and new parameter 'projectGroups' has been introduced   |
| v1.0.0  | Initial release                                                                                |
