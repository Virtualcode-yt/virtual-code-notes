# Express.js with TypeScript — Basic Setup

A beginner-friendly backend setup guide by **Virtual Code**.

## 1. Initialize the project

Install Node.js (22 or newer recommended), then run:

```bash
mkdir express-typescript
cd express-typescript
npm init -y
```

## 2. Install dependencies

```bash
npm install express cors dotenv
npm install -D typescript tsx @types/node @types/express @types/cors
```

## 3. Configure TypeScript

```bash
npx tsc --init
```

Replace `tsconfig.json` with:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "./src",
    "outDir": "./dist",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*.ts"],
  "exclude": ["node_modules", "dist"]
}
```

## 4. Create the server file

Create a `src` folder and add `server.ts` inside it.

```typescript
import "dotenv/config";
import express, { type Request, type Response } from "express";
import cors from "cors";

const app = express();

app.use(cors());
app.use(express.json());

const PORT = Number(process.env.PORT || 5000);

app.get("/", (req: Request, res: Response) => {
  res.json({ message: "Server is running!" });
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```

## 5. Update package.json

Add or update these fields in your existing `package.json`. Keep the dependencies and other existing fields.

```json
{
  "type": "module",
  "main": "dist/server.js",
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "build": "tsc",
    "start": "node dist/server.js"
  }
}
```

## 6. Configure environment variables

Create `.env` and `.env.example` in the project root:

```env
PORT=5000
```

## 7. Create .gitignore

```gitignore
node_modules/
dist/
.env
*.log
```

## 8. Final folder structure

```text
express-typescript/
├── src/
│   └── server.ts
├── .env
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── tsconfig.json
```

## 9. Run the development server

```bash
npm run dev
```

Open http://localhost:5000 in your browser.

Expected response:

```json
{"message":"Server is running!"}
```

## 10. Build and run for production

Stop the development server with Ctrl+C, then run:

```bash
npm run build
npm start
```

TypeScript compiles the source files into JavaScript in the `dist` folder.

> This is a basic learning setup. Restrict CORS and add appropriate security and validation before using it in production.

---

**Created by Virtual Code.** If this guide helped you, star the repository and subscribe on YouTube. Happy coding!
