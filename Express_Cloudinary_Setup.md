# Express.js + TypeScript with Cloudinary

A beginner-friendly guide to setting up an Express.js + TypeScript API that uploads, reads and deletes images using Cloudinary.

**By Virtual Code**

## 1. Prerequisites

- Node.js 22 or newer
- npm
- An Express.js + TypeScript project
- A Cloudinary account

If you do not already have an Express project, follow `Express_TypeScript_Setup.md` first.

## 2. Create a Cloudinary Account

1. Sign in to [Cloudinary](https://cloudinary.com/).
2. Open the Cloudinary console dashboard.
3. Copy the **Cloud Name**, **API Key** and **API Secret** from the **API Environment variable** or **Product Environment Credentials** section.

Never commit the API secret or expose it to client-side code.

## 3. Install Dependencies

From the Express project root, run:

```bash
npm install cloudinary multer
npm install -D @types/multer
```

`cloudinary` communicates with Cloudinary, while `multer` receives multipart/form-data files in Express.

## 4. Configure Environment Variables

Add these values to `.env`:

```env
PORT=5000
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Create or update `.env.example` with placeholders:

```env
PORT=5000
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

Ensure `.env` is ignored by Git:

```gitignore
node_modules/
dist/
.env
*.log
```

## 5. Configure Cloudinary

Create `src/config/cloudinary.ts`:

```ts
import "dotenv/config";
import { v2 as cloudinary } from "cloudinary";

const cloudName = process.env.CLOUDINARY_CLOUD_NAME;
const apiKey = process.env.CLOUDINARY_API_KEY;
const apiSecret = process.env.CLOUDINARY_API_SECRET;

if (!cloudName || !apiKey || !apiSecret) {
  throw new Error("Cloudinary environment variables are missing");
}

cloudinary.config({
  cloud_name: cloudName,
  api_key: apiKey,
  api_secret: apiSecret,
  secure: true,
});

export { cloudinary };
```

Import `"dotenv/config"` before this module is used, or load it in `src/server.ts` before importing local modules. With ES modules and static imports, use this order in `server.ts`:

```ts
import "dotenv/config";
import "./config/cloudinary.js";
```

The cloudinary configuration module can also read `process.env.CLOUDINARY_URL` if you prefer a single environment variable. Keep the three-variable configuration above for a clear beginner setup.

## 6. Configure Multer

Create `src/config/multer.ts`:

```ts
import multer from "multer";

const allowedMimeTypes = new Set([
  "image/jpeg",
  "image/png",
  "image/webp",
]);

export const upload = multer({
  storage: multer.memoryStorage(),
  limits: {
    fileSize: 5 * 1024 * 1024,
  },
  fileFilter: (_req, file, callback) => {
    if (allowedMimeTypes.has(file.mimetype)) {
      callback(null, true);
      return;
    }

    callback(new Error("Only JPEG, PNG and WebP images are allowed"));
  },
});
```

The file remains in memory and is then streamed to Cloudinary. The 5 MB limit is configurable.

## 7. Create an Upload Route

Create `src/routes/image.routes.ts`:

```ts
import { Router } from "express";
import type { UploadApiResponse } from "cloudinary";
import { cloudinary } from "../config/cloudinary.js";
import { upload } from "../config/multer.js";

export const imageRouter = Router();

const uploadBuffer = (
  buffer: Buffer,
  folder: string
): Promise<UploadApiResponse> =>
  new Promise((resolve, reject) => {
    const stream = cloudinary.uploader.upload_stream(
      {
        folder,
        resource_type: "image",
      },
      (error, result) => {
        if (error) {
          reject(error);
          return;
        }

        if (!result) {
          reject(new Error("Cloudinary did not return an upload result"));
          return;
        }

        resolve(result);
      }
    );

    stream.end(buffer);
  });

imageRouter.post(
  "/upload",
  upload.single("image"),
  async (req, res) => {
    try {
      if (!req.file) {
        res.status(400).json({ message: "An image file is required" });
        return;
      }

      const result = await uploadBuffer(req.file.buffer, "express-typescript");

      res.status(201).json({
        message: "Image uploaded",
        url: result.secure_url,
        publicId: result.public_id,
      });
    } catch (error) {
      console.error("Cloudinary upload failed:", error);
      res.status(500).json({ message: "Image upload failed" });
    }
  }
);

imageRouter.delete("/", async (req, res) => {
  try {
    const publicId =
      typeof req.body?.publicId === "string"
        ? req.body.publicId.trim()
        : "";
    if (!publicId) {
      res.status(400).json({ message: "publicId is required" });
      return;
    }

    await cloudinary.uploader.destroy(publicId);
    res.status(200).json({ message: "Image deleted" });
  } catch (error) {
    console.error("Cloudinary delete failed:", error);
    res.status(500).json({ message: "Image deletion failed" });
  }
});
```

The delete route is shown for learning purposes. Send the public ID in the JSON request body, for example `{"publicId":"express-typescript/image"}`. In a production API, store public IDs in a database and authorize deletion before destroying the image.

## 8. Connect the Router

Update `src/server.ts`:

```ts
import "dotenv/config";
import express from "express";
import cors from "cors";
import "./config/cloudinary.js";
import { imageRouter } from "./routes/image.routes.js";

const app = express();
const PORT = Number(process.env.PORT || 5000);

app.use(cors());
app.use(express.json());

app.get("/", (_req, res) => {
  res.json({ message: "Server is running" });
});

app.use("/images", imageRouter);

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```

The final folder structure will include:

```text
express-typescript/
├── src/
│   ├── config/
│   │   ├── cloudinary.ts
│   │   └── multer.ts
│   ├── routes/
│   │   └── image.routes.ts
│   └── server.ts
├── .env
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── tsconfig.json
```

## 9. Run and Test

Start the development server:

```bash
npm run dev
```

Upload an image with curl:

```bash
curl -X POST http://localhost:5000/images/upload \
  -F "image=@/absolute/path/to/image.jpg"
```

On success, Cloudinary returns a JSON response containing the hosted `url` and `publicId`:

```json
{
  "message": "Image uploaded",
  "url": "https://res.cloudinary.com/.../image/upload/.../image.jpg",
  "publicId": "express-typescript/image"
}
```

Delete the image with curl:

```bash
curl -X DELETE http://localhost:5000/images \
  -H "Content-Type: application/json" \
  -d '{"publicId":"express-typescript/image"}'
```

Test the production build:

```bash
npm run build
npm start
```

## 10. Common Issues

| Error | What to check |
| --- | --- |
| Cloudinary environment variables are missing | `.env` exists in the project root and variable names match |
| Upload fails with authentication error | Cloud name, API key and API secret |
| Unexpected field or file | Form field name must be `image` |
| File too large | File must be smaller than 5 MB, or update `limits.fileSize` |
| Unsupported file type | Use JPEG, PNG or WebP |

For production, add authentication, authorization, rate limiting, stricter file validation, database tracking for public IDs and centralized error handling.
