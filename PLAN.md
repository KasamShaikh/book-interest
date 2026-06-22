# Plan: Book Interest Form on GitHub Pages

## Goal
Host a free single-page **Interest Form** for KasamShaikh's upcoming book on **GitHub Pages**.
Collect details of people interested in buying the book via an embedded **Microsoft Form**, so they
can be notified later — once the Amazon India listing is working.

> Key fact: GitHub Pages hosts **static** pages only. It cannot process or store form submissions
> by itself. The embedded Microsoft Form is what collects and stores responses (into Excel) and lets
> you email people later. GitHub Pages + Microsoft Forms are both **free**.

---

## Decisions (confirmed)
- **Repo type:** Project page → repo name `book-interest`
  - Live URL: `https://kasamshaikh.github.io/book-interest`
  - (Not the main `kasamshaikh.github.io` user site.)
- **Form backend:** Microsoft Forms, embedded via `<iframe>`. Responses land in MS Forms / Excel.
- **Fields to collect (built inside MS Forms):**
  1. Name *(required)*
  2. Email *(required)*
  3. Country / Region
  4. Phone (WhatsApp)
  5. Quantity of books interested in
  6. LinkedIn URL
  7. Optional message / comments
- **Book content:** placeholders for now (title, cover image, short description).

---

## Steps

### Phase 1 — Build the Microsoft Form (the data collector)
1. In Microsoft Forms, create a new form titled e.g. "Book Interest — Notify Me".
2. Add the 7 fields above. Mark **Name** and **Email** as required.
3. Open **Collect responses → Embed → copy the `<iframe>` code** (used in Phase 2).

### Phase 2 — Create the repo & page (depends on Phase 1, step 3)
4. Create a **public** GitHub repo named `book-interest` under the KasamShaikh account.
5. Add the static page files (see File Structure). Paste the MS Form `<iframe>` into `index.html`.

### Phase 3 — Publish & verify (depends on Phase 2)
6. Enable Pages: repo **Settings → Pages → Source: Deploy from branch → `main` / root → Save**.
7. Wait ~1 minute, then open the live URL and submit a test entry.

---

## File Structure
```
book-interest/
├── index.html        # hero with book title/cover/description placeholders
│                     # + "Amazon India listing coming soon" note
│                     # + embedded Microsoft Form <iframe>
├── styles.css        # simple, mobile-responsive styling
├── assets/
│   └── cover.png     # placeholder book cover (swap later)
└── README.md         # short repo description
```

---

## Verification Checklist
- [ ] `https://kasamshaikh.github.io/book-interest` loads and renders the form.
- [ ] Submitting a test entry appears in the Microsoft Forms **Responses** tab / linked Excel.
- [ ] Page looks correct on mobile (responsive).

---

## Notify-them-later Flow
When the Amazon India listing is working:
1. Open the form's Excel responses.
2. Use the collected emails to send your announcement — manually, via Outlook mail-merge,
   or a free newsletter tool.

---

## Open Questions (to confirm before building)
1. **Form embed style:** Embed the MS Form directly inside the page (seamless, recommended)
   **or** a big "Sign Up" button linking out to the MS Form?
2. **Repo name:** Keep `book-interest`, or prefer something more branded
   (e.g., `book-notify` or the book's name)? Recommended: `book-interest`.
