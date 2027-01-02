# Changelog

## [0.5.3](https://github.com/jpe-ansible/ansible-database/compare/v0.5.2...v0.5.3) (2027-01-02)


### Performance Improvements

* **site:** read no secrets in a baseline-only run ([#30](https://github.com/jpe-ansible/ansible-database/issues/30)) ([2553fe1](https://github.com/jpe-ansible/ansible-database/commit/2553fe1e1b9b7178bc1cbae0340e8ba8fcedc0f4))

## [0.5.2](https://github.com/jpe-ansible/ansible-database/compare/v0.5.1...v0.5.2) (2026-12-30)


### Bug Fixes

* **ansible:** read host facts in every run ([#28](https://github.com/jpe-ansible/ansible-database/issues/28)) ([c0b85f1](https://github.com/jpe-ansible/ansible-database/commit/c0b85f106c6b5456dfbba746f039d070c7bcca25))

## [0.5.1](https://github.com/jpe-ansible/ansible-database/compare/v0.5.0...v0.5.1) (2026-12-30)


### Bug Fixes

* **deps:** take ansible.utils from its git source ([#26](https://github.com/jpe-ansible/ansible-database/issues/26)) ([77cc7d8](https://github.com/jpe-ansible/ansible-database/commit/77cc7d827d3ef56563dc82317f49ceadc8726539))

## [0.5.0](https://github.com/jpe-ansible/ansible-database/compare/v0.4.2...v0.5.0) (2026-12-29)


### Features

* upgrade the packages of our guests with their own playbook ([#24](https://github.com/jpe-ansible/ansible-database/issues/24)) ([ee0110a](https://github.com/jpe-ansible/ansible-database/commit/ee0110a15317ecd0297a110018f501cf79db0f99))

## [0.4.2](https://github.com/jpe-ansible/ansible-database/compare/v0.4.1...v0.4.2) (2026-12-27)


### Bug Fixes

* **postgres:** report the unit states of both clusters, clean-up included ([#20](https://github.com/jpe-ansible/ansible-database/issues/20)) ([c9272bb](https://github.com/jpe-ansible/ansible-database/commit/c9272bb57cce10d5df808b1b878c58b9b02cc725))
* **renovate:** track every version pin ([#19](https://github.com/jpe-ansible/ansible-database/issues/19)) ([d5221af](https://github.com/jpe-ansible/ansible-database/commit/d5221af61a9a468a96b2793b762abad804fd07bf))

## [0.4.1](https://github.com/jpe-ansible/ansible-database/compare/v0.4.0...v0.4.1) (2026-12-27)


### Bug Fixes

* **postgres:** run the second cluster's backups after the shared cluster's ([#17](https://github.com/jpe-ansible/ansible-database/issues/17)) ([b96e824](https://github.com/jpe-ansible/ansible-database/commit/b96e8243273317c7f0d7b4a48d520f9a7c2254fe))

## [0.4.0](https://github.com/jpe-ansible/ansible-database/compare/v0.3.2...v0.4.0) (2026-12-26)


### Features

* **inventory:** hold the values that the collection roles read from the environment ([#13](https://github.com/jpe-ansible/ansible-database/issues/13)) ([d09246e](https://github.com/jpe-ansible/ansible-database/commit/d09246ed3712139d546feff856cf9b56b1740791))

## [0.3.2](https://github.com/jpe-ansible/ansible-database/compare/v0.3.1...v0.3.2) (2026-12-25)


### Bug Fixes

* **postgres:** pin the pgvector line of the AI cluster ([#11](https://github.com/jpe-ansible/ansible-database/issues/11)) ([ff7655b](https://github.com/jpe-ansible/ansible-database/commit/ff7655bd9cd9fc77e0e3bd4e3f9f033d365e20ea))

## [0.3.1](https://github.com/jpe-ansible/ansible-database/compare/v0.3.0...v0.3.1) (2026-12-25)


### Bug Fixes

* **postgres:** pin the major of the AI cluster ([#9](https://github.com/jpe-ansible/ansible-database/issues/9)) ([097ded1](https://github.com/jpe-ansible/ansible-database/commit/097ded1e8f1f1d93b26c7591167d3e530f123367))

## [0.3.0](https://github.com/jpe-ansible/ansible-database/compare/v0.2.0...v0.3.0) (2026-12-25)


### Features

* **mssql:** deploy Microsoft SQL Server from this repository ([#5](https://github.com/jpe-ansible/ansible-database/issues/5)) ([548db29](https://github.com/jpe-ansible/ansible-database/commit/548db2942b910d3bb4c773e5394052782202912c))

## [0.2.0](https://github.com/jpe-ansible/ansible-database/compare/v0.1.0...v0.2.0) (2026-12-23)


### Features

* **qdrant:** deploy Qdrant from this repository ([#3](https://github.com/jpe-ansible/ansible-database/issues/3)) ([4a6047a](https://github.com/jpe-ansible/ansible-database/commit/4a6047aaafb0c1e4817ae1bb803a929c537c1f64))

## 0.1.0 (2026-12-23)


### Features

* **postgres:** deploy both PostgreSQL clusters from this repository ([#1](https://github.com/jpe-ansible/ansible-database/issues/1)) ([0972841](https://github.com/jpe-ansible/ansible-database/commit/09728415c995de82ba3bb9f2405ef276e8918d3d))
