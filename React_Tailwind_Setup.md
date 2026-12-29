# React with Tailwind CSS

A beginner-friendly guide to creating a React project with Tailwind CSS using Vite.

This guide follows Tailwind CSS v4's Vite integration. It assumes Node.js and npm are installed.

## 1. Create a React project

Create a Vite-powered React project:

```bash
npm create vite@latest my-react-app
```

Select **React** as the framework and choose the JavaScript or TypeScript variant you prefer.

Enter the project directory:

```bash
cd my-react-app
npm install
```

## 2. Install Tailwind CSS

Install Tailwind CSS and the official Vite plugin:

```bash
npm install tailwindcss @tailwindcss/vite
```

Keep both packages on compatible versions. The `@tailwindcss/vite` package integrates Tailwind with Vite.

## 3. Configure the Vite plugin

Open `vite.config.js` or `vite.config.ts` and add `tailwindcss()` to the plugins array.

```ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

If you are using JavaScript, the import and export syntax remains the same; use `vite.config.js` instead.

## 4. Import Tailwind CSS

Open `src/index.css` (or the main CSS file imported by `src/main.jsx` or `src/main.tsx`) and replace its contents with:

```css
@import "tailwindcss";
```

Vite processes this import through the Tailwind plugin, making Tailwind's utility classes available throughout the app.

If the project already has global styles, keep them in this file after the Tailwind import:

```css
@import "tailwindcss";

:root {
  font-family: system-ui, sans-serif;
}
```

## 5. Use Tailwind classes

Update `src/App.jsx` or `src/App.tsx` to use Tailwind utility classes:

```tsx
export default function App() {
  return (
    <main className="min-h-screen bg-slate-950 text-white flex items-center justify-center">
      <h1 className="text-4xl font-bold text-sky-400">
        React + Tailwind CSS
      </h1>
    </main>
  );
}
```

The exact file extension depends on the React variant selected when creating the project.

## 6. Start the development server

```bash
npm run dev
```

Open the local URL printed by Vite. The React page should display the Tailwind-styled heading.

## 7. Build for production

Stop the development server with `Ctrl+C`, then run:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

## Final project structure

The relevant files in a typical setup are:

```text
my-react-app/
├── src/
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
├── vite.config.js
└── node_modules/
```

For a TypeScript project, the React source files and Vite configuration use `.tsx` and `.ts` extensions respectively.

## Optional: Add custom styles

Tailwind utilities should cover most styling needs. For reusable custom styles, add CSS in `src/index.css` after the Tailwind import:

```css
@import "tailwindcss";

.page-title {
  @apply text-4xl font-bold text-sky-400;
}
```

Use the custom class in JSX:

```tsx
<h1 className="page-title">React + Tailwind CSS</h1>
```

The `@apply` directive is useful for composing Tailwind utilities into reusable CSS classes.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Styles are not applied | Confirm `@import "tailwindcss";` exists in the CSS file imported by `main.jsx` or `main.tsx` |
| Vite plugin is not loading | Confirm `tailwindcss()` is in `vite.config.js` or `vite.config.ts` |
| Class changes are not reflected | Restart `npm run dev` after configuration changes |
| Package import errors | Run `npm install` and verify `tailwindcss` and `@tailwindcss/vite` are in `package.json` |

## Reference

- [Tailwind CSS: Installation with Vite](https://tailwindcss.com/docs/installation/using-vite)
- [Vite: Getting Started](https://vite.dev/guide/)
- [React: Getting Started](https://react.dev/learn)
