# Prisma Postgres Setup

Configure Prisma with Prisma Postgres (Managed).

## Overview

Prisma Postgres is a serverless, managed PostgreSQL database optimized for Prisma.

## Choose the setup path

Reuse an existing database when available. If the user needs a temporary hosted database without signing up, follow [Hosted Postgres without an account](../SKILL.md#hosted-postgres-without-an-account). Keep the original project and send its full claim URL and exact deletion time to its owner privately.

## Account setup via CLI

Before writing to `.env`, check that it isn't a symlink. Run `git ls-files -- .env` and require success with no output. Require `git check-ignore -q -- .env` to exit 0. Use `git check-ignore -v -- .env` to verify that a rule in the project's own `.gitignore` excludes the file. An ignore rule cannot protect a tracked file. If any check fails or the project is read-only, use a private environment variable instead.

If the user wants a new database in their Prisma account and it is safe to write `.env`, use the signed-in workflow:

```bash
prisma init --db
```

This will:
1. Log you into Prisma Data Platform.
2. Create a new project and database instance.
3. Update your `.env` with the connection string.

## Connection String

For Prisma CLI flows and Accelerate-style usage, you may see a `prisma+postgres://` URL.

For Prisma Client with a driver adapter in Node.js, prefer the direct TCP connection string from the Prisma Postgres dashboard:

```env
DATABASE_URL="postgres://identifier:key@db.prisma.io:5432/postgres?sslmode=require"
```

## 1. Schema Configuration

In `prisma/schema.prisma`:

```prisma
datasource db {
  provider = "postgresql" // Use postgresql provider
}

generator client {
  provider = "prisma-client"
  output   = "../generated"
}
```

## 2. Config Configuration

In `prisma.config.ts`:

```typescript
import { defineConfig, env } from 'prisma/config'

export default defineConfig({
  schema: 'prisma/schema.prisma',
  datasource: {
    url: env('DATABASE_URL'),
  },
})
```

## Driver Adapter

Use a driver adapter for Prisma Postgres in the standard SQL workflow.

### Recommended for standard Node.js apps

1. Install adapter and driver:
   ```bash
   npm install @prisma/adapter-pg pg
   ```

2. Use the direct TCP connection string from Prisma Console:
   ```typescript
   import 'dotenv/config'
   import { PrismaClient } from '../generated/client'
   import { PrismaPg } from '@prisma/adapter-pg'

   const adapter = new PrismaPg({ connectionString: process.env.DATABASE_URL })
   const prisma = new PrismaClient({ adapter })
   ```

`PrismaPg` also accepts the connection string directly:

```typescript
const adapter = new PrismaPg(process.env.DATABASE_URL!)
const prisma = new PrismaClient({ adapter })
```

For PostgreSQL prepared statement naming, pass adapter options as the second argument:

```typescript
import { createHash } from 'node:crypto'

const adapter = new PrismaPg(process.env.DATABASE_URL!, {
  statementNameGenerator: ({ sql }) =>
    `prisma_${createHash('sha1').update(sql).digest('hex').slice(0, 16)}`,
})
```

### Edge/serverless option

Use the Prisma Postgres serverless driver only when you need HTTP/WebSocket transport in environments like Workers or Edge Functions:

```bash
npm install @prisma/adapter-ppg @prisma/ppg
```

```typescript
import { PrismaClient } from '../generated/client'
import { PrismaPostgresAdapter } from '@prisma/adapter-ppg'

const prisma = new PrismaClient({
  adapter: new PrismaPostgresAdapter({
    connectionString: process.env.PRISMA_DIRECT_TCP_URL,
  }),
})
```

This serverless driver is the specialized path for HTTP/WebSocket-based edge and serverless runtimes, not the default recommendation for standard Node.js apps.

## Features

- **Serverless**: Scales to zero.
- **Caching**: Prisma Postgres has no query cache of its own. Cache reads in your application.
- **Real-time**: Database events (Pulse).

## Using with Prisma Client

Use the Prisma Postgres adapter shown above when instantiating Prisma Client.
