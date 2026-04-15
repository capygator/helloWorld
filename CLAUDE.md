# CLAUDE.md

## Project Overview

A collection of "Hello, World!" programs in 50 programming languages. This is a reference/educational repository — each file is the minimal idiomatic implementation for its language.

## Repository Structure

```
helloWorld/
├── CLAUDE.md          # This file
├── README.md          # Project overview with language list and run instructions
└── languages/         # All source files (50 files, one per language)
    ├── 01_javascript.js
    ├── 02_python.py
    ├── ...
    └── 50_solidity.sol
```

## File Naming Convention

All source files follow the pattern: `NN_languagename.extension`

- `NN` — two-digit number (01–50) representing the language's position in the list
- `languagename` — lowercase language name (e.g., `javascript`, `cpp`, `csharp`, `objectivec`, `fsharp`)
- `extension` — standard file extension for the language

## Code Conventions

- **Minimalism**: Each file contains the shortest idiomatic "Hello, World!" for that language. No unnecessary comments, error handling, or boilerplate beyond what the language requires.
- **Output**: Every program prints exactly `Hello, World!` (with comma, space, and exclamation mark).
- **Language-idiomatic style**: Follow each language's standard conventions (e.g., Java requires a class, Go requires a package declaration, Solidity requires a contract).
- **Headers only when required**: Include shebangs (`#!/bin/bash`), pragmas (`pragma solidity`), or license identifiers (`SPDX-License-Identifier`) only where the language/ecosystem expects them. Do not add unnecessary file-level comments.
- **No dependencies**: Programs use only the language's standard library.

## Development Workflow

There is no build system, test suite, or CI pipeline. This is a static collection of standalone source files.

**To add a new language:**
1. Create a file in `languages/` following the naming convention: `NN_languagename.ext`
2. Write the minimal idiomatic Hello World program
3. Update `README.md` to include the new language in the numbered list and optionally add a run command

**To modify an existing program:**
- Edit the file directly in `languages/`. Keep it minimal and idiomatic.

## Common Run Commands

```bash
node languages/01_javascript.js
python languages/02_python.py
javac languages/03_java.java && java -cp languages HelloWorld
gcc languages/04_c.c -o hello && ./hello
g++ languages/05_cpp.cpp -o hello && ./hello
go run languages/10_go.go
rustc languages/12_rust.rs -o hello && ./hello
bash languages/29_bash.sh
```

## Key Notes for AI Assistants

- Do not add comments, docstrings, or documentation to the language files — they are intentionally minimal.
- Do not add error handling, logging, or extra output beyond "Hello, World!".
- When adding a new language, match the existing style: minimal, idiomatic, no extras.
- The README language list numbering must stay in sync with the file numbering in `languages/`.
