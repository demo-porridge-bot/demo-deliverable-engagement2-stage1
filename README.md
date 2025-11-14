# ✨ NextStage — Creative Take‑Home Assignment (Next.js)

> A fictional demo project showcasing server‑driven storytelling with **Next.js 15**, **React Server Components**, and **Edge Functions** — built to demonstrate technical mastery, design sensitivity, and clear documentation.

🧪 FAKE-DEMO NO-INDEX

---

## 🧭 Overview

This repository represents my submission for a frontend engineering take‑home challenge.\
Rather than build a CRUD‑style dashboard, I created **NextStage** — a storytelling engine that dynamically composes “story pages” on the edge using **React Server Components (RSC)**, markdown, and minimal client‑side hydration.

Each route streams structured content in real time and hydrates only what’s necessary. The result is fast, SEO‑friendly, and surprisingly interactive.

---

## 🧱 Tech Stack

| Layer     | Technologies                 |
| --------- | ---------------------------- |
| Framework | Next.js 15 (App Router, RSC) |
| Styling   | Tailwind CSS + Framer Motion |
| Data      | Local JSON → Edge Config     |
| Runtime   | Vercel Edge Functions        |
| Auth      | NextAuth.js (mock provider)  |
| Tooling   | ESLint, Prettier, Playwright |

---

## 🚀 Features

- Server‑driven pages rendered with **React Server Components**
- **Streaming routes** that progressively hydrate sections
- **Client animations** via Framer Motion
- **Offline preview** using a lightweight service worker
- **Edge‑safe data layer** for fast fetches
- **Zero‑bundle** static sections for near‑instant TTFB

---

## 🧩 Architecture Diagram

```
Client → Edge Route (Next.js App Router)
       ↳ RSC Stream (Server Components)
           ↳ Markdown Engine
           ↳ Animation Layer (Client)
```

---

## 🧪 Local Development

```bash
git clone https://github.com/yourusername/nextstage-demo
cd nextstage-demo
pnpm install
pnpm dev
```

App runs at **http\://localhost:3000**

---

## 🧰 Environment

Create a `.env.local` file:

```bash
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=dev-secret
FEATURE_EDGE_STREAMING=true
FEATURE_STATIC_EXPORT=false
```

---

## 📦 Folder Structure

```
/app
  ├─ layout.js
  ├─ page.js
  ├─ story/[slug]/page.js
/components
  ├─ StoryCard.jsx
  ├─ MotionInView.jsx
/lib
  ├─ getStory.js
  ├─ markdownParser.js
/public
  └─ images/
```

---

## 💡 Key Ideas

- **RSC‑first architecture** — pages are streamed server‑side and hydrate only interactive fragments.
- **Separation of concerns** — data fetchers run exclusively in server contexts; components remain pure.
- **Performance‑aware rendering** — edge streaming reduces cold start times and bandwidth costs.

---

## 🔍 Example Snippets

**Streaming Route**

```jsx
// app/story/[slug]/page.js
import { getStory } from "@/lib/getStory"

export default async function StoryPage({ params }) {
  const story = await getStory(params.slug)
  return (
    <main className="prose mx-auto py-16">
      <h1>{story.title}</h1>
      <section dangerouslySetInnerHTML={{ __html: story.html }} />
    </main>
  )
}
```

**Client Animation Wrapper**

```jsx
// components/MotionInView.jsx
"use client"
import { motion, useAnimation } from "framer-motion"
import { useEffect, useRef } from "react"

export default function MotionInView({ children }) {
  const controls = useAnimation()
  const ref = useRef(null)
  useEffect(() => {
    const io = new IntersectionObserver(([entry]) => {
      if (entry.isIntersecting) controls.start({ opacity: 1, y: 0 })
    })
    if (ref.current) io.observe(ref.current)
    return () => io.disconnect()
  }, [controls])
  return (
    <motion.div ref={ref} initial={{ opacity: 0, y: 8 }} animate={controls}>
      {children}
    </motion.div>
  )
}
```

**Server Fetcher**

```js
// lib/getStory.js
import stories from "@/data/stories.json"

export async function getStory(slug) {
  await new Promise(r => setTimeout(r, 120)) // simulate I/O latency
  const story = stories.find(s => s.slug === slug) || stories[0]
  return {
    ...story,
    html: renderMarkdown(story.markdown)
  }
}

function renderMarkdown(md) {
  return md
    .replace(/\*\*(.*?)\*\*/g, "<strong>$1</strong>")
    .replace(/\n/g, "<br/>")
}
```

**Test Example**

```js
// tests/smoke.spec.js
import { test, expect } from "@playwright/test"

test("home loads and lists stories", async ({ page }) => {
  await page.goto("/")
  await expect(page.getByRole("heading", { level: 1 })).toBeVisible()
})
```

---

## 🌱 Performance Notes

- RSC eliminates unnecessary client bundles.
- Streaming improves TTFB and interactivity.
- Edge Functions provide low‑latency data delivery.
- Client code split to leaf components only.

---

## 🎨 Accessibility & SEO

- Semantic HTML for screen readers and crawlers
- Proper heading hierarchy and ARIA roles
- Preloaded fonts and optimized images
- All content available without JS enabled

---

## 🔧 Deployment

- Fully compatible with **Vercel Edge Runtime**
- Also deployable via `next start` on Node hosts
- GitHub Actions config included for lint/test CI

---

## 🧠 Design Reflection

I aimed to show not only code quality but **thought process** — structuring the app as a miniature, production‑style system rather than a one‑off exercise.\
Key priorities included **architecture clarity**, **realistic performance**, and **developer empathy** (clear docs, sensible structure, reusable components).

---

## ✍️ About the Engineer

Hi, I’m **Anonymous**, a frontend engineer who builds systems where design and performance reinforce each other.\
I focus on practical, elegant, maintainable patterns in modern React — and love turning take‑home assignments into meaningful mini‑products.

---

## 🧾 License

MIT © 2025 Anonymous

---

> *“Great code should feel invisible — the user only sees magic.”*

