# Getting Started

> **For maintainers:** GitHub Wiki pages live in the wiki repo, not in `main`. Copy this file into your wiki **Getting Started** page when you publish updates. In-repo copy: `docs/wiki/Getting-Started.md`.

---

## What is AI Tutor?

**AI Tutor** is a web app for college-level **math** study. It matches questions to your **textbook outline** (built-in **FOCS / FCOS** or an uploaded book when signed in), shows **relevant book pages** next to the chat, and can **grade** typed or image answers.

---

## Open the app

- **Public demo (if deployed):** use the URL your team publishes (for example a Vercel frontend + API on Render).  
- **Local development:** see the root [`README.md`](../../README.md) — backend on `http://localhost:8000`, frontend Vite on `http://localhost:5173` (or the next free port).

Use a current browser (Chrome, Firefox, Safari, Edge).

---

## Top navigation

| Item | What it does |
|------|----------------|
| **Home** | Landing page and entry to Learning Mode |
| **Auto Grader** | Upload question + answer files (PDF or images) and get scores |
| **Learning Mode** | Interactive tutor: outline + textbook preview + chat |
| **My profile** | Account, textbook uploads, settings (sign-in required) |

> **Note:** There is also a **Learning progress** page at route `/learning-bar` in the app for a full-page outline view; in **Learning Mode**, the same outline appears as the **left sidebar**.

---

## Do I need to sign in?

**No** — you can open **Learning Mode** and **Auto Grader** without an account.

**Signing in** (e.g. Google via Firebase) adds:

- Saved **chat history** (when the backend and DB are configured)
- **Learning progress** synced with your account
- **Uploaded textbooks** under **My profile**

Details: [`docs/firebase.md`](../firebase.md).

---

## Learning Mode in 30 seconds

Three columns:

1. **Left — Learning progress** — Chapter/section tree with **printed book page numbers** in parentheses. Dots mark learned / not learned. Click a **section title** (with pages) to open that range in the center.
2. **Center — Textbook panel** — Page images for the matched section. **Pages** in the header are **book pages** (same as the tree). **Prev / Next** “Page x of y” is the **image index** in the current batch, not the book page number.
3. **Right — Chat** — Ask questions; attach images or PDFs; use **Start a new question** to reset the session.

**Longer user guide (English):** [`docs/learning-mode-user-en.md`](../learning-mode-user-en.md)  
**中文用户指南:** [`docs/learning-mode-user.md`](../learning-mode-user.md)  
**Developers / ops:** [`docs/learning-mode-dev-en.md`](../learning-mode-dev-en.md) · [`docs/learning-mode-dev.md`](../learning-mode-dev.md)

---

## Recommended workflow

### 1) (Optional) Sign in

If you want history and cloud sync, sign in from the banner or **My profile**.

### 2) Set learning progress

In **Learning Mode**, use the **left tree**: mark sections you already know. That helps the tutor stay at the right level.

### 3) Study in Learning Mode

- Click a section to read pages in the center, then ask in the chat.  
- Or ask directly in chat; the app may match a section and load pages.

### 4) Check work with Auto Grader

Upload your question file and answer file; review per-question scores.

### 5) Update progress again

Mark newly mastered sections in the left tree so the next session stays accurate.

---

## Troubleshooting (users)

| Problem | What to try |
|---------|-------------|
| “Failed to fetch” on HTTPS site | The site may be calling an `http://` API; an admin must serve the API over HTTPS and set `VITE_API_URL` correctly. |
| Book pages never load | Backend or textbook PDF may be unavailable; try again later or ask the maintainer. |
| **My profile** does nothing | You need to sign in first. |

---

## For developers

Clone the repo, configure `backend/.env`, run FastAPI and Vite as in [`README.md`](../../README.md). API and deploy notes: [`docs/learning-mode-dev-en.md`](../learning-mode-dev-en.md).

---

*Last aligned with the `main` branch app structure (nav: Home · Auto Grader · Learning Mode · My profile).*
