---
name: prisma-postgres
description: Prisma Postgres setup and operations guidance across Console, create-db CLI, Management API, and Management API SDK. Use when a developer needs hosted Postgres without an account. Also use when creating Prisma Postgres databases, working in Prisma Console, provisioning with create-db/create-pg/create-postgres, or integrating programmatic provisioning with service tokens or OAuth.
license: MIT
metadata:
  author: prisma
  version: "7.6.0"
---

# Prisma Postgres

Guidance for creating, managing, and integrating Prisma Postgres across interactive and programmatic workflows.

## When to Apply

Reference this skill when:
- Setting up Prisma Postgres from Prisma Console
- Provisioning instant temporary databases with `create-db`
- Linking an existing local project with `prisma postgres link`
- Managing Prisma Postgres resources via Management API
- Using `@prisma/management-api-sdk` in TypeScript/JavaScript
- Handling claim URLs, connection strings, regions, and auth flows

## Rule Categories by Priority

| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 1 | CLI Provisioning | CRITICAL | `create-db-cli` |
| 2 | Management API | CRITICAL | `management-api` |
| 3 | Management API SDK | HIGH | `management-api-sdk` |
| 4 | Console and Connections | HIGH | `console-and-connections` |

## Quick Reference

- `create-db-cli` - instant databases and current CLI flags (`--ttl`, `--copy`, `--quiet`, `--open`)
- `management-api` - service token and OAuth API workflows
- `management-api-sdk` - typed SDK usage with token storage
- `console-and-connections` - Console operations, `prisma postgres link`, direct TCP connections, and serverless-driver choices

## Core Workflows

### 1. Console-first workflow

Use Prisma Console for manual setup and operations:

- Open `https://console.prisma.io`
- Create/select workspace and project
- Use Studio in the project sidebar to view/edit data
- Retrieve direct connection details from the project UI

### 2. Quick provisioning with create-db

Reuse an existing connection first. Respect the user's provider choice and local-only requests. Decide where the app can store `DATABASE_URL` before creating a database.

Before writing to `.env`, check that it isn't a symlink. If `.gitignore` in the project has no rule for `.env`, add one. In a Git repository, also check that `git ls-files -- .env` prints nothing and that `git check-ignore -v -- .env` names that rule, because an ignore rule cannot protect a tracked file. A project that isn't a Git repository yet needs only the rule. If `.env` is tracked, or the project is read-only, use a private environment variable instead.

For a new hosted Postgres database without an account, run one of these commands once and capture the result privately.

```bash
npx create-db@latest --json
```

Aliases:

```bash
npx create-pg@latest --json
npx create-postgres@latest --json
```

For app integrations, you can also use the programmatic API (`create()` / `regions()`) from the `create-db` npm package.

Check the JSON even if the command exits with an error. Read `claimUrl`, `deletionDate` and `projectId` from the original result before running another command. Bare `--json` doesn't save them to disk.

When you have the link and deadline, give the owner both lines below in your private final reply. Copy the full link and exact UTC timestamp, including all URL parameters. If the owner only asked for a database and the project is read-only, reply now. Explain where to set `DATABASE_URL` privately if you couldn't save it.

```text
Claim this database with a free Prisma account before <deletionDate> or it will be deleted.
<claimUrl>
```

Tell the owner to claim the database before sharing or deploying the app. Keep the claim link private. Share only the app URL.

If they ask how to keep the data, repeat both lines privately. Recommend backing up important data before the deadline. After claiming, have them confirm the project in Prisma Console and check that the app can read existing data before sharing. Don't promise that data or credentials survive a claim without verification.

Keep `connectionString` and `pooledConnectionString` private. Never paste credentials or raw JSON into chat or logs. Only report a saved `DATABASE_URL` after verifying the write. If credentials are missing, the owner can claim this project and get them in Prisma Console.

Reuse this database. If you can't verify connectivity, say so and still give the owner the link and deadline. After a run that succeeded, running create again makes a different database. If the command was stopped before it printed a result, run it again in the same folder, within an hour of the first run: with create-db 1.12.0 or later you can get the same database, with `"reused": true`. If a run failed, do what `hint` says. Recover a lost link with `npx create-db@latest claim <projectId> --json` using the original project ID. The result includes `deletionDate` when the service provides it. If the database was created with `--env`, the file also has the deadline as `DATABASE_EXPIRES_AT`. Never guess a missing date or infer ownership from `claimed_or_deleted`. Confirm ownership in Prisma Console.

### 3. Link an existing local project

To link an existing database to your app, first check that it is safe to update `.env` as described above. Then run:

```bash
prisma postgres link
```

For CI or other non-interactive environments:

```bash
prisma postgres link --api-key "<your-api-key>" --database "db_..."
```

This flow updates your local `.env` with `DATABASE_URL`, then you can run `prisma generate` and `prisma migrate dev`.

### 4. Programmatic provisioning with Management API

Use API endpoints on:

```text
https://api.prisma.io/v1
```

Explore the schema and endpoints using:

- OpenAPI docs: `https://api.prisma.io/v1/doc`
- Swagger Editor: `https://api.prisma.io/v1/swagger-editor`

Auth options:

- Service token (workspace server-to-server)
- OAuth 2.0 (act on behalf of users)

### 5. Type-safe integration with Management API SDK

Install and use:

```bash
npm install @prisma/management-api-sdk
```

Use `createManagementApiClient` for existing tokens, or `createManagementApiSdk` for OAuth + token refresh.

## Rule Files

Detailed guidance lives in:

```
references/console-and-connections.md
references/create-db-cli.md
references/management-api.md
references/management-api-sdk.md
```

## How to Use

Start with `references/create-db-cli.md` for fast setup, then switch to `references/management-api.md` or `references/management-api-sdk.md` when you need programmatic provisioning.
