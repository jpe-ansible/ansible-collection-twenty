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

[auth]: https://github.com/twentyhq/twenty/blob/twenty/v2.73.0/packages/twenty-server/src/engine/core-modules/auth/auth.resolver.ts
[invitation]: https://github.com/twentyhq/twenty/tree/twenty/v2.73.0/packages/twenty-server/src/engine/core-modules/workspace-invitation
[api-key]: https://github.com/twentyhq/twenty/blob/twenty/v2.73.0/packages/twenty-server/src/engine/core-modules/api-key/api-key.resolver.ts
