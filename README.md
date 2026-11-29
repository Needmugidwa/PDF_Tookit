# PDF Toolkit NM Solutions

A small desktop app for common PDF tasks: merge PDFs, split pages out of a PDF, convert PDF to Word, and convert Word to PDF.

Version: v06.07.00

## Features

- **Add / remove / clear** PDF files in the file list
- **Merge PDFs** in the order they appear in the list
- **Split PDF** by page ranges, for example `1-3,5,7-10`
- **PDF to Word** (`.docx`), one file at a time
- **Word to PDF** (`.docx`), one file at a time

## Requirements

- Python 3.9 or newer
- Tkinter (included with most Python installs on Windows and macOS)
- Microsoft Word, required by `docx2pdf` on Windows and macOS

## Installation

```bash
pip install pypdf pdf2docx docx2pdf
```

## Running the app

```bash
python pdf_toolkit.py
```

## How to use

1. Click **Add PDFs** and choose one or more files.
2. For **Merge**, select at least two files, then click **Merge PDFs** and name the output.
3. For **Split**, click **Split PDF**, choose a file, enter page ranges, then name the output.
4. For **PDF to Word** or **Word to PDF**, click the button and choose where to save each file.

Progress and results appear in the Status panel at the bottom of the window.

## Known limitations

- Page numbers in split ranges are 1-based, and out-of-range pages are skipped silently.
- Conversions run one file at a time from the save dialogs.
- PDF to Word quality depends on how the source PDF was made. Scanned PDFs usually convert poorly.
- `docx2pdf` needs Microsoft Word installed.

## Project structure

```
.
├── pdf_toolkit.py   # main application
└── README.md
```

## Contributors

- Oryan Nwaoha
- Need Mugidwa

## License

All rights reserved. This repository contains work developed in collaboration with Mr Need Mugidwa at Richfield Graduate Institute of Technology. Not licensed for public distribution, copying, or reuse without explicit permission from the authors.
