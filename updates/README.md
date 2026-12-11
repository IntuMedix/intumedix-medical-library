# Incremental Library Updates Folder (`updates/`)

This folder enables **zero-reinstall incremental (delta) updates** for **`IntuScope & IntuPDF` (`v3.8.0+`)** users inside Anki!

## How It Works

When new or updated files are added here (or published as Release assets via `publish_library_update.py`):

1. **`.imkpkg.zip` medical packages** placed inside `updates/` are automatically discovered by Anki on startup (and via `Tools → IntuScope & IntuPDF → 🔔 فحص تحديثات المكتبة الطبية`).
2. Students see a clear notification showing **only the new/changed files and their small download size** (without re-downloading the full `207.55 MB` library!).
3. Clicking **"⚡ تحديث الملفات الجديدة فقط الآن"** downloads only the changed files, verifies integrity (`SHA-256` / Git blob SHA), merges new concepts seamlessly into `library_master.db` with an automatic rollback snapshot, and preserves existing user notes/bookmarks.

## Author Upload Workflows

You can publish updates in **any of three ways**:
1. **Recommended CLI (`publish_library_update.py`)**:
   ```bash
   python -B publish_library_update.py --delta-package path/to/new_pack.imkpkg.zip --notes "Added new high-yield clinical concepts"
   ```
2. **GitHub Browser Drag-and-Drop**: Upload a `.imkpkg.zip` package (or data file like `wikidata_multilingual_cache.jsonl`) directly into this `updates/` folder on GitHub.
3. **GitHub Releases UI**: Upload a `.imkpkg.zip` asset or replace `medical_dictionary_full.db.gz` / `intumedix_full_concepts.zip` directly on the Latest Release — SHA-256 digests are checked automatically.
