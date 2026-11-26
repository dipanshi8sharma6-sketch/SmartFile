# SmartFile — Automatic File & Notes Organizer

[![Python Version](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Standard Library](https://img.shields.io/badge/Dependencies-Standard%20Library%20Only-orange)](#built-with)
[![Tests Passing](https://img.shields.io/badge/Unit%20Tests-30%2F30%20Passed-brightgreen)](#automated-testing)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](#quick-start)

An intelligent, rule-based file organization and analytics system written entirely in pure Python. Designed for students, researchers, and professionals to automatically scan, categorize, and inspect academic notes, lecture sheets, assignments, images, and documents without third-party dependencies.

---

## Table of Contents
- [Key Features](#key-features)
- [Permanent Demo Environment](#permanent-demo-environment)
- [Project Architecture](#project-architecture)
- [Quick Start](#quick-start)
- [Interactive Menu Walkthrough](#interactive-menu-walkthrough)
- [Python Curriculum Mapping (E3–E10)](#python-curriculum-mapping-e3e10)
- [Automated Testing](#automated-testing)
- [Resetting the Demo](#resetting-the-demo)

---

## Key Features

- **Rule-Based Smart Organization:** Automatically sorts files into academic categories (`College/DSA/`, `College/DBMS/`, `College/Python/`, `College/Mathematics/`) and functional subdirectories (`Assignments/`, `Notes/`, `Lab/`, `Projects/`) with automatic extension fallbacks (`Documents/`, `Images/`).
- **Non-Destructive Copy Engine:** Uses `shutil.copy2()` to copy files while preserving original timestamps and metadata. Original source files in `test_files/` remain untouched.
- **Collision Protection:** Generates unique suffixes (`_1`, `_2`) if files with identical names originate from different source folders, completely preventing overwrites.
- **Idempotent Repeated Runs:** Checks file size and SHA-256 cryptographic hashes prior to copying. Running organization repeatedly will not generate redundant copies or duplicates.
- **Cryptographic Duplicate Detection:** Uses two-stage verification (file size grouping followed by chunked SHA-256 hashing) to confirm identical content accurately.
- **Search & Filtering:** Multi-token keyword search using `.split()`, dot-optional extension search, and size-range filtering via lambda expressions and `filter()`.
- **Windows-Safe Renaming:** Validates file names against illegal characters and Windows reserved device names (`CON`, `PRN`, `AUX`, `NUL`, `COM1-9`, `LPT1-9`).
- **Deep Folder Analytics:** Calculates storage metrics recursively (**E9 Recursion**), computes extension percentages, identifies extreme files, and exports audit logs to CSV and formatted TXT reports.

---

## Permanent Demo Environment

The repository includes a self-contained demonstration sandbox that works immediately upon cloning:

- **`test_files/` (Input Directory):** Contains 9 realistic sample files covering text and genuine binary formats:
  - `DSA_assignment.txt` — Trees and algorithms assignment
  - `DBMS_notes.txt` — ACID properties and concurrency notes
  - `Python_notes.txt` — Python course concepts review
  - `maths_assignment.docx` — Valid OpenXML DOCX document package
  - `resume.pdf` — Valid, openable PDF-1.4 document
  - `photo.jpg` — Valid, openable JPEG image
  - `project_report.txt` — Project summary document
  - `duplicate1.txt` & `duplicate2.txt` — Exact identical files for verifying SHA-256 duplicate detection
- **`organized_files/` (Output Directory):** Automatically created destination directory where categorized files are copied when running Option 2.

---

## Project Architecture

```text
SmartFile/
│
├── main.py                     # Interactive 11-option terminal menu & event loop
├── scanner.py                  # Folder scanner & recursive directory size engine
├── organizer.py                # Rule matching, non-destructive copy & collision logic
├── analyzer.py                 # File metrics, extension stats & zip() pairing
├── duplicate_detector.py       # Two-stage SHA-256 cryptographic duplicate detector
├── search.py                   # Multi-token keyword, extension, and size search
├── renamer.py                  # Safe file renamer with reserved device name checks
├── recent_files.py             # Calendar-day and rolling window recent file tracker
├── reporter.py                 # Inventory CSV export and summary TXT generator
├── rules_manager.py            # CSV rule configuration manager (view/add/remove/reset)
├── setup_demo.py               # Demo environment generator and reset utility
├── utils.py                    # Path resolution, input validators & formatting helpers
│
├── test_files/                 # Permanent demo input folder (kept pristine)
│   ├── DBMS_notes.txt
│   ├── DSA_assignment.txt
│   ├── duplicate1.txt
│   ├── duplicate2.txt
│   ├── maths_assignment.docx
│   ├── photo.jpg
│   ├── project_report.txt
│   ├── Python_notes.txt
│   └── resume.pdf
│
├── organized_files/            # Destination directory for categorized files
├── data/                       # Application configuration and history records
│   ├── rules.csv               # Configurable classification rules
│   └── organization_history.csv# Operation audit log
├── reports/                    # Generated summary audit reports
└── tests/                      # Automated unittest test suite (30 unit tests)
    ├── test_scanner.py
    ├── test_organizer.py
    ├── test_analyzer.py
    ├── test_duplicate_detector.py
    ├── test_search.py
    ├── test_reporter.py
    ├── test_integration.py     # 9-stage end-to-end integration test
    └── test_cases.txt          # Test specifications matrix
```

---

## Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/<your-username>/SmartFile.git
cd SmartFile
```

### 2. Run the Application
```bash
python main.py
```
*No external dependencies or `pip install` required. Built entirely with the standard library.*

---

## Interactive Menu Walkthrough

When you launch `main.py`, the interactive terminal menu appears:

```text
==================================================
   SMARTFILE - AUTOMATIC FILE & NOTES ORGANIZER
==================================================
Current Scanned Folder: test_files
Total Files Loaded:     9

1.  Scan Files
2.  Organize Files (Copy to organized_files)
3.  Search Files
4.  Detect Duplicate Files (SHA-256)
5.  Rename File
6.  View Recent Files
7.  Analyze Folder
8.  Generate Reports (CSV & Summary)
9.  Manage Organization Rules
10. View Organization History
11. Exit
==================================================
```

### Recommended Viva Demo Flow
1. **Option 1 (Scan):** Scans `test_files/` and displays metadata for all 9 sample files.
2. **Option 4 (Duplicate Detection):** Demonstrates cryptographic SHA-256 duplicate detection, confirming `duplicate1.txt` and `duplicate2.txt` are identical without deleting them.
3. **Option 2 (Organize):** Previews the categorized destination paths, requests confirmation, and copies files into `organized_files/`.
   - *Repeat test:* Run Option 2 a second time to show idempotency (0 files copied, 9 files skipped because they are already up-to-date).
4. **Option 3 (Search):** Search by keyword (`DSA`), extension (`.docx`), or size boundaries.
5. **Option 7 & 8 (Analyze & Report):** View storage distributions, extreme files, and generate CSV/TXT reports in `data/` and `reports/`.

---

## Python Curriculum Mapping (E3–E10)

This project was built for the **Computational Thinking and Programming** course and demonstrates the following concepts:

| Module | Concept | Implementation in Code |
| :--- | :--- | :--- |
| **E3** | Basics & Flow Control | `while True` event loops, `if/elif/else` branching, `int()`/`float()` conversion in `main.py` and `utils.py`. |
| **E4** | String Methods & Slicing | `.lower()`, `.strip()`, `.split()` in `search.py` and `organizer.py`; `.find()` and `.index()` in `search.py`; `.isupper()` and `.islower()` in `utils.clean_category_name()`. |
| **E5** | Loop Controls | `for` and `while` loops, `break` on exit/cancel, `continue` to skip existing files in `organizer.py` and `scanner.py`. |
| **E6** | Membership, `enumerate()`, `zip()` | `in` membership testing; `enumerate()` for numbered menus; `zip()` in `analyzer.py` pairing extension names with counts. |
| **E7** | Collections (List, Tuple, Dict, Set) | File metadata dictionaries, immutable move tuples, and `set()` for unique extensions and collision-prevention reservations. |
| **E8** | Lambdas, `map()`, `filter()` | `min()`/`max()` key lambdas; `filter(lambda ...)` for size filtering in `search.py`; `map(lambda ...)` for byte-to-MB conversions in `analyzer.py`. |
| **E9** | Recursion | `calculate_directory_size_recursive()` in `scanner.py` with base cases (file/empty) and recursive calls for subdirectories. |
| **E10** | Exception Handling | Specific `try/except/else/finally` blocks handling `FileNotFoundError`, `PermissionError`, `ValueError`, `OSError`, and `csv.Error`. |

---

## Automated Testing

### Run the Unit Test Suite (30 Tests)
```bash
python -m unittest discover -s tests -v
```

### Run the End-to-End Integration Test
```bash
python tests/test_integration.py
```

All 30 unit tests and 9 integration verification stages pass with 100% success.

---

## Resetting the Demo

To reset the demonstration environment back to its initial state:
- **From Menu:** Choose Option 2 ("Organize Files"), then select Sub-option 2 ("Reset organized_files/").
- **From Terminal:** Run the setup script:
  ```bash
  python setup_demo.py
  ```
*Original sample files in `test_files/` are never deleted or modified.*
