# Getting Started

> **For GitHub Wiki:** copy from “## What is AI Tutor?” through the end into your wiki **Getting Started** page (or keep the note block if you like). Source in repo: `docs/wiki/Getting-Started.md`.

---

## What is AI Tutor?

AI Tutor is a web app for **college-level math** study. It connects a **chat tutor** to your **textbook outline** (built-in **FOCS / FCOS** or a PDF you upload after sign-in), can show **book pages** next to the chat, and includes an **Auto Grader** that scores **question + answer** files (PDF or images).

You do **not** need an account to use **Learning Mode** or **Auto Grader**. Signing in unlocks **saved chat**, **synced progress**, and **custom textbooks** on **My profile**.

---

## How to open the app

1. Open the URL your team publishes (for example a static frontend + API on another host), **or**
2. Run locally: clone the repository, then start the backend (`uvicorn`) and frontend (`npm run dev`) as described in the root **README**.

Use a **modern browser** (Chrome, Firefox, Safari, Edge). If you see a **mixed content** or API warning, the site may be misconfigured—ask your administrator (HTTPS API + correct `VITE_API_URL`).

---

## Top navigation — what each link does

| Link | Who can use it | What happens |
|------|----------------|--------------|
| **Home** | Everyone | Landing page; buttons to start **Learning Mode** or **Sign in**. |
| **Learning Mode** | Everyone | Opens the tree-column tutor (outline + book + chat). |
| **Auto Grader** | Everyone | Opens the grader: upload **question** + **answer** files. |
| **My profile** | Signed-in users | Opens profile. If you are **not** signed in, the app opens the **Sign in** modal instead of the page. |

While signed in, the top bar also shows your **avatar / name** and **Sign out**.

---

## Sign in (optional) — why and how

**Why sign in**

- **Chat history** can be saved between visits (requires backend + database as deployed).
- **Learning progress** (dots in the outline) can sync to your account.
- **My profile** features: upload a **PDF textbook**, pick **appearance** (page + chat colors), manage books.

**How**

- Use the **Sign in** button (banner, **Home**, or **My profile**), usually with **Google** (Firebase).  
- Details for developers: see `docs/firebase.md` in the repository.

---

# Learning Mode — detailed use
<img width="1280" height="674" alt="image" src="https://github.com/user-attachments/assets/15242a43-174b-4211-9c61-12a447d6555a" />

Learning Mode is the main study screen. Layout: **left** outline, **center** book pages, **right** chat.

## First time you land here

1. Read the short **welcome** text in the chat (how to use the outline and ask questions).
2. If you are **signed in**, you may see **past chat sessions** in a side panel (depending on deployment)—you can open an old session or start fresh.

## Left: Learning progress (outline)

**What you see**

- A **tree** of chapter and section titles.  
- **Parentheses** show **printed book page numbers** (same as the physical textbook), e.g. `(pp. 7–14)`, `(p. 7)`.  
- A **teal dot** = you marked this as **learned**; a **hollow** circle = **not learned** yet.

**What to do**

1. **Toggle learned / not learned**  
   - Click the **dot** next to a row. For some chapters, toggling a parent can affect subsections (implementation follows the app logic).

2. **Open book pages for a section**  
   - Click the **text** of a row that has **page numbers** in parentheses.  
   - The **center** column loads **images** of those pages. You can read along while chatting on the right.

3. **Expand or collapse the tree**  
   - **Expand all** / **Collapse all** help on long books.

4. **Resize or hide the sidebar**  
   - Drag the **vertical bar** at the right edge of the left column to change width.  
   - Use the **collapse** control to hide the whole “Learning progress” strip and give more room to the center and chat; use the **reveal** control to show it again.

5. **Which book?**  
   - The title shows which textbook (e.g. **FCOS**). The active book is chosen in **My profile** when you use uploaded PDFs; built-in **FCOS** is the default for guests.

## Center: Textbook (page preview)

**What you see**

- A header line: **Textbook: …** and **Pages A–B**. Those **A–B** are **book (printed) page numbers**, aligned with the **left** tree.  
- **Prev** / **Next** and a line like **“Page 1 of N”** — here **1 of N** means the **1st image of N images** in the **current load**, *not* “printed page 1”.

**What to do**

1. Wait for images to load after you click a section in the tree or after the tutor matches a topic.  
2. Use **Prev** / **Next** to step through all images in that batch.  
3. Click an image to **enlarge** it in a lightbox (when supported).  
4. **Hide** closes the center column; the chat still works. Use **Show textbook sidebar** (in the chat area) when the panel is hidden but page data exists.

**Important:** Do not confuse **header “Pages 145–160”** (book) with **“Page 3 of 12”** under the buttons (image index in this batch).

## Right: Chat

**What to do**

1. Type your question in the box and press **Enter** or the **send** button.  
2. **Attach**  
   - **Image / PDF** — use the file button; PDFs are subject to size limits.  
   - **Screen capture** — use the monitor icon (browser will ask which window/screen to share) to attach a screenshot.  
3. You can also **paste** an image from the clipboard into the input area (Ctrl+V / Cmd+V) when the page supports it.

**Useful lines in the chat**

- **“I already fully understand — Start a new question”**  
  Stops the current “thread” and resets the in-page session so you can start a new topic. Use when switching units or problem sets.

**Tips**

- Say **section numbers** clearly (e.g. `3.2`, `Chapter 11`) so the backend can match the outline.  
- You can also **not** type a section: click the section in the **left** tree first, then ask about what you see in the **center**.

## Full-page “Learning progress” (optional)

The app also exposes a **full page** just for the outline: open path **`/learning-bar`** in the app URL. Use it if you prefer a **large** progress view without the chat. **Learning Mode** is still the main place for chat + book together.

---

# Auto Grader — detailed use
<img width="410" height="328" alt="image" src="https://github.com/user-attachments/assets/a031869b-f560-4ae6-9d40-8d335af6343a" />

Auto Grader scores your **submitted work** against a **question file** (homework or exam image/PDF) and a separate **answer file** (your work).

## Step by step

1. Click **Auto Grader** in the top nav.  
2. Under **Question file**, click **Choose question** and select a **PDF** or **image** that contains the questions.  
3. Under **Answer file**, click **Choose answer** and select **your** PDF or image with your answers.  
4. Click **Start grading** (or the app may show **“Grading…”** while it runs).  
5. When finished, the page shows **per–sub-question scores** (e.g. `Q1`, `Q2`, …) and, when applicable, a **total** out of a max.

**Rules**

- You must upload **both** files. If one is missing, the page shows an error.  
- Typical formats: **PDF** or **PNG/JPG** (see the file picker and backend limits).

**If something fails**

- Read the **red error** text: network, backend, or file issues are explained there.  
- Very large PDFs may be rejected—try a smaller export or images.

**When to use it**

- After you solve problems on paper or tablet, **scan or export** to PDF/image and run the grader for **quick feedback**, separate from a full **Learning Mode** lesson.

---

# My profile — detailed use
<img width="572" height="659" alt="image" src="https://github.com/user-attachments/assets/abda6457-cd83-43e1-bd47-3e2128379a00" />

**My profile** is only available after you **open it while signed in**. If you are logged out, clicking it opens the **Sign in** flow.

## Account

- Shows **avatar** (if any), **display name**, and **email**.  
- **Sign out** ends your session; you can sign in again anytime.

## Textbooks and outlines

**Purpose:** Choose which book drives **Learning progress** and **Learning Mode** (outline + PDF pages on the server).

**Current textbook (dropdown)**  
- Lists **FCOS (built-in)** and any **PDFs you uploaded**.  
- Changing the selection updates **which outline and PDF** Learning Mode uses.

**If an uploaded book is selected**

- **Delete this uploaded textbook** — **permanently** removes that PDF, outline, and **learning bar data** for that book on the server (after you confirm).  
- **Not available** for the built-in FCOS entry.

**Sync and local cache**

- **Sync textbook list with server** — Refreshes the list from the server (fixes stale or duplicate labels after network issues).  
- **Clear uploaded books from this browser only** — Clears **local** storage entries for user uploads; **FCOS** stays. Use if the list looks “stuck”; then **Sync** again to reload from the server.

**Upload new textbook (PDF)**

1. Click **Choose file** under “Upload new textbook (PDF)”.  
2. Pick a **.pdf** from your device.  
3. The server **checks** that the document looks like a real **textbook or course book**; if it rejects, read the error (other document types should use **Auto Grader** instead).  
4. If accepted, the server **builds an outline** in the same shape as FCOS and the new book appears in the dropdown.  
5. The app may show **“Building outline…”** while processing.

**Errors**

- **Sign in to upload** if you are logged out.  
- **File must be PDF** if you pick the wrong type.  
- Rejection messages explain “not a textbook” or network failures.

## Appearance

- You can pick a **color preset** that updates **the page background** and the **Learning Mode chat panel** together so text stays readable.  
- The choice is stored for your **browser profile** (implementation uses profile settings in the app).

## Relationship to other pages

- **Learning Mode** and **/learning-bar** both read the same **“current textbook”** selection.  
- After you upload or change books, open **Learning Mode** again to use the new outline.

---

