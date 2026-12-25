# MingMing

Free, offline-first medical study app.

[Code](https://github.com/Grung-khan/MingMing) · [Releases](https://github.com/Grung-khan/MingMing-releases/releases) · [PWA](https://grung-khan.github.io/MingMing-pwa/) · [Telegram](https://t.me/mingming_khan)

<a href="https://buymeacoffee.com/mingmingapp"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="28"></a>

## About

MingMing is a free, offline-first study app for medical and health-science students: **MBBS, BDS, USMLE Step 1/2/3, MD, PLAB, UKMLA, AMC, SMLE, Pharmacy, Medical Technician** and allied health.

It reads unencrypted SQLite databases that you provide: qbanks, libraries and flashcards. Everything runs on your device: no account, no cloud, no tracking. The only network use is optional AI (Gemini, with your own key) and the startup update check.

## Features

**Content**
- Import qbank, library and flashcard databases (`.db` / `.sqlite` / `.sqlite3` / `.bin`, or a ZIP).
- Libraries: article readers, reference content, and clinical workflows such as VisualDX.
- [Schema docs](docs/) and the [manifest template](docs/manifest-template.json).

**Reading & notes**
- **Notebook:** notes with topics, subtopics and tags, readable in the article reader.
- **Highlights** in several colours with a configurable toolbar.
- **Keyboard cursor** for mouse-free reading and selecting.
- **Content fonts:** import your own `.woff2` / `.woff` / `.ttf` / `.otf`.
- **Page colours** plus 4 app themes: Light, Dark, Surgical Scrub, Champion Gold.

**Study**
- Sessions by discipline, system and topic; Study or Exam mode; include previously incorrect questions; flag; resume.
- Three session styles: MingMing, NBME, Amboss.
- Built-in timer per block.

**AI**
- AI walkthroughs and question-aware chat (Gemini, your own key).

**Progress**
- Per-qbank progress, discipline reports, predicted score, filters and search.

**Backup**
- Export/import a JSON backup across platforms.

## Screenshots

### Desktop / wide

<img src="screenshots/wide/homescreen.png" alt="Home screen" width="280"> <img src="screenshots/wide/qbanks.png" alt="Qbanks tab" width="280"> <img src="screenshots/wide/library-article.png" alt="Library viewer" width="280"> <img src="screenshots/wide/library-lexi.png" alt="Lexi-Drugs library" width="280"> <img src="screenshots/wide/uptodate.png" alt="UpToDate library" width="280">

### Tablet / narrow

<img src="screenshots/narrow/mingming-screen.png" alt="MingMing session" width="180"> <img src="screenshots/narrow/nbme-session.png" alt="NBME session" width="180"> <img src="screenshots/narrow/settings-1.png" alt="Settings" width="180"> <img src="screenshots/narrow/settings-2.png" alt="Settings" width="180">

More in the [screenshots folder](screenshots/).

## Download

Go to [**Releases**](https://github.com/Grung-khan/MingMing-releases/releases) for the latest version.

| Platform | File | Notes |
|---|---|---|
| 🪟 Windows | `MingMing_X.Y.Z_x64-setup.exe` | Run installer, follow prompts |
| 🤖 Android | `MingMing-X.Y.Z.apk` | Enable "Install from unknown sources" if needed |
| 🐧 Linux (Debian/Ubuntu) | `MingMing_X.Y.Z_amd64.deb` | `sudo dpkg -i MingMing_X.Y.Z_amd64.deb` |
| 🐧 Linux (Fedora/RHEL/openSUSE) | `MingMing-X.Y.Z-1.x86_64.rpm` | `sudo rpm -i MingMing-X.Y.Z-1.x86_64.rpm` (or `sudo dnf install ./MingMing-X.Y.Z-1.x86_64.rpm`) |
| 🌐 PWA (iPhone / iPad / Mac / any browser) | [Open PWA](https://grung-khan.github.io/MingMing-pwa/) | The only option for iOS/iPadOS users (there is no native iOS app). Open in Safari → Share → **Add to Home Screen**. On macOS/desktop Chrome or Edge, use the install icon. |

> **PWA:** an installable web app aimed at iPhone, iPad and Mac users, running in the browser with local browser storage (BYO database import). Best on Safari 16.4+, current Chrome/Edge/Firefox. Prefer the native apps for large databases.

## How to Use

https://github.com/user-attachments/assets/907f9b20-f454-4a28-9bff-c939d8ebbc78

### 1. Install

- 🪟 **Windows:** run `MingMing_X.Y.Z_x64-setup.exe`.
- 🤖 **Android:** open the `.apk`; allow installs from unknown sources if prompted.
- 🐧 **Linux:** `sudo dpkg -i MingMing_X.Y.Z_amd64.deb` or `sudo rpm -i MingMing-X.Y.Z-1.x86_64.rpm`.
- 🌐 **PWA:** open the [PWA](https://grung-khan.github.io/MingMing-pwa/), install it (Safari → Share → **Add to Home Screen** on iOS; install icon on Chrome/Edge), then import a database ZIP inside the app.

### 2. Import Resources (Qbanks / Libraries / Flashcards)

MingMing ships no databases. Import your own:

1. Obtain a database ZIP you have the right to use.
2. Open MingMing → **Import**.
3. Pick the ZIP and wait for the import to finish.
4. Open the Qbanks, Libraries or Flashcards tab.

**ZIP structure:** one top-level folder containing everything; no loose files at the top. A `manifest.json` (display name, description, publisher, version, tags) and `icon.png` are strongly recommended. Without them the resource still imports, but gets a generic name and no attribution.

### 3. Manage Resources Manually (Optional)

**Windows**
```
C:\Users\{your-username}\AppData\Roaming\MingMing\local-databases\
```
**Linux**
```
/home/{your-username}/.local/share/MingMing/local-databases/
```
**Android**

`Android/data/` is not directly accessible on most phones:
1. Connect the phone to a PC by USB and choose **File Transfer**.
2. Open `Internal Storage/Android/data/com.mingming.app/files/local-databases/`.
3. Paste unzipped resource folders, or delete ones you no longer need.
4. In MingMing, tap **Refresh Databases** in Settings.

**PWA (browser / iOS / iPadOS / macOS)**

Imported databases live in browser storage (OPFS/IndexedDB). Use **Export / Import** in Settings to move or back them up; browser storage can be evicted under pressure.

## Manifest.json and icon.png

A resource is one top-level folder with a `manifest.json` (source of truth for name, description, publisher, version, tags, icon and routing) and usually an `icon.png`. Both are optional: without a manifest the legacy name-sniffing fallback applies, with a generic name and no attribution.

Copy the [manifest template](docs/manifest-template.json) and edit it.

**Manifest rules**
- `manifestVersion` must be `1`.
- `resourceId` must equal the folder name (compared case-insensitively, letters and digits only).
- `primaryDb` must name a file that exists in the folder.
- `type` is `qbank`, `library` or `flashcard`; pair it with a valid `adapter` (see below).
- `publisher` is the single attribution field.
- `files` lists every file/folder in the package (`__MACOSX` and similar are skipped on import).

| `type` | valid `adapter` values |
|---|---|
| `qbank` | `qbank` |
| `library` | `article`, `uptodate`, `lexi-drugs`, `visualdx`, `access-medicine` |
| `flashcard` | `flashcard` |
| `ccs` | `ccs` |

**Folder structure**
```
local-databases/
  my-qbank/                 # folder name = resourceId
    manifest.json           # recommended
    icon.png                # optional publisher logo
    my-qbank.db             # primary database
    media/                  # optional images referenced by the content
    my-qbank.db-shm         # optional SQLite journal files
    my-qbank.db-wal
```
- The primary DB must be `.db`, `.sqlite`, `.sqlite3` or `.bin`.
- `-wal` / `-shm` files are kept alongside the DB.
- Files matching `search`, `fts` or `index` are excluded from primary-file selection.

## Database Schema

MingMing supports **qbanks**, **libraries**, **flashcards** and **CCS case banks**: each is a folder in `local-databases/` with a manifest and a primary database.

- [Question Bank Schema](docs/schema-qbank.md): `qbank` adapter (Questions, Answers, Subjects, Systems, Refs, Search; linked sets via `parentQId`/`questionType`)
- [Article Library Schema](docs/schema-article.md): `article` adapter (Docs, TOC, Search)
- [UpToDate Library Schema](docs/schema-uptodate.md): `uptodate` adapter (Docs, TOC + `audience`, Search, Graphics)
- [Lexi-Drugs Schema](docs/schema-lexidocs.md): `lexi-drugs` adapter (document, chapter, field, view, viewfield, indexitem, media)
- [VisualDX Schema](docs/schema-visualdx.md): `visualdx` workflow (diagnostic databases + module/body-location configs + assets)
- [Flashcard Schema](docs/schema-flashcard.md): `flashcard` adapter (qbank-schema database with `type: "flashcard"`)
- [CCS Case Bank Schema](docs/schema-ccs.md): `ccs` adapter (single-file case bank: Meta, Cases, Orders, optional CasesFts)

## Getting Help

- **Community:** [t.me/mingming_khan](https://t.me/mingming_khan) for updates, discussion and support. Community-run; MingMing is not affiliated with or endorsed by any qbank provider. Verify the authenticity and legality of third-party resources.
- **Support the project:** <a href="https://buymeacoffee.com/mingmingapp"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="24"></a>
- **Bugs & requests:** [Open an Issue](https://github.com/Grung-khan/MingMing-releases/issues).

## License

MingMing is free software licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. The source code and license text are at [Grung-khan/MingMing](https://github.com/Grung-khan/MingMing).


MingMing does not ship with, distribute, or provide access to any third-party copyrighted qbank content. All database files must be obtained and used in compliance with applicable laws and the terms of their respective owners. MingMing does not grant any rights to use third-party content.

The use of trademarked names (uWorld, Amboss, NBME, USMLE-Rx, Mehlman, etc.) describes the interface style a screen resembles, or names internal functions in the code. It does not imply affiliation, endorsement, or association with any qbank provider, nor compatibility with their database formats: MingMing defines its own schema, and imported resources must follow it. Names may be changed if a rights holder requires it.


You are solely responsible for ensuring that any databases you import were obtained legally and that your use complies with applicable terms of service and copyright law.
