# LaTeX Template

A German-language LaTeX template for academic papers and theses, configured with bibliography, glossary, listings, and a clean scientific style.

## Features

- **Bibliography**: Configured with `biblatex` and Biber backend (authoryear style)
- **Glossary/Abbreviations**: Pre-configured with `glossaries` package and acronyms support
- **Code Listings**: Scientific code listing style with syntax highlighting
- **Smart References**: `\anyref{}` command for consistent reference formatting
- **Custom Citation Commands**: `\parencite`, `\vglparencite`, `\multicite`
- **Professional Typography**: Times font, onehalf spacing, A4 paper with proper margins

## Usage

1. Edit `title.tex` to set your document title and author
2. Add your bibliography entries to `literatur.bib`
3. Add abbreviations to `glossary.tex` (e.g., `\newacronym{poc}{PoC}{Proof of Concept}`)
4. Add your content sections in `sections/*.tex`
5. Run `pdflatex`, `biber`, `pdflatex`, `pdflatex` to compile

## Directory Structure

```
├── main.tex           # Main document with preamble
├── title.tex          # Title page
├── literatur.bib      # Bibliography
├── glossary.tex       # Abbreviations
├── sections/          # Content sections
├── grafiken/          # Figures
├── tabellen/          # Tables
├── listings/          # Code listings
└── latex/             # Configuration files
    ├── imports.tex    # Package imports
    ├── citation.tex   # Citation setup
    ├── listings.tex   # Code listing styles
    └── ref.tex        # Reference commands
```

## Compilation

```bash
pdflatex main
biber main
pdflatex main
pdflatex main
```

Or use your favorite LaTeX editor (VS Code with LaTeX Workshop, TeXmaker, etc.).
