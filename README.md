<p align="center"><img src="desktop/icon.png" width="96" alt="Thoughts Maker logo"></p>

# Thoughts Maker

A free, local-first writing app for books, studies and articles — with full Arabic (right-to-left) support.
Everything is saved as plain files in a folder on your own computer (the **vault**); nothing goes online.

## Features

**Writing**
- **Workflows** — one per book, course or article, each with its own pages and research. Start from a template (Book, Study, Article, Blank); rename, copy, delete (with undo).
- **Binder** with folders and pages; drag to reorder. New items are numbered automatically (Scene 2, Chapter 2…).
- Three views: **Editor** (one page), **Scrivenings** (a whole folder as one text), **Corkboard** (index cards to plan and reorder).
- **Arabic and English** in the same text: each paragraph picks its own direction; Arabic uses Noto Naskh, Latin uses Literata.
- **Links in the text**: type `!` and a name to link a saved link, page, image or PDF (blue and clickable). Select text and use the link button for a web address. Renaming the item updates the link text.
- **Images**: paste (Ctrl+V) or drop them into a page.
- **Focus mode** (Ctrl+Shift+F): only the page, other paragraphs faded, the line you are writing kept in the middle.
- **Page versions**: save a version before a rewrite; look at it or bring it back later.
- **Daily writing goal** with a streak and the last 14 days.

**Research**
- The **+** next to Research adds a **link**, **image** or **PDF** (or drop files from Explorer).
- PDFs open inside the app; **Quotes** keeps sentences from a PDF with their page number.

**Organising**
- Select several items: **drag on empty space**, **hold** a row, **Ctrl/Shift+click**, or **Ctrl+A**. Then move, set status or delete them together.
- Right-click anywhere in the binder for new items, rename, export, delete.
- **Search** everything in a workflow (Ctrl+K), Arabic included.
- **Undo** any delete (Ctrl+Z or the Undo bar) — pages, folders, whole workflows.

**Exporting**
- **PDF** with cover page, clickable table of contents and page numbers (Arabic books come out right-to-left).
- **Word (.docx)** with chapters as headings, page numbers and right-to-left Arabic.
- Markdown and HTML.

**Safety**
- Saves about a second after every change ("✓ Saved" in the toolbar; Ctrl+S saves at once).
- One backup of each workflow per day (last 30 kept); bring any of them back as a copy from the vault window.
- Unused images and PDFs can be moved out of the vault (never deleted).

## Keyboard shortcuts

| Keys | Does |
| --- | --- |
| Ctrl+K | Search |
| Ctrl+S | Save now |
| Ctrl+N / Ctrl+Shift+N | New page / new folder |
| Ctrl+Z | Undo (typing, or the last delete) |
| Ctrl+Shift+F | Focus mode (Esc leaves) |
| Delete | Delete the selected binder item |
| F2 | Rename |
| Ctrl+A (in the binder) | Select everything |
| `!` in the text | Link to a page or source |

Shortcuts work with any keyboard layout, Arabic included.

## Run it

You need [Node.js](https://nodejs.org) (version 18 or newer) and an internet connection the first time.

**Windows**
- `run-desktop.bat` — builds the app and opens it.
- `build-windows.bat` — builds the app and makes an installer in `desktop\release`.

**Any system (browser version, no vault)**

```bash
npm install
npm run dev        # http://localhost:5173
```

**Desktop app by hand**

```bash
npm install
npx vite build --mode single --outDir dist-single
cp dist-single/index.html desktop/index.html
cd desktop
npm install
npm start          # run it
npm run dist       # make a Windows installer in desktop/release
```

## The vault

On first launch the app asks for a vault name and location (default: Documents) and creates:

```
<Vault name>/
  workflows/<id>.json   one file per workflow
  workflows.json        which workflow is open, and their order
  attachments/          imported images and PDFs
  backups/              daily copies, deleted workflows, unused attachments
```

The vault can sit in OneDrive / Google Drive to reach it from another computer — just don't have the app open on two computers at once.

## Code map

| Path | What it does |
| --- | --- |
| `src/types.ts` | Data model: workflows (`Project`), binder items (`BinderNode`) |
| `src/store.ts` | App state (Zustand): workflows, binder actions, multi-select, undo, versions, daily goal, vault saving |
| `src/seed.ts` | Sample project and workflow templates |
| `src/components/Binder.tsx` | Binder tree, drag-to-select, right-click menu, research + menu |
| `src/components/RichEditor.tsx` | Text editor (Tiptap): images, links, focus mode |
| `src/components/Views.tsx` | Editor, Scrivenings and Corkboard views |
| `src/components/SourceViews.tsx` | Link, image and PDF screens, PDF quotes |
| `src/components/WorkflowSwitcher.tsx` | Workflow list and new-workflow dialog |
| `src/components/CompileModal.tsx` | Export window |
| `src/lib/compile.ts` | Builds the HTML/Markdown export |
| `src/lib/exportPdf.ts`, `exportDocx.ts` | PDF and Word export |
| `src/lib/slashLinks.tsx` | The `!` link menu |
| `src/lib/vault.ts`, `vaultSession.ts` | Talking to the desktop app, opening vaults |
| `desktop/main.js` | Electron: window, vault files, backups, PDF printing |
| `desktop/preload.js` | Safe bridge between the window and `main.js` |

Built with React, TypeScript, Vite, Tailwind CSS, Tiptap, Zustand, Electron and docx.
