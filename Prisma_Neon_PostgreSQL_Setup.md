# Prisma ORM + Neon PostgreSQL Setup

A beginner-friendly guide to connecting an Express.js + TypeScript backend to Neon PostgreSQL using Prisma ORM.

**By Virtual Code**

## 1. Prerequisites

- Node.js 22.12+ (or a supported newer LTS release)
- An Express + TypeScript project using ES modules and NodeNext
- A Neon account

This guide targets Prisma ORM 7. If starting from scratch, follow the Express TypeScript setup guide first.

## 2. Create a Neon PostgreSQL Database

1. Visit [Neon](https://neon.com/) and sign in.
2. Create a project and select a region.
3. Open the connection dialog and select your database and role.
4. Copy the pooled connection string for your application and the direct (non-pooled) connection string for migrations.

## 3. Install Dependencies

```bash
npm install @prisma/client@7 @prisma/adapter-pg@7 pg dotenv
npm install -D prisma@7 @types/pg
```

Keep the Prisma packages on matching versions.

## 4. Initialize Prisma

```bash
npx prisma init --datasource-provider postgresql --output ../src/generated/prisma
```

## 5. Configure Environment Variables

Add these values to `.env`, replacing the placeholders with the actual Neon connection strings:

```env
PORT=5000
DATABASE_URL="postgresql://USER:PASSWORD@POOLED_HOST/DB_NAME?sslmode=require"
DIRECT_URL="postgresql://USER:PASSWORD@DIRECT_HOST/DB_NAME?sslmode=require"
```

Keep any additional parameters provided by Neon. Never commit credentials. Add `.env` to `.gitignore`.

## 6. Configure Prisma

Update `prisma.config.ts` in the project root:

```ts
import "dotenv/config";
import { defineConfig, env } from "prisma/config";

export default defineConfig({
  schema: "prisma/schema.prisma",
  migrations: { path: "prisma/migrations" },
  datasource: { url: env("DIRECT_URL") },
});
```

The CLI uses the direct connection, while the application uses the pooled connection.

## 7. Create a Prisma Model

Update `prisma/schema.prisma`:

```prisma
generator client {
  provider = "prisma-client"
  output   = "../src/generated/prisma"
  moduleFormat = "esm"
  importFileExtension = "js"
}

datasource db {
  provider = "postgresql"
}

model User {
  id        Int      @id @default(autoincrement())
  name      String
  email     String   @unique
  createdAt DateTime @default(now())
}
```

## 8. Run Database Migration

```bash
npx prisma migrate dev --name init
npx prisma generate
```

Migration creates the database table. Generation creates the typed Prisma Client. Run generation again after schema changes. Use a development database for `migrate dev`; use `npx prisma migrate deploy` for applying committed migrations in production.

## 9. Create Prisma Client

Create `src/config/prisma.ts`:

```ts
import "dotenv/config";
import { PrismaPg } from "@prisma/adapter-pg";
import { PrismaClient } from "../generated/prisma/client.js";

const connectionString = process.env.DATABASE_URL;
if (!connectionString) {
  throw new Error("DATABASE_URL is missing");
}

const adapter = new PrismaPg({ connectionString });
export const prisma = new PrismaClient({ adapter });
```

Reuse this client throughout the application.

## 10. Create Basic CRUD APIs

Create or update `src/server.ts` (Express 5):

```ts
import "dotenv/config";
import express from "express";
import cors from "cors";
import { prisma } from "./config/prisma.js";

const app = express();
app.use(cors());
app.use(express.json());

app.get("/", (_req, res) => {
  res.json({ message: "API is running" });
});

app.post("/users", async (req, res) => {
  const { name, email } = req.body ?? {};
  if (typeof name !== "string" || !name.trim() ||
      typeof email !== "string" || !email.includes("@")) {
    res.status(400).json({ message: "Valid name and email are required" });
    return;
  }
  const user = await prisma.user.create({ data: { name, email } });
  res.status(201).json(user);
});

app.get("/users", async (_req, res) => {
  res.json(await prisma.user.findMany());
});

app.patch("/users/:id", async (req, res) => {
  const id = Number(req.params.id);
  const { name } = req.body ?? {};
  if (!Number.isSafeInteger(id) || id <= 0 ||
      typeof name !== "string" || !name.trim()) {
    res.status(400).json({ message: "Invalid ID or name" });
    return;
  }
  res.json(await prisma.user.update({ where: { id }, data: { name } }));
});

app.delete("/users/:id", async (req, res) => {
  const id = Number(req.params.id);
  if (!Number.isSafeInteger(id) || id <= 0) {
    res.status(400).json({ message: "Invalid ID" });
    return;
  }
  await prisma.user.delete({ where: { id } });
  res.status(204).send();
});

const port = Number(process.env.PORT || 5000);
app.listen(port, () => console.log(`Server running on port ${port}`));
```

These are learning examples, not production-ready public endpoints. Add authentication, authorization, stronger validation and error handling before deployment (including duplicate email and missing-record errors).

## 11. Run and Test

Ensure your `package.json` contains `"type": "module"` and these scripts (merge into the existing file):

```json
{
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "build": "prisma generate && tsc",
    "start": "node dist/server.js"
  }
}
```

Use `rootDir: "./src"`, `outDir: "./dist"`, `module: "NodeNext"`, `moduleResolution: "NodeNext"` and `include: ["src"]` in `tsconfig.json`.

```bash
npm run dev
```

Use Postman or another API client:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | /users | Create user |
| GET | /users | List users |
| PATCH | /users/1 | Update name |
| DELETE | /users/1 | Delete user |

Example POST body (JSON):

```json
{
  "name": "Rahul",
  "email": "rahul@example.com"
}
```

Use the actual returned ID for update and delete requests.

## 12. Open Prisma Studio

```bash
npx prisma studio
```

Open the URL printed in your terminal to view and manage database records locally.

## 13. Folder Structure

```text
project/
├── prisma/
│   ├── migrations/
│   └── schema.prisma
├── src/
│   ├── config/prisma.ts
│   ├── generated/prisma/
│   └── server.ts
├── .env
├── .gitignore
├── prisma.config.ts
├── package.json
└── tsconfig.json
```

Add `src/generated/prisma/`, `node_modules/`, `dist/` and `.env` to `.gitignore`. Commit the schema, migrations, config and package lockfile. Regenerate the client during setup/build.

## Useful Resources

- [Prisma documentation](https://www.prisma.io/docs)
- [Neon documentation](https://neon.com/docs)

**Happy Coding — Virtual Code**
