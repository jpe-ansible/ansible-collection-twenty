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
      twenty_email_driver: smtp
      twenty_email_smtp_host: smtp.example.com
      twenty_email_smtp_port: 587
      twenty_email_smtp_user: "{{ smtp_user }}"
      twenty_email_smtp_password: "{{ smtp_password }}"
```

Supply secrets through your inventory's runtime secret provider. The role does
not select a secret store. `twenty_environment` accepts string values and forwards
additional keys to both server and worker, including application, database, and
storage settings. The role's dedicated email and workspace-mode inputs override
their matching keys in `twenty_environment`. Dollar signs are escaped for Compose
interpolation. Email uses Twenty's
`logger` driver by default, so SMTP is optional. Set `twenty_email_driver: smtp`
and the `twenty_email_smtp_*` variables to configure SMTP. The worker always
disables migrations and cron registration; the server performs them before the
worker's healthy-server dependency is satisfied.

## Inputs

| Variable | Default | Contract |
| --- | --- | --- |
| `twenty_version` | `v2.73.0` | Stable Twenty release tag used by Compose and both images |
| `twenty_image_digest` | `sha256:b9fe2e76c26eba1fbe0b1ef52933f56c05aeabb3c1373ef6b8efafdd607290ca` | Docker Hub index digest for the tag |
| `twenty_compose_url` | Official release-tag URL | URL of the unmodified upstream Compose file |
| `twenty_compose_sha256` | `75cc79c0c273f316de1371b99471c021538e73d9c44c6b29d4070828101cfa3a` | SHA-256 of the upstream Compose file |
| `twenty_project_name` | `twenty` | Unique Docker Compose project name |
| `twenty_project_dir` | `/opt/twenty` | Absolute directory for project files |
| `twenty_bind_address` | `127.0.0.1` | Address for the only published port |
| `twenty_port` | `3000` | Host port; container port remains 3000 |
| `twenty_owner` / `twenty_group` | `root` | Owner and group for managed files |
| `twenty_local_storage_path` | `''` | Absolute host directory bind-mounted as local storage for server and worker; empty keeps the upstream named volume |
| `twenty_local_storage_owner` | `1000` | Owner and group of that directory; the upstream image runs as UID 1000 |
| `twenty_redis_data_path` | `''` | Absolute host directory bind-mounted as local Redis data; empty keeps a named volume |
| `twenty_external_postgres` | `true` | Require `PG_DATABASE_URL`; disable upstream local database |
| `twenty_external_redis` | `false` | When true, require `REDIS_URL` and disable local Redis |
| `twenty_postgres_user` | `twenty` | User for the local PostgreSQL service |
| `twenty_postgres_database` | `twenty` | Database for the local PostgreSQL service |
| `twenty_compose_log_driver` | `journald` | Docker logging driver for server, worker, PostgreSQL, and Redis services |
| `twenty_email_driver` | `logger` | `logger` or `smtp`; logger requires no SMTP service |
| `twenty_email_smtp_host` | `''` | SMTP hostname, required only with the `smtp` driver |
| `twenty_email_smtp_port` | `587` | SMTP port, used only with the `smtp` driver |
| `twenty_email_smtp_user` | `''` | Optional SMTP username; set with the password |
| `twenty_email_smtp_password` | `''` | Optional SMTP password; set with the username |
| `twenty_is_workspace_creation_limited_to_server_admins` | `true` | Upstream restriction on workspace creation |
| `twenty_is_multiworkspace_enabled` | `false` | Upstream single-workspace mode default |
| `twenty_environment` | `{}` | Additional string environment values; requires `APP_SECRET` (32+ characters) and `SERVER_URL` |
| `twenty_wait_timeout` | `600` | Seconds to wait for Compose health checks |
| `twenty_bootstrap_enabled` | `false` | Run the optional API bootstrap after deployment |
| `twenty_bootstrap_admin_email` | `''` | First break-glass server-admin email; required when bootstrap is enabled |
| `twenty_bootstrap_admin_password` | `''` | First break-glass password (16+ characters); required when enabled |
| `twenty_bootstrap_workspace_name` | `''` | First workspace display name; required when enabled |
| `twenty_bootstrap_captcha_token` | `''` | Optional CAPTCHA token for sign-up endpoints |
| `twenty_bootstrap_admin_users` | `[]` | Additional users with `email`, `password`, and `role_id` (the workspace admin role ID) |
| `twenty_bootstrap_api_keys` | `[]` | API key records with `name`, `role_id`, and ISO 8601 `expires_at` |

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

## Account bootstrap

Bootstrap is off by default. Enable it with the first-admin email and password,
workspace name, and `twenty_bootstrap_enabled: true`. The role signs in or signs
up that user, creates the first workspace when needed, and records the result in
`twenty_bootstrap_result`. Twenty grants the first user full server-admin access;
API calls and secret-bearing facts use `no_log: true`.

Additional admin users are invited with the supplied workspace `role_id`. Each
entry needs an email, a password for completing sign-up, and the admin role ID.
The role checks current membership and pending invitations before changing state.
Named API key records are created only when no key with the same name exists.
Their input requires a role ID and ISO 8601 expiry time. Twenty's public
`createApiKey` GraphQL mutation creates the record but does not return its
bearer-token secret; this role does not expose a generated token. Use Twenty's
supported secret-generation workflow separately if a client needs the token.

The bootstrap uses Twenty's public `checkUserExists`, `signIn`, `signUp`,
`signUpInNewWorkspace`, `signUpInWorkspace`, `findWorkspaceInvitations`,
`sendInvitations`, and `createApiKey` operations. See the tagged [auth resolver][auth],
[invitation resolver][invitation], and [API key resolver][api-key].

## Upgrade, backup, and restore

Renovate proposes stable Twenty tag and image-digest updates together. For a
manual upgrade, update `twenty_version`, `twenty_image_digest`, and
`twenty_compose_sha256` as one change. Compute the Compose checksum from the
official file at `twenty_compose_url`, review the corresponding upstream release,
and run the render contract and Molecule idempotence checks before deployment.

Before upgrades or restores, back up the database, local storage when
`STORAGE_TYPE=local` (the `twenty_local_storage_path` directory, or the upstream
named volume when that is empty), and the application secrets. Use a consistent
provider backup for external databases. Restore the database and volume from the
same backup point with matching secrets, then start the generated Compose project.
For external object storage, use its versioned or snapshot backup.

The role writes project directories with mode `0700` and files with mode `0600`.
Tasks handling rendered secrets and Compose output use `no_log`. Containers restart
only when Compose detects a changed configuration. Check mode validates inputs and
reports file changes; it does not run Compose or claim runtime health.

## Version provenance

Release: <https://github.com/twentyhq/twenty/releases/tag/twenty/v2.73.0>.
Source: <https://raw.githubusercontent.com/twentyhq/twenty/twenty/v2.73.0/packages/twenty-docker/docker-compose.yml>.
SHA-256: `75cc79c0c273f316de1371b99471c021538e73d9c44c6b29d4070828101cfa3a`.
The official v2.73.0 Compose file has no separate checksum asset and hashes to
the same value as the previous pin. The image index digest is published on
[Docker Hub](https://hub.docker.com/layers/twentycrm/twenty/v2.73.0/images/sha256-b9fe2e76c26eba1fbe0b1ef52933f56c05aeabb3c1373ef6b8efafdd607290ca).
Email variable names follow the [self-host setup guide](https://docs.twenty.com/developers/self-host/capabilities/setup#email-configuration).
It documents `EMAIL_DRIVER=smtp` and its host, port, user, and password settings.
Twenty's [email configuration][email-config] and [email driver enum][email-enum]
define the `logger` default.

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
sanity_source="$(mktemp -d)/ansible_collections/jacobpevans/twenty"
mkdir -p "$sanity_source"
git archive HEAD | tar -x -C "$sanity_source"
(cd "$sanity_source" && ansible-test sanity --docker)
ANSIBLE_ROLES_PATH=roles ansible-playbook -i localhost, tests/syntax.yml --syntax-check
ansible-lint
ANSIBLE_ROLES_PATH=roles ansible-playbook -i localhost, tests/render.yml
ANSIBLE_ROLES_PATH=roles ansible-playbook -i localhost, tests/render.yml
ansible-galaxy collection build
```

`ansible-test` expects a collection at its canonical
`ansible_collections/jacobpevans/twenty` source path, so the commands above
archive the checked-out source into a temporary directory first.

The render scenario uses test-only credentials, downloads the checksum-pinned
upstream file, and validates all four local/external PostgreSQL and Redis
combinations with native `docker compose config`. It checks dependency gates,
secret escaping, storage and email settings, lockdown variables, image digest,
journald logging, isolated Redis persistence, host binding, and file permissions.
The second run must report `changed=0`. These tests
validate configuration and render idempotence; deployment health and runtime
idempotence require a Docker host and a real application converge.

License: Apache-2.0. Twenty and its images retain their upstream licenses.

[auth]: https://github.com/twentyhq/twenty/blob/twenty/v2.73.0/packages/twenty-server/src/engine/core-modules/auth/auth.resolver.ts
[invitation]: https://github.com/twentyhq/twenty/tree/twenty/v2.73.0/packages/twenty-server/src/engine/core-modules/workspace-invitation
[api-key]: https://github.com/twentyhq/twenty/blob/twenty/v2.73.0/packages/twenty-server/src/engine/core-modules/api-key/api-key.resolver.ts
[email-config]: https://github.com/twentyhq/twenty/blob/twenty/v2.73.0/packages/twenty-server/src/engine/core-modules/twenty-config/config-variables.ts
[email-enum]: https://github.com/twentyhq/twenty/blob/twenty/v2.73.0/packages/twenty-server/src/engine/core-modules/email/enums/email-driver.enum.ts
