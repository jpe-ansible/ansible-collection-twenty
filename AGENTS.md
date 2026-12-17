# Twenty collection

Follow the organization [agent instructions](https://github.com/jpe-ansible/.github/blob/main/AGENTS.md)
and [collection standard](https://github.com/jpe-ansible/.github/blob/main/STANDARD.md).

This repository owns the reusable `jacobpevans.twenty` collection. Keep deployment
behavior in Ansible roles and tests in native Ansible and Molecule scenarios.
Keep environment-specific inventory and credentials in the consuming repository's
runtime inputs. Do not add custom helper scripts.

Run `ansible-lint`, the syntax check documented in `README.md`, and
`molecule test -s default` before changing role behavior. Preserve the four
PostgreSQL/Redis render combinations and repeat-converge idempotence assertions.

Changes reach `main` through pull requests. CI calls the organization's
`_collection-ci.yml@v0`; exactly one `release.yml` calls the shared
`JacobPEvans/.github` release workflow at `@v1`. Keep release metadata and
`galaxy.yml` synchronized through release-please. Releases stay on `0.x`;
agents must not cut a major release. Numeric release tags match the Galaxy
version; the floating `v0` reference serves internal Git consumers.
