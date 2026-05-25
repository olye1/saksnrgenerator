# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Saksnummer Generator** — a Norwegian case number generator. A single-file, no-build web application that generates sequential case numbers in the format `YY/NNNNN` (e.g., `26/00001`).

## Running the App

No build step or dependencies. Open `sak` directly in a browser:

```bash
# Quick local server (Python)
python3 -m http.server 8080
# Then open http://localhost:8080/sak
```

The file `sak` is an HTML file without a `.html` extension — treat it as one.

## Architecture

The entire application lives in a single file: `sak`

- **UI**: Centered card with a semi-transparent dark overlay on a background image (`del2.jpg`, not tracked in the repo).
- **State**: The counter is persisted in `localStorage` under the key `"sakCounter"`. It auto-increments on each button press and is never reset by the app itself.
- **Number format**: `YY/NNNNN` — last two digits of the current year, slash, then a zero-padded 5-digit counter (e.g., `26/00001`).
- **Language**: Norwegian (UI labels and comments are in Norwegian).

## Key Conventions

- No framework, no bundler, no package manager — keep it that way unless there is a strong reason to add one.
- The counter state lives entirely in `localStorage`; there is no backend or server-side persistence.
- If a reset mechanism is ever added, it should be deliberate and visible — accidental counter resets break the uniqueness guarantee of case numbers.
- The missing `del2.jpg` background image is an expected external asset; the app degrades gracefully (dark background) without it.
