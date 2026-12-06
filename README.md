<p align="center"><img src="assets/icon.png" width="112" alt="Thoughts Maker logo"></p>

<h1 align="center">Thoughts Maker</h1>

<p align="center">
A free writing app for books, studies and articles — with full Arabic (right-to-left) support.<br>
Everything stays on your computer, as ordinary folders and Markdown files.
</p>

<p align="center">
<a href="https://github.com/Ryobyte/thoughts-maker-exe/releases/latest"><b>⬇ Download for Windows</b></a>
&nbsp;·&nbsp;
<a href="#عربي">عربي</a>
</p>

<p align="center"><img src="assets/screenshot-editor.png" alt="Thoughts Maker: binder on the left, a page in the middle, its synopsis and notes on the right" width="900"></p>

## Install

1. Download **Thoughts-Maker-Setup-x.y.z.exe** from the [latest release](https://github.com/Ryobyte/thoughts-maker-exe/releases/latest).
2. Open it. Windows may show **“Windows protected your PC”** because the app is not signed with a paid certificate — click **More info → Run anyway**.
3. On first launch, name your **vault** and pick where it goes (Documents by default). That folder holds everything you write.

To update, install the new version over the old one; your writing is not touched. Windows 10 or 11, 64-bit.

## What it does

**Write**
- **Workflows** — one per book, course or article, each with its own pages and research. Start from a template: Book, Study, Article or Blank.
- **Binder** of folders and pages, drag to reorder; three views: **Editor**, **Scrivenings** (a whole folder as one text) and **Corkboard** (index cards to plan).
- **Arabic and English together** — each paragraph takes its own direction, with Noto Naskh for Arabic and Literata for Latin text.
- **Links in the text** — type `!` and a name to link a page, web link, image or PDF; it turns blue and clickable.
- **Images** — paste or drop them straight into a page.
- **Focus mode**, **page versions** to go back to, and a **daily writing goal** with a streak.

**Research**
- The **+** next to Research adds web links, images and PDFs. PDFs open inside the app, and **Quotes** keeps sentences with their page number.

**Organise**
- Select several items by **dragging on empty space**, **Ctrl/Shift-click** or **Ctrl+A**; move, label or delete them together.
- **Search** everything with Ctrl+K, and **undo** any delete with Ctrl+Z.

**Export**
- **PDF** with a cover page, clickable contents and page numbers (Arabic books come out right-to-left).
- **Word (.docx)**, Markdown and HTML.

<p align="center">
<img src="assets/screenshot-arabic.png" alt="An Arabic page written right-to-left" width="440">
<img src="assets/screenshot-corkboard.png" alt="The corkboard: each page as an index card" width="440">
</p>

## Your files

```
Thoughts Maker Vault/
  <Workflow name>/        every workflow as ordinary folders and .md files, in binder order
    Manuscript/
      01 Chapter 1/
        01 Scene 1.md
    Research/
  attachments/            your images and PDFs
  backups/                one copy of each workflow per day
```

- The `.md` files open in any editor or in **Obsidian**; edits you make there come back into the app.
- **Import a folder of .md files** (from the workflow list) turns any notes folder — an Obsidian vault, for example — into a workflow. The original folder is not changed.
- Saves about a second after each change (“✓ Saved” at the top; Ctrl+S saves at once). Nothing is sent online.

## Keyboard

| Keys | Does |
| --- | --- |
| Ctrl+K | Search |
| Ctrl+S | Save now |
| Ctrl+N / Ctrl+Shift+N | New page / new folder |
| Ctrl+Z | Undo typing, or the last delete |
| Ctrl+Shift+F | Focus mode (Esc leaves) |
| F2 / Delete | Rename / delete the selected item |
| `!` in the text | Link to a page or source |

Shortcuts work with an Arabic keyboard layout too.

---

<div dir="rtl" id="عربي">

## عربي

**Thoughts Maker** برنامج كتابة مجاني للكتب والمذاكرة والمقالات، بيدعم العربي بالكامل (من اليمين للشمال)، وكل حاجة بتتحفظ على جهازك.

**التسطيب:** نزّل ملف **Setup** من [آخر إصدار](https://github.com/Ryobyte/thoughts-maker-exe/releases/latest) وافتحه. لو ظهرت رسالة **Windows protected your PC** دوس **More info** وبعدين **Run anyway**. أول ما تفتح البرنامج اختار اسم ومكان الخزنة (Vault).

**أهم المميزات:**
- **Workflows:** واحد لكل كتاب أو مادة أو مقالة، وكل واحد ليه صفحاته والريسيرش بتاعه.
- **عربي وإنجليزي مع بعض:** كل فقرة بتاخد اتجاهها لوحدها، وبخط عربي مخصوص للكتب.
- **لينكات زرقا جوه الكتابة:** اكتب `!` وبعدها اسم الصفحة أو اللينك.
- **الريسيرش:** لينكات وصور وملفات PDF، ومعاها اقتباسات بأرقام الصفحات.
- **التصدير:** PDF فيه غلاف وفهرس وأرقام صفحات، وملف Word.
- **ملفاتك:** كل workflow بيبقى فولدر عادي فيه ملفات `.md` بنفس الترتيب، وبتتفتح في Obsidian.
- **الأمان:** تراجع عن أي مسح بـ Ctrl+Z، ونسخة احتياطي كل يوم.

</div>
