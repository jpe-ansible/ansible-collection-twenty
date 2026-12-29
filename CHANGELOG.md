# Changelog

## [0.5.3](https://github.com/jpe-ansible/ansible-collection-twenty/compare/0.5.2...0.5.3) (2026-12-29)


### Bug Fixes

* **galaxy:** ship only the files of the collection ([#24](https://github.com/jpe-ansible/ansible-collection-twenty/issues/24)) ([6c075ed](https://github.com/jpe-ansible/ansible-collection-twenty/commit/6c075ed116b0b721840eae33f80c4c0954cf636f))

## [0.5.2](https://github.com/jpe-ansible/ansible-collection-twenty/compare/0.5.1...0.5.2) (2026-12-28)


### Bug Fixes

* **twenty:** track each requested admin's membership on its own ([4335758](https://github.com/jpe-ansible/ansible-collection-twenty/commit/4335758013d8c82e2a3e6364b3cc184e0804bc1a))
* **twenty:** track the membership of each requested admin on its own ([#22](https://github.com/jpe-ansible/ansible-collection-twenty/issues/22)) ([4335758](https://github.com/jpe-ansible/ansible-collection-twenty/commit/4335758013d8c82e2a3e6364b3cc184e0804bc1a))

## [0.5.1](https://github.com/jpe-ansible/ansible-collection-twenty/compare/0.5.0...0.5.1) (2026-12-26)


### Bug Fixes

* **twenty:** source image pin from role defaults ([#19](https://github.com/jpe-ansible/ansible-collection-twenty/issues/19)) ([3c66d8a](https://github.com/jpe-ansible/ansible-collection-twenty/commit/3c66d8a089ad0542195f0cdc01dcdfb320a60280))

## [0.5.0](https://github.com/jpe-ansible/ansible-collection-twenty/compare/0.4.3...0.5.0) (2026-12-26)


### Features

* meet the Ansible collection requirements ([#15](https://github.com/jpe-ansible/ansible-collection-twenty/issues/15)) ([7a6aa42](https://github.com/jpe-ansible/ansible-collection-twenty/commit/7a6aa4254390d17c6d82996922d9f5576ef40b73))

## [0.4.3](https://github.com/jpe-ansible/ansible-collection-twenty/compare/0.4.2...0.4.3) (2026-12-23)


### Bug Fixes

* **twenty:** give the server time for its database setup ([#13](https://github.com/jpe-ansible/ansible-collection-twenty/issues/13)) ([2d4aece](https://github.com/jpe-ansible/ansible-collection-twenty/commit/2d4aece191316aa6f8376b5a53a19ef7b9c7dd69))

## [0.4.2](https://github.com/jpe-ansible/ansible-collection-twenty/compare/0.4.1...0.4.2) (2026-12-22)


### Bug Fixes

* **twenty:** pin the multi-platform image digest ([#11](https://github.com/jpe-ansible/ansible-collection-twenty/issues/11)) ([b386403](https://github.com/jpe-ansible/ansible-collection-twenty/commit/b3864036616022469019939e7f6ce1d526a985bf))

## [0.4.1](https://github.com/jpe-ansible/ansible-collection-twenty/compare/0.4.0...0.4.1) (2026-12-22)


### Bug Fixes

* **twenty:** download the Compose release on the controller ([#9](https://github.com/jpe-ansible/ansible-collection-twenty/issues/9)) ([3f6788f](https://github.com/jpe-ansible/ansible-collection-twenty/commit/3f6788fee02e1933dca7236c706abf384310d101))

## [0.4.0](https://github.com/jpe-ansible/ansible-collection-twenty/compare/0.3.0...0.4.0) (2026-12-19)


### Features

* **twenty:** bind-mount local storage and Redis data on host paths ([#5](https://github.com/jpe-ansible/ansible-collection-twenty/issues/5)) ([fd53aa9](https://github.com/jpe-ansible/ansible-collection-twenty/commit/fd53aa98bbde5885dee0f767f10afd9a4c73723f))

## [0.3.0](https://github.com/jpe-ansible/ansible-collection-twenty/compare/0.2.0...0.3.0) (2026-12-19)


### Features

* **twenty:** harden deployment and add account bootstrap ([#3](https://github.com/jpe-ansible/ansible-collection-twenty/issues/3)) ([004a93f](https://github.com/jpe-ansible/ansible-collection-twenty/commit/004a93f64a7c70224d15892fd751cc2ea28a5436))

## [0.2.0](https://github.com/jpe-ansible/ansible-collection-twenty/compare/0.1.0...0.2.0) (2026-12-17)


### Features

* **collection:** install Twenty from pinned upstream Compose ([#1](https://github.com/jpe-ansible/ansible-collection-twenty/issues/1)) ([4320aad](https://github.com/jpe-ansible/ansible-collection-twenty/commit/4320aade94bd44e1b547ca3ddb3e1abdc61401b6))

## 0.1.0

- Add the Twenty role with checksum-pinned upstream Compose v2.70.0.
- Support external PostgreSQL, dedicated external Redis, persistent local Redis,
  object storage, mail, and shared-host project isolation.
- Add native Compose render contracts for every dependency combination.
