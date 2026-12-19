# Changelog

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
