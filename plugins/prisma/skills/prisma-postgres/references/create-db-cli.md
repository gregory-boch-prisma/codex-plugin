# create-db-cli

Use `create-db` for instant Prisma Postgres provisioning from the terminal.

## Priority

CRITICAL

## Why It Matters

`create-db` is the fastest way to get a working Prisma Postgres instance for development, demos, and CI previews. It can also emit machine-readable output and write env variables directly.

## Commands

Reuse the current connection when possible. Pick one creation command and capture its output privately. Each invocation creates a separate database.

```bash
npx create-db@latest
npx create-db@latest create [options]
npx create-db@latest regions
```

Aliases:

```bash
npx create-pg@latest
npx create-postgres@latest
```

## Command discovery (`--help`)

Always use `--help` first when integrating CLI commands:

```bash
npx create-db@latest --help
npx create-db@latest create --help
npx create-db@latest regions --help
npx create-db@latest status --help
npx create-db@latest claim --help
```

Top-level commands currently exposed:

- `create` (default) to provision a database
- `regions` to list available regions
- `status [projectId]` to check whether the database is still unclaimed. Without an ID, it checks the database behind `CLAIM_URL` in `.env`, or in the file passed with `--env`
- `claim <projectId>` to recover the claim link without creating a replacement

## `create` options

| Flag | Shorthand | Description |
|---|---|---|
| `--region [string]` | `-r` | Region choice: `ap-southeast-1`, `ap-northeast-1`, `eu-central-1`, `eu-west-3`, `us-east-1`, `us-west-1` |
| `--interactive [boolean]` | `-i` | Open region selector |
| `--json [boolean]` | `-j` | Output machine-readable JSON |
| `--env [string]` | `-e` | Write `DATABASE_URL`, `DATABASE_URL_POOLED`, `CLAIM_URL` and `DATABASE_EXPIRES_AT` into a target `.env` |
| `--ttl [string]` | `-t` | Auto-delete after a TTL like `30m` or `1h-72h` (default and maximum `72h`) |
| `--copy [boolean]` | `-c` | Copy the connection string to the clipboard |
| `--quiet [boolean]` | `-q` | Write only the connection string to stdout and the claim reminder to stderr |
| `--open [boolean]` | `-o` | Open the claim URL in your browser |

## Lifecycle and claim flow

- For every database you create, give the owner the claim URL and the exact deletion time in your private final reply. Copy the full `claimUrl` and UTC `deletionDate` from `--json` unchanged.
- The user can claim the database with a free Prisma account before that time to keep it. Unclaimed databases are deleted after 72 hours by default. A shorter `--ttl` changes the deadline.
- Keep the connection string private. Store `connectionString` as `DATABASE_URL` in the app's private environment. When the response has `pooledConnectionString`, store it as `DATABASE_URL_POOLED`. Use the pooled string in the app at runtime and `connectionString` for migrations and Prisma Studio. Never paste credentials or the raw JSON into chat or logs.
- Before sharing or deploying an app, ask the user to claim the database first. Share only the app link with teammates. Keep the claim link and `.env` out of shared messages and commits.
- Reuse this database. After a run that succeeded, running the command again creates a different one. Keep the original `projectId` and `deletionDate`. With `--env`, the file holds the deadline as `DATABASE_EXPIRES_AT`. It belongs to the database behind `CLAIM_URL`. When the response has no connection string, `--env` keeps an existing `DATABASE_URL`, which may point to a different database.
- If the command was stopped before it printed a result, run it again in the same folder, within an hour of the first run. With create-db 1.12.0 or later you can get the same database, with `"reused": true`. If a run failed, do what `hint` says.
- Even when the CLI exits with code 1, check for a project ID, link and deadline. A `no_connection_string` error means the database exists. Give the owner the returned link and deadline so they can claim it and retrieve credentials in Console.
- If the link is lost, use `npx create-db@latest claim <projectId> --json`. This prints a link for the user to open. It does not sign them in or claim the database. With `--json`, `status` and `claim` include `deletionDate` for an unclaimed database when the service provides it. If the service sends no time, `status` without an ID uses `DATABASE_EXPIRES_AT` from the env file. Neither command returns a connection string. A `claimed_or_deleted` result is ambiguous. Check Prisma Console to confirm ownership.

## Programmatic usage (library API)

You can also use `create-db` programmatically in Node.js/Bun instead of shelling out to the CLI.

Install:

```bash
npm install create-db
# or
bun add create-db
```

Use the connection in the current process. Check `configured` before connecting. If the worker omits credentials, the user can still claim this database.

```ts
import { create, isDatabaseError } from "create-db";

async function provision() {
  const result = await create({
    region: "us-east-1",
    userAgent: "my-app/1.0.0",
  });

  if (isDatabaseError(result)) throw new Error("Database creation failed");
  if (result.connectionString) process.env.DATABASE_URL = result.connectionString;
  if (result.pooledConnectionString) process.env.DATABASE_URL_POOLED = result.pooledConnectionString;
  return {
    configured: Boolean(result.connectionString),
    projectId: result.projectId,
    claimUrl: result.claimUrl,
    deletionDate: result.deletionDate,
  };
}
```

List regions programmatically:

```ts
import { regions } from "create-db";

const available = await regions();
console.log(available);
```

Programmatic `create()` defaults to `us-east-1` if no region is passed.

## Common patterns (choose one)

Before writing to `.env`, check that it isn't a symlink. If `.gitignore` in the project has no rule for `.env`, add one. In a Git repository, also check that `git ls-files -- .env` prints nothing and that `git check-ignore -v -- .env` names that rule, because an ignore rule cannot protect a tracked file. A project that isn't a Git repository yet needs only the rule. If `.env` is tracked, or the project is read-only, use a private environment variable instead.

```bash
# quick database
npx create-db@latest

# region-specific database
npx create-db@latest --region eu-central-1

# interactive region selection
npx create-db@latest --interactive

# only after verifying that Git ignores this untracked file
npx create-db@latest --env .env

# auto-delete sooner
npx create-db@latest --ttl 2h

# copy connection string to clipboard
npx create-db@latest --copy

# send the connection string to stdout and the claim reminder to stderr
npx create-db@latest --quiet

# capture JSON privately because it contains credentials
npx create-db@latest --json
```

## References

- [npx create-db docs](https://www.prisma.io/docs/postgres/npx-create-db)
