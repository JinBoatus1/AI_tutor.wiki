# My Learning Bar
<img width="1271" height="679" alt="image" src="https://github.com/user-attachments/assets/0c945726-2c46-42ec-9a07-129b6b119172" />
# Learning Mode — User Guide (Wiki)

This guide describes the **Learning Mode** layout, what each area does, and how to use the outline tree, textbook preview, and chat together.

**中文版：** [learning-mode-wiki.md](./learning-mode-wiki.md)

---

## 1. Layout overview

Learning Mode is usually split into three columns:

| Area | Purpose |
|------|---------|
| **Left** | **Learning progress**: textbook outline (chapters / sections) + learned / not learned markers |
| **Center** | **Textbook panel**: page preview for the matched section, paging, hide |
| **Right** | **Chat**: ask questions, read replies, attach images or PDFs, screenshot capture (when the browser allows) |

Use the top nav to switch to Home, Auto Grader, My profile, etc. Learning Mode is the main study session view.

---

## 2. Left: Learning progress

### 2.1 What it is

- A tree of **chapter → section** titles for the current book (e.g. FCOS).
- Numbers in parentheses are **printed book page numbers** (same as the textbook TOC), e.g. `(pp. 145–160)`, `(p. 7)`.

### 2.2 How to use it

1. **Green dot / hollow circle**  
   - **Solid green**: marked as learned.  
   - **Hollow**: not learned.  
   - Click the dot to toggle learned state (for a section, or batch for a chapter with subsections, depending on the row).  
   - Progress syncs to the server when signed in; without an account it is mainly stored on this device.

2. **Click a section title that shows page numbers**  
   - If the outline has a page range, clicking the title opens that range in the **center textbook panel** (multi-page: use Prev/Next).  
   - Lets you read the text without typing the section number in chat first.

3. **Expand all / Collapse all**  
   - One click to open or close the whole tree for long outlines.

4. **Collapse the sidebar**  
   - Use the collapse control to hide Learning progress and give more room to the center and right; expand again when needed.

---

## 3. Center: Textbook panel

### 3.1 Header

- **Textbook: …**  
  Name of the matched chapter or topic (aligned with the outline tree).

- **Pages …–…**  
  **Printed book page range** (same meaning as the numbers in parentheses on the left). This is **not** the raw PDF file page index.

### 3.2 Prev / Next strip

- **“Page x of y”** means: image **x** of **y** in the **current loaded preview batch** for this section.  
- It is **not** the same as the header’s book pages: the header is printed book pages; here it is “which image in this batch”.  
- If a section spans several pages, use Prev/Next to walk through all preview images.

### 3.3 Hide

- Hides the whole textbook panel; chat on the right still works.  
- When you need the text again, use **Show textbook sidebar** in the chat area (when page content is available).

### 3.4 Click the image

- Some previews open a lightbox on click for easier reading of formulas and figures.

---

## 4. Right: Chat

### 4.1 What you can do

- Ask math questions in plain language, ask for explanations or steps.  
- The tutor tries to use the outline and matched book pages as context.  
- Supports **images**, **PDF attachments** (size limits apply), and **screenshots** (when supported).

### 4.2 Working with the left panel

- Mentioning sections in chat (e.g. `5.1`, `Chapter 11`) helps align to the book.  
- Or open pages from the **left** first, then ask about what you see.

### 4.3 Reset

- **“I already fully understand — Start a new question”**  
  Clears the current session state to start fresh (exact behavior may depend on backend/frontend; e.g. session id). Use it when changing topic or problem.

### 4.4 Very short “definition” questions

- If the backend **simple-definition** path is enabled, questions like “what is induction” may get a **single-sentence** textbook-style answer instead of a long intake/plan.  
- If you still see long replies, confirm the browser hits the **updated API** (e.g. Render redeploy) and check the `/api/chat` request URL in DevTools → Network.

---

## 5. Example flows

### Flow A: Study one section from the tree

1. Find the section on the left (read the page range in parentheses).  
2. Click the section title → preview appears in the center.  
3. Type your question on the right (theorem, step, etc.).  
4. Toggle learned / not learned with the dots on the left as you go.

### Flow B: Ask first; let the system match the book

1. Describe the problem or paste an image on the right.  
2. If a section matches, the center header updates **Textbook** and **Pages (book)** and may load pages.  
3. Use Prev/Next to browse all images in that batch.

---

## 6. Sign-in and data

- **Not signed in:** Learning Mode usually still works; progress may stay local.  
- **Signed in:** Chat history and progress sync depend on backend and Firebase setup (see `docs/firebase.md` in this repo).

---

## 7. Troubleshooting (short)

| Symptom | What to check |
|---------|----------------|
| Pages never load | Backend up, PDF on server, `/api/textbook_pages` responses. |
| Header pages disagree with the tree | Frontend + backend on the version that exposes `start_book` / `end_book`; hard refresh cache. |
| Chat still long for “what is X” | Request goes to **deployed** backend with simple-definition early return; verify `/api/chat` URL. |

---

## 8. Code pointers (maintainers)

- Main UI: `frontend/src/LearningModel.tsx`  
- Left tree: `frontend/src/LearningBarPanel.tsx`  
- API base: `frontend/src/apiBase.ts` (`VITE_API_URL`); routes: `backend/api_routes.py` (`/api/chat`, `/api/textbook_pages`)

---

*This doc may lag behind production; trust the deployed UI if they differ.*
