# Twenty role

`jacobpevans.twenty.twenty` deploys Twenty CRM using the upstream Docker Compose
release and a native override. The managed Linux host must already provide Docker
Engine and Docker Compose 2.24.4 or newer.

See the [collection usage guide](../../README.md#use) for a complete playbook and
the [input contract](../../README.md#inputs) for PostgreSQL, Redis, storage, and
mail settings. The role's defaults are defined in [defaults/main.yml](defaults/main.yml).

Supply application credentials through runtime variables. The role validates
inputs before applying Compose configuration. Its native render tests cover all
four local/external PostgreSQL and Redis combinations and repeat-converge
idempotence; see the [validation guide](../../README.md#validate).
