# Twenty Ansible collection

`jacobpevans.twenty.twenty` deploys Twenty CRM with the unmodified upstream
Docker Compose release and a native Compose override. Docker Engine and Docker
Compose 2.24.4 or newer must already be installed on the managed Linux host.
The role does not install Docker or provision external databases, buckets, or mail.

## Install

```sh
ansible-galaxy collection install jacobpevans.twenty
```

During development, build and install the collection with `ansible-galaxy
collection build` and `ansible-galaxy collection install jacobpevans-twenty-0.1.0.tar.gz`.

## Use

```yaml
- name: Deploy Twenty
  hosts: application_hosts
  become: true
  roles:
    - role: jacobpevans.twenty.twenty
      twenty_external_postgres: true
      twenty_external_redis: false
      twenty_environment:
        APP_SECRET: "{{ application_secret }}"
        SERVER_URL: https://crm.example.com
        PG_DATABASE_URL: "{{ database_url }}"
        STORAGE_TYPE: s3
        STORAGE_S3_REGION: us-east-1
        STORAGE_S3_NAME: twenty
        STORAGE_S3_ENDPOINT: https://s3.example.com
        STORAGE_S3_ACCESS_KEY_ID: "{{ storage_access_key }}"
        STORAGE_S3_SECRET_ACCESS_KEY: "{{ storage_secret_key }}"
        EMAIL_DRIVER: smtp
        EMAIL_FROM_ADDRESS: crm@example.com
        EMAIL_SMTP_HOST: smtp.example.com
        EMAIL_SMTP_PORT: '587'
        EMAIL_SMTP_USER: "{{ smtp_user }}"
        EMAIL_SMTP_PASSWORD: "{{ smtp_password }}"
```

Supply secrets through your inventory's runtime secret provider. The role does
not select a secret store. `twenty_environment` accepts string values and forwards
every key to both server and worker, including S3 and SMTP options. Dollar signs
are escaped for Compose interpolation. The worker always disables migrations and
cron registration; the server performs them before the worker's healthy-server
dependency is satisfied.

## Inputs

| Variable | Default | Contract |
| --- | --- | --- |
| `twenty_environment` | `{}` | Required `APP_SECRET` (32+ characters), `SERVER_URL`; dependency settings below |
| `twenty_external_postgres` | `true` | Require `PG_DATABASE_URL`; disable upstream local database |
| `twenty_external_redis` | `false` | When true, require `REDIS_URL` and disable local Redis |
| `twenty_bind_address` | `127.0.0.1` | Address for the only published port |
| `twenty_port` | `3000` | Host port; container port remains 3000 |
| `twenty_project_name` | `twenty` | Unique Compose project name for a shared host |
| `twenty_project_dir` | `/opt/twenty` | Absolute directory; unique for each project |
| `twenty_version` | `v2.70.0` | Image version and upstream release tag suffix |
| `twenty_compose_url` | Official release-tag URL | Override together with checksum for an upgrade |
| `twenty_compose_sha256` | Pinned release checksum | SHA-256 of unmodified upstream Compose file |
| `twenty_postgres_user` / `twenty_postgres_database` | `twenty` | Local PostgreSQL identity |
| `twenty_owner` / `twenty_group` | `root` | Project file ownership |
| `twenty_wait_timeout` | `600` | Seconds to wait for Compose health checks |

For local PostgreSQL, set `twenty_external_postgres: false` and supply
`PG_DATABASE_PASSWORD` (16+ characters) instead of `PG_DATABASE_URL`. PostgreSQL
uses the upstream persistent volume. The URL password is encoded automatically.
The local Redis service has its own project network, no published port, a named
persistent volume, append-only persistence, and `noeviction`. External Redis must
be a dedicated instance configured with `maxmemory-policy noeviction` and
appropriate persistence; a logical database on a shared cache does not isolate
its eviction policy or memory. The role cannot verify external Redis policy.

Project networks and volumes inherit the project name. Use distinct project names,
directories, and host ports for multiple deployments. Disabled upstream services
use reserved Compose profiles; do not activate `twenty-local-postgres-disabled`
or `twenty-local-redis-disabled`. Changing dependency modes does not migrate data.
Back up databases, object storage, and application secrets before upgrades.

The role writes project directories with mode `0700` and files with mode `0600`.
Tasks handling rendered secrets and Compose output use `no_log`. Containers restart
only when Compose detects a changed configuration. Check mode validates inputs and
reports file changes; it does not run Compose or claim runtime health.

## Version provenance

Release: <https://github.com/twentyhq/twenty/releases/tag/twenty/v2.70.0>.
Source: <https://raw.githubusercontent.com/twentyhq/twenty/twenty/v2.70.0/packages/twenty-docker/docker-compose.yml>.
SHA-256: `75cc79c0c273f316de1371b99471c021538e73d9c44c6b29d4070828101cfa3a`.
This checksum was computed from the official release-tag source file. Upstream
publishes no separate checksum asset for this release. Upgrade the version and
checksum together and rerun the render contract tests.

## Validate

Run the focused Molecule scenario with Python 3.13 and the versions in
`requirements-ci.txt`:

```sh
molecule test -s default
```

The scenario uses Ansible on localhost and native Compose configuration parsing;
it needs no Docker daemon. It runs the four dependency combinations, then Molecule's
idempotence action requires the repeat converge to report no changes. For a
standalone Compose executable, set `TWENTY_COMPOSE_COMMAND` to a JSON argument
list, for example `["docker-compose"]`.

The individual checks can also run directly:

```sh
ansible-galaxy collection install -r requirements.yml
ANSIBLE_ROLES_PATH=roles ansible-playbook -i localhost, tests/syntax.yml --syntax-check
ansible-lint
ANSIBLE_ROLES_PATH=roles ansible-playbook -i localhost, tests/render.yml
ANSIBLE_ROLES_PATH=roles ansible-playbook -i localhost, tests/render.yml
ansible-galaxy collection build
```

The render scenario uses test-only credentials, downloads the checksum-pinned
upstream file, and validates all four local/external PostgreSQL and Redis
combinations with native `docker compose config`. It checks dependency gates,
secret escaping, storage and mail forwarding, isolated Redis persistence, host
binding, and file permissions. The second run must report `changed=0`. These tests
validate configuration and render idempotence; deployment health and runtime
idempotence require a Docker host and a real application converge.

License: Apache-2.0. Twenty and its images retain their upstream licenses.
