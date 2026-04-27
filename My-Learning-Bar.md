# My Learning Bar
<img width="1271" height="679" alt="image" src="https://github.com/user-attachments/assets/0c945726-2c46-42ec-9a07-129b6b119172" />

My Learning Bar shows your learning progress against the full textbook outline. Use it to track which chapters and sections you've mastered.

## How to Use

1. Click **My Learning Bar** in the navigation bar
2. You'll see the complete textbook tree (all chapters and sections)
3. Click any topic with a section number to jump directly to the corresponding textbook section
4. Click the topic bubble to mark it as Learned.(output will not include formular not learned)

## Interface Elements

### Color Legend
- **Green** = Learned
- **Red/Default** = Not yet learned

### Tree Navigation
- Click the **arrow (▶/▼)** next to a chapter to expand or collapse its subsections
- Use **Expand All** / **Collapse All** buttons at the top to control all sections at once

### Batch Toggle
When you click a **chapter heading** (a node that has subsections), it toggles the entire chapter and all its subsections at once:
- If some subsections are not learned → marks them ALL as learned
- If all subsections are already learned → marks them ALL as not learned

This is useful for quickly marking an entire chapter after finishing it.

## How Progress is Saved

| Scenario | Where it's saved |
|----------|-----------------|
| Not signed in | Saved in your browser's local storage (this device only) |
| Signed in | Saved locally AND synced to the server |

- If you sign in on a new device with no local progress, your server-saved progress will be downloaded automatically
- A sync status message appears after each change ("Synced to server" or "Saved on this device")

## Tips

- Update your Learning Bar **before** starting a Learning Mode session — the AI uses this data to tailor its teaching
- Use batch toggle to quickly mark entire chapters you've already covered in class
- If you see "could not reach the server", your progress is still saved locally and will sync next time
