
# Legalze India

A modern legal assistant frontend built with **Next.js**, **Tailwind CSS**, and **TypeScript**, designed to provide a clean and responsive user interface.

---

## 🚀 Features

- ⚡ Fast and responsive UI
- 🎨 Styled using Tailwind CSS
- 🧩 Modular component architecture (UI folder)
- 🌓 Theme switching (dark/light)
- 🔁 App Router layout (`/app`)

---

## 📦 Tech Stack

- **Next.js (App Router)**
- **Tailwind CSS**
- **TypeScript**
- **pnpm** (package manager)

---

## 🛠 Installation

> Ensure `node.js` and `pnpm` are installed.

```bash
npm install -g pnpm       # Install pnpm globally
pnpm install              # Install dependencies
```

---

## 🚴‍♂️ Run Locally

```bash
pnpm dev
```

Visit [http://localhost:3000](http://localhost:3000) to view the app.

---

## 📁 Project Structure

```
├── app/                # Next.js routing (layout, pages)
├── components/         # Reusable components
├── public/             # Static assets (if any)
├── styles/             # Global styles (globals.css)
├── tailwind.config.ts  # Tailwind configuration
└── tsconfig.json       # TypeScript configuration
```

---

## 🌐 Deploying to Netlify

This project supports deployment to Netlify using the official adapter.

### 🧩 Required Dependency

```bash
pnpm add @netlify/next
```

### 🔧 Update Next.js Config

In your `next.config.mjs`:

```ts
import { withNetlify } from '@netlify/next'

export default withNetlify({
  // your existing Next.js config here
})
```

### 📄 Optional: Add `netlify.toml`

```toml
[build]
  command = "pnpm build"
  publish = ".next"

[dev]
  command = "pnpm dev"
  port = 3000
```

### 🚀 Deploy

You can deploy via:
- Netlify CLI:
  ```bash
  netlify deploy --build
  ```
- Netlify Web Dashboard (GitHub/GitLab connected)

Be sure to set:
- **Build command:** `pnpm build`
- **Publish directory:** `.next`

---

## 🤝 Contributing

Feel free to fork and enhance the UI or integrate backend APIs.

---

## 📜 License

MIT License – © 2025
