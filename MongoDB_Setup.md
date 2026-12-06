# MongoDB Atlas Setup with Express.js + TypeScript

A beginner-friendly guide by **Virtual Code** to connect an Express TypeScript backend to MongoDB Atlas using Mongoose.

## 1. Prerequisites

- Node.js and npm
- An Express + TypeScript project
- A MongoDB Atlas account

## 2. Create a MongoDB Atlas database

1. Visit [MongoDB Atlas](https://www.mongodb.com/atlas).
2. Create a project and a free cluster, if available.
3. Under Database Access, create a database user with a strong password.
4. Under Network Access, allow your current IP address.
5. Open your cluster, click Connect, select Drivers and copy the connection string.

Avoid allowing access from all IP addresses unless necessary. Never share your database credentials.

## 3. Install Mongoose

```bash
npm install mongoose
```

Mongoose includes TypeScript types, so no separate `@types/mongoose` package is needed.

## 4. Configure environment variables

Add the following to `.env` in the project root:

```env
PORT=5000
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster-host>/myapp?retryWrites=true&w=majority
```

Replace the placeholders with your Atlas credentials and host. URL-encode special characters in the password. Keep `.env` in `.gitignore` and use placeholders in `.env.example`.

## 5. Create the database connection

Create `src/config/db.ts`:

```ts
import mongoose from "mongoose";

export const connectDB = async (): Promise<void> => {
  const uri = process.env.MONGODB_URI;

  if (!uri) {
    throw new Error("MONGODB_URI is not configured");
  }

  await mongoose.connect(uri);
  console.log("MongoDB connected successfully");
};
```

## 6. Connect MongoDB to the Express server

Update `src/server.ts` (ES Modules with NodeNext configuration):

```ts
import "dotenv/config";
import express from "express";
import cors from "cors";
import { connectDB } from "./config/db.js";

const app = express();
const PORT = Number(process.env.PORT || 5000);

app.use(cors());
app.use(express.json());

app.get("/", (_req, res) => {
  res.json({ message: "Server is running" });
});

const startServer = async () => {
  try {
    await connectDB();
    app.listen(PORT, () => {
      console.log(`Server running on port ${PORT}`);
    });
  } catch (error) {
    console.error("Failed to start server:", error);
    process.exit(1);
  }
};

void startServer();
```

If your project already has `app.ts`, import that app instead of creating another Express application.

## 7. Create a sample model

Create `src/models/user.model.ts`:

```ts
import { Schema, model } from "mongoose";

const userSchema = new Schema(
  {
    name: { type: String, required: true, trim: true },
    email: { type: String, required: true, unique: true, lowercase: true, trim: true },
  },
  { timestamps: true }
);

export const User = model("User", userSchema);
```

This defines a sample model; it does not create an API or insert records automatically.

## 8. Folder structure

```text
src/
├── config/
│   └── db.ts
├── models/
│   └── user.model.ts
└── server.ts
.env
.env.example
.gitignore
package.json
tsconfig.json
```

## 9. Run the project

```bash
npm run dev
```

Expected terminal output:

```text
MongoDB connected successfully
Server running on port 5000
```

Open http://localhost:5000 to test the server.

To verify the production build:

```bash
npm run build
npm start
```

Stop the development server before starting the production server on the same port.

## 10. Common errors

| Error | What to check |
| --- | --- |
| Authentication failed | Database username, password and URL encoding |
| Server selection timeout | Atlas IP allowlist, cluster status and network connectivity |
| MONGODB_URI is not configured | `.env` location and variable name |
| DNS/SRV error | Connection string and DNS/network configuration |

---

**Created by Virtual Code.** Star the repository if this guide helped you. Happy coding!
