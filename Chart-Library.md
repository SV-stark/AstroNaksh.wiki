# 📚 Chart Library & Storage

AstroNaksh stores all birth charts locally in a SQLite database. Learn how to manage, organize, and backup your chart collection.

---

## 💾 How Charts are Stored

### Local Database
- All charts saved in **SQLite database**
- Located in app data directory
- **100% local** – no cloud storage
- **Private** – only you have access

### Automatic Features
- Auto-save on chart generation (if enabled)
- Timestamp for each chart
- Search by name

---

## 📊 Managing Your Charts

### From Home Screen

#### Viewing Charts
1. Scroll through saved charts list
2. Use search bar to find by name
3. Click any chart to open

#### Chart Information Displayed
- Name
- Date of birth
- Time of birth
- Location
- Save date

### Chart Actions

| Action | How To |
|--------|--------|
| **Open** | Click on chart |
| **Delete** | Right-click → Delete |
| **Search** | Type in search bar |
| **Sort** | By name, date, or birth date |

---

## 🔍 Search & Filter

### Search Options
- **By Name** – Partial matches supported
- **By Date** – Filter by birth date range
- **By Location** – Find charts from specific places

### Sorting Options
| Sort By | Description |
|---------|-------------|
| Name (A-Z) | Alphabetical |
| Birth Date | Oldest to newest |
| Save Date | Recently saved first |
| Location | Grouped by place |

---

## 💾 Backup & Restore

### Finding Your Database

**Windows:**
```
%APPDATA%\AstroNaksh\astronaksh.db
```

**Linux:**
```
~/.local/share/AstroNaksh/astronaksh.db
```

### Creating a Backup

1. Close AstroNaksh
2. Navigate to database location
3. Copy `astronaksh.db` to safe location
4. Rename with date (e.g., `astronaksh_2026-02-06.db`)

### Restoring from Backup

1. Close AstroNaksh
2. Navigate to database location
3. Replace `astronaksh.db` with backup file
4. Reopen AstroNaksh

> ⚠️ **Warning:** Always backup before restoring to avoid data loss!

---

## 📤 Export Options

### Individual Chart Export
- Export chart data as JSON
- Export chart image as PNG

### Future Features (Planned)
- Batch export
- Cloud sync (optional)
- Import from other software

---

## 🗑️ Clearing Data

### Delete Individual Charts
1. Right-click on chart
2. Select "Delete"
3. Confirm deletion

### Clear All Charts
1. Go to Settings → Data
2. Select "Clear All Charts"
3. Confirm (cannot be undone!)

### Factory Reset
Removes all data including:
- All saved charts
- All settings and preferences
- Returns to default state

---

## 📈 Storage Usage

### Typical Sizes
| Content | Approximate Size |
|---------|------------------|
| One chart | ~5-10 KB |
| 100 charts | ~0.5-1 MB |
| 1000 charts | ~5-10 MB |

### Database File
- Grows incrementally
- Periodically optimizes automatically
- No manual maintenance needed

---

## 🔗 Related Topics

| Feature | Description |
|---------|-------------|
| [[Quick Start|Quick-Start]] | Creating your first chart |
| [[Settings|Settings]] | Configuring save options |
| [[Birth Chart|Birth-Chart]] | Chart interpretation |
