<p align="center">
  <img src="./StorScan-Banner.jpg" alt="StorScan" width="900">
</p>

# StorScan

**Audit, organize, repair, rename, and manage linked attachments in Zotero.**

StorScan puts your Zotero library's health in one window. It checks each item's metadata against Crossref, DataCite, library catalogs, and other sources. It finds missing, stored, and misplaced attachment files, removes true duplicates, renames files, puts titles into Title Case, and helps you find full text.

You see every change before it happens, and every change can be undone.

---

# ✨ What's New in 2.0

- **One window for everything.** Every tool is a page in the StorScan window, replacing the separate menu commands and report windows of 1.x.
- **A new metadata checker.** Items are compared with Crossref, DataCite, OpenAlex, Open Library, library catalogs, PubMed, and the publisher's own page. A change is selected for you only when two independent sources agree on it.
- **Book or review?** StorScan notices when a book's item carries the DOI of a book review, and asks which one the item is.
- **Which edition do you have?** For a book without an ISBN, StorScan lists the known editions so you can pick yours.
- **Recommendations from your own PDF.** When StorScan has to ask you to choose, it reads the first pages of the item's PDF on your computer and recommends the choice the file supports.
- **Title Case**, with Chicago and APA styles.
- **Attachment titles follow file names.** When StorScan renames a file, the attachment's title changes to match.
- **History & Undo** for every change StorScan makes.
- **Light and dark appearance.**

---

# 🛡️ Safe by Design

- **Nothing changes until you click Apply.** Every tool shows a list first, and you select what to change.
- **Two sources before a change is pre-selected.** A metadata change is ticked for you only when two independent sources agree on the new value. Changes backed by one source are shown, but left for you to check.
- **Files are verified.** A file is copied and checked byte for byte before the old copy or record is removed.
- **Nothing is deleted outright.** Removed attachment records go to Zotero's Trash. Removed files go to StorScan's holding folder until you empty it.
- **Everything can be undone.** History & Undo records every change. Undo puts things back wherever nothing has changed since.
- **Your files stay private.** Metadata lookups send only what a lookup needs (a DOI, an ISBN, or a title and author name). No account or key is needed. Attachment text is read on your computer and never uploaded.

---

# 🧭 Opening StorScan

- **Tools → StorScan** opens the StorScan window or goes straight to one of its pages.
- **Right-click items → StorScan** runs a tool on the selected items: Check Metadata, Check Attachments, Find Duplicate Attachments, Rename Files, Title Case, Find Full Text, or Attach a File from Disk…
- **Right-click a collection → StorScan** has Check This Collection and Check Metadata.
- **Zotero Settings → StorScan** opens StorScan and shows your linked attachment base directory.

At the top of each tool, choose what to check: **Selected items**, the current **Collection**, or all of **My Library**. Long checks show their progress and can be stopped at any time.

---

# 🩺 Library Health

**Run Health Check** looks at everything StorScan looks after at once and shows a count for each kind of problem:

- missing files
- stored files
- files to organize
- duplicates
- file names
- metadata problems found offline
- titles not in Title Case
- items without full text

Click **Review** on any card to open the tool that fixes it. The health check itself changes nothing.

<p align="center">
  <img src="docs/screenshots/library-health.png" alt="Library Health page with counts for missing files, stored files, files to organize, duplicates, file names, metadata, Title Case and full text" width="900">
</p>

---

# 🔎 Metadata

**Check Metadata** compares each item with Crossref, DataCite, library catalogs, and other sources. Results appear as each item is checked.

<p align="center">
  <img src="docs/screenshots/metadata.png" alt="Metadata page: a list of checked items on the left and the proposed changes for one item on the right" width="900">
</p>

**How it works**

- **Matching.** StorScan matches each item through its DOI, ISBN, or PubMed ID. Without one, it searches by title and author.
- **Proposed changes.** Each change shows the value now, the proposed value, and the sources behind it.
- **Pre-selected changes.** A change is ticked for you only when two independent sources agree on it, such as "Confirmed by Crossref and PubMed". A missing value from the DOI's registration agency or the publisher's page is also ticked.
- **Single-source changes.** A change that only one source gives is labeled "Only Crossref — check it" and left unticked.
- **Disagreements.** When sources disagree, nothing is selected and you see what each source says.
- **Editing.** You can edit any proposed value before you apply it. Title fields have a **Title Case** button.
- **Typing errors.** Catalog records are typed by people. A source value with a typing error, such as "asingle German town", is never offered as a correction.
- **Filters.** Show only the items that need review, are verified, are not verified, or are already saved or skipped.
- **Per-item tools.** For each item you can use **Show in Zotero**, **Check Again**, **Skip**, or **Copy Report**.

<p align="center">
  <img src="docs/screenshots/metadata-dark.png" alt="Metadata page in dark appearance: two catalogs disagree on a book's date, so neither value is selected" width="900">
</p>

## 📖 Book or Review?

Some items hold a mix of two records: the title of a book, but the author, journal, pages, and DOI of a review of that book. StorScan recognizes this and asks which one the item really is.

If the item has a PDF, StorScan reads its first pages and recommends an answer. For example, the review's DOI may be printed in the file, and a 4-page file fits the review, not a 292-page book. StorScan only recommends; the choice is yours.

<p align="center">
  <img src="docs/screenshots/book-or-review.png" alt="Book or review? StorScan recommends &quot;This Item Is the Review&quot; because the attached PDF shows the review's DOI and has 4 pages" width="900">
</p>

After you answer, StorScan compares the item with the record you chose and lists the changes.

For a review, it offers to add the book's author as **Reviewed Author**, so Zotero and your citation style know the item is a review. For a book, it proposes the book's item type and author, and removes the review's journal, volume, and pages.

If you choose the answer the file contradicts, StorScan does what you asked and warns you.

<p align="center">
  <img src="docs/screenshots/book-answered.png" alt="After choosing the review, StorScan proposes adding Diana Garvin as Reviewed Author" width="900">
</p>

## 📚 Which Edition Do You Have?

A book can have many editions, with different publishers, years, and page counts. Without an ISBN, StorScan can't tell which edition your copy is. It lists the known editions, best fit first, and you pick yours.

If the item's PDF shows an ISBN on its copyright page, StorScan recommends that edition.

<p align="center">
  <img src="docs/screenshots/editions.png" alt="Which edition do you have? The 1984 Franklin Watts edition is recommended because the attached PDF shows its ISBN and has 388 pages" width="900">
</p>

---

# 📎 Attachments

**Check Attachments** looks at the attachment files of the items you chose and sorts what it finds into three tabs.

## Missing Files

StorScan looks for each missing file by name in your attachments folder. When it finds the file, it offers to relink it. You can also click **Locate…** to choose the file yourself, or move the record of a file that is truly gone to Zotero's Trash.

<p align="center">
  <img src="docs/screenshots/attachments.png" alt="Missing files tab: a missing PDF was found in the Downloads folder and can be relinked" width="900">
</p>

## Stored Files

StorScan turns PDFs and EPUBs stored inside Zotero into linked files in your author folders. Each file is copied and checked byte for byte, then linked.

Tags, notes, and annotations move to the new attachment. The stored attachment goes to Zotero's Trash, and its file stays there until you empty the Trash.

<p align="center">
  <img src="docs/screenshots/attachments-stored.png" alt="Stored files tab: download.pdf stored in Zotero will become Allen/Allen - 1984 - the nazi seizure of power.pdf" width="900">
</p>

## Files to Organize

StorScan moves linked files into their author folders and gives them the standard name. A file that another item also uses is copied, never moved. In Settings, you can choose to copy every file instead of moving it.

<p align="center">
  <img src="docs/screenshots/attachments-organize.png" alt="Files to organize tab: linked files are moved into their author folders with standard names" width="900">
</p>

---

# 🗂️ Duplicates

**Find Duplicates** compares files byte for byte, so only true duplicates are listed. It finds three kinds:

- **The same file attached more than once to an item.** Annotations on the copy you remove move to the copy you keep.
- **Repeated web links**, such as two links to the same Google Books volume or Amazon product.
- **Extra copies in the attachments folder**: identical files that no Zotero item uses. A copy an item uses is always kept.

You choose which copy to keep. Removed attachments go to Zotero's Trash, and removed files go to the holding folder.

<p align="center">
  <img src="docs/screenshots/duplicates.png" alt="Duplicates page: the same PDF attached twice and two links to the same Google Books volume, with Keep and Remove choices" width="900">
</p>

---

# ✏️ Rename Files

**Check File Names** gives attachment files names built from their item. The default pattern is **Author - Year - Title**; you can use Zotero's own file renaming format instead. You can edit any new name before renaming.

**Also set each attachment's title to its file name** is on by default. With it on, an attachment's title changes to match its new name. The list also shows files that are already named right but whose title doesn't match.

<p align="center">
  <img src="docs/screenshots/rename.png" alt="Rename Files page: four files get new names and one file already named right gets a new title" width="900">
</p>

---

# 🔠 Title Case

**Check Titles** puts English titles into Title Case in Chicago style or APA style. Acronyms and deliberate capitals, such as DNA, iPhone, and McDonald, are kept. You can edit any title before you apply it.

<p align="center">
  <img src="docs/screenshots/title-case.png" alt="Title Case page: lowercase titles with their Title Case versions" width="900">
</p>

---

# 📄 Full Text

**Find Items Without Full Text** lists items that have no PDF or EPUB. For each item you can:

- **Attach File…** to add a PDF or EPUB you already have. The file is copied into the item's author folder with the standard name, checked, and linked.
- **Search** Google Scholar, the publisher's page, or Open Library for a copy.
- **Find a legal open-access copy** with Unpaywall. This is optional; turn it on and add a contact email in Settings.

<p align="center">
  <img src="docs/screenshots/full-text.png" alt="Full Text page: items without a PDF or EPUB, each with Attach File, Scholar and Publisher buttons" width="900">
</p>

---

# ↩️ History & Undo

Every change StorScan makes is recorded here. Click **Details** to see each change, or **Undo** to put things back. Undo restores only what hasn't changed since, so it never overwrites later work.

The **holding folder** keeps the files StorScan removes until you empty it.

<p align="center">
  <img src="docs/screenshots/history.png" alt="History and Undo page: a Rename files batch with its four changes listed and an Undo button" width="900">
</p>

---

# ⚙️ Settings

All of StorScan's settings are on its **Settings** page, next to the tools they change. Changes are saved as you make them. You can set:

- the file-name pattern and author-folder template
- what is added for several authors
- the longest file name
- whether organizing moves or copies files
- whether attachment titles follow file names
- the Title Case style
- which metadata sources to ask
- Unpaywall

<p align="center">
  <img src="docs/screenshots/settings.png" alt="Settings page: file names and folders, and organizing and renaming options" width="900">
</p>

<p align="center">
  <img src="docs/screenshots/settings-sources.png" alt="Settings page: metadata sources, the optional Unpaywall search, and duplicate options" width="900">
</p>

---

# Author-Folder Organization

StorScan incorporates and extends the author-folder organization system originally developed for **Author Folder Organizer**.

Folder names, file-name length, several-author handling, and the folder template (`{{firstCreator}}`, `{{multipleAuthors}}`, `{{year}}`, `{{title}}`) are set on StorScan's Settings page.

Every attached, converted, moved, or renamed file follows the same author-folder rules.

---

# Designed for Large Libraries

StorScan is designed for researchers managing extensive Zotero libraries with linked attachments.

- Results appear as each item is checked, and a long check can be stopped at any time.
- Requests to each metadata service are spaced out, so large checks don't overload the services.
- Whether you're migrating a collection, reorganizing thousands of PDFs, repairing broken links, or cleaning up metadata, every job uses the same steps: check, review, apply, and undo if needed.

---

# Requirements

- **Zotero 9 or 10.**
- **A Linked Attachment Base Directory**, set in Zotero's **Settings → Advanced → Files and Folders**. Organizing, converting, and attaching files need it.
- **Internet access** for metadata checks and full-text searches. The other tools work offline.
- Zotero allows linked files only in **My Library**, so StorScan can't attach or convert files in group libraries.

---

# Installation

1. Download the latest **StorScan** release from the GitHub Releases page.
2. Open **Zotero**.
3. Go to **Tools → Plugins**.
4. Click the ⚙️ gear icon.
5. Choose **Install Plugin From File…**
6. Select the downloaded `.xpi` file.
7. Restart Zotero.

Installing StorScan 2.0 replaces any earlier version of StorScan.

---

# Credits

StorScan was vibe coded with **ChatGPT EDU** and **Claude Code** by **Brian J Griffith** with code derived from **Author Folder Organizer** by **Emiliano Heyns**.

Metadata comes from Crossref, DataCite, OpenAlex, Open Library, Google Books, PubMed, and the library catalogs that Zotero's lookup reaches.

*Screenshots show StorScan with a small sample library.*

---

# License

Please see the repository for licensing information.
