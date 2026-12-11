# LMBook

A local learning notebook. Add your course sources and learning goals, check which goals the sources actually cover, and turn them into source-grounded two-person audio episodes and flashcards.

> **An opinionated app, built for one person.** LMBook was made for my own studying: Dutch and English courses, long listening sessions, and a strong preference for seeing the source evidence behind every claim. The defaults, the supported languages and the provider choices reflect that. It is shared as-is in case it is useful to someone else, not as a general-purpose product. Expect rough edges, and expect issues and feature requests to be handled on a best-effort basis.

## What it does

- **Notebooks of sources.** Import PDF, DOCX, PPTX, HTML, Markdown, TXT, CSV, PNG/JPEG images (up to 20 MB each) and audio recordings (up to 500 MB). Originals are kept next to the extracted text.
- **Offline OCR** for printed English and Dutch pages, using bundled Tesseract data. No Python needed.
- **Local transcription** of recordings with faster-whisper (optional, needs Python), with timestamped segments that jump back to the audio.
- **Learning goals and coverage.** Paste goals or extract them from a document, then check which goals the sources support. Proposed quotes are only accepted when they match the source text exactly.
- **Source-grounded chat** that shows which passages it was given.
- **Audio episodes.** Plan an outline, write and edit chapter scripts, then generate two-speaker audio with Google Cloud or Cartesia. Audio is cached and resumable, with WAV/MP3 export.
- **Flashcards** generated from selected sources (vocabulary or concepts), with practice in both directions.
- **Obsidian vault folders** can be opened as notebooks and their Markdown notes imported as sources.
- **Backups.** Portable ZIP backup and restore, plus Markdown export.

Everything is stored on your computer. Your material is only sent to an AI or speech provider when you ask for an analysis, a chat answer, a script, flashcards or audio.

## Requirements

| Needed for | What to install |
| --- | --- |
| Running from source | [Node.js](https://nodejs.org) 24 or newer |
| Any AI feature | At least one thinking provider (see below) |
| Flashcard generation | The Codex CLI (flashcards always use Codex) |
| Audio episodes | A Google Cloud project with Text-to-Speech, or a Cartesia API key |
| MP3 export (optional) | `ffmpeg` on `PATH`, or `FFMPEG_PATH` in `.env` |
| Local transcription (optional) | Python 3; the app sets up its own virtual environment and model |

Notebooks, sources, OCR and backups work without any provider.

## Quick start

### Desktop app

Download the Windows installer or portable app, or the macOS DMG, from the [Releases](../../releases) page.

The builds are not code-signed. Windows SmartScreen may warn on first launch ("More info" → "Run anyway"). On macOS, open the app once, then allow it under **System Settings → Privacy & Security**.

Desktop data is stored in `%APPDATA%/LMBook` on Windows and `~/Library/Application Support/LMBook` on macOS.

### From source

```sh
git clone <this repository>
cd LMBook
npm install
cp .env.example .env      # Windows PowerShell: Copy-Item .env.example .env
npm run dev
```

Open <http://127.0.0.1:4317>. Data is stored in `./data`.

The server only listens on `127.0.0.1`. It has no user accounts, so **do not expose it to a network or the internet.**

To run the desktop app from source, use `npm run desktop`. To build installers, use `npm run desktop:dist` (Windows) or `npm run desktop:dist:mac` (macOS); output goes to `release/`.

## Configuring providers

Most settings can be made in the app under **Connections & settings**. The `.env` file only holds optional fallbacks and paths. Each variable is described in [`.env.example`](.env.example).

### Thinking providers (pick one or more)

- **Codex CLI.** Install the [Codex CLI](https://github.com/openai/codex), run `codex login`, then choose **Check Codex connection** in Settings. LMBook uses `codex app-server` with your existing login, in read-only threads with tools disabled. Set `CODEX_CLI_PATH` if the CLI is not found automatically. Your account's usage limits and terms apply.
- **OpenCode.** Install OpenCode and log in, or set `OPENCODE_API_KEY` for direct API access to a model with a `/chat/completions` endpoint. Check OpenCode's terms for whether your plan may be used for non-coding traffic.
- **Ollama (fully local).** Run [Ollama](https://ollama.com), pull a model (default: `qwen3:8b`) and select it in Settings. Output quality depends on the model and your hardware.

### Speech providers (for audio episodes)

- **Cartesia.** Paste your API key under **Connections & settings → Cartesia speech**. It is stored in a local credential file in the data folder, never in notebook exports. Previews and episodes use Cartesia credits, roughly one per script character.
- **Google Cloud Text-to-Speech.** Create a project with the Text-to-Speech API enabled and billing attached, then run:

  ```sh
  gcloud auth application-default login
  gcloud auth application-default set-quota-project YOUR_PROJECT_ID
  ```

  Enter the project ID under **Connections & settings → Google speech**. Generate a short preview and check your billing before generating hours of audio.

Cost estimates shown in the app are approximate. They are not a spending cap.

### Local transcription

Open **Connections & settings → Local transcription**. It creates a managed Python virtual environment and downloads a faster-whisper model (`large-v3` or `large-v3-turbo`). NVIDIA GPU acceleration is optional; on Windows the setup installs the CUDA libraries into that environment. Set `LMBOOK_PYTHON` if `python` / `python3` is not on `PATH`.

## Limitations

- Built around **English and Dutch**. OCR data, passage selection and voices are tuned for those two languages.
- Quote matching proves that a quote appears in a source. It does not prove that the claim is correct or that a goal is fully covered.
- Passage selection is lexical (word overlap), not semantic search.
- OCR is for printed text. It does not handle diagrams or handwriting reliably.
- Episode length is an estimate. Check the scripted-minute count before paying for audio.
- Desktop builds are unsigned and do not auto-update.

## Data and backups

| Location | Contents |
| --- | --- |
| `data/sennibook.sqlite` | Notebooks, sources, goals, scripts (the file keeps the project's original name) |
| `data/audio/` | Generated audio and cache |
| `data/originals/` | Uploaded files and recordings, unchanged |

Under **Connections & settings → Notebook backups**, **Back up this notebook** creates a portable ZIP, and **Restore a notebook** imports one as a new notebook. Markdown export is a readable copy for tools such as Obsidian, not a full backup. Unsent drafts are kept in browser storage on the device and are not part of backups.

## Development

```sh
npx playwright install chromium   # once, for the integration tests
npm test                          # type-check, build, then run the test suite
npm run test:desktop              # build and smoke-test the Electron app
npm run format
```

Stack: React and Vite frontend; Express and TypeScript backend; Node's built-in SQLite; Electron for the desktop app.

| Path | Purpose |
| --- | --- |
| `src/` | React interface |
| `server/` | Local API, provider adapters (`providers.ts`), episode jobs (`jobs.ts`) |
| `shared/` | Types and defaults shared by both, including subject profiles (`model.ts`) |
| `electron/` | Desktop shell |
| `python/` | Local transcription worker |
| `resources/ocr/` | Bundled Tesseract language data (Apache-2.0, see its README) |

Keep credentials in `.env` or the app's credential files. Never put them in source files or in `VITE_` variables, which are shipped to the browser.

### Releases

The GitHub Actions workflow builds, tests and packages Windows and macOS builds for every push and pull request. Pushing a tag such as `v0.3.11` also publishes those packages as a GitHub release:

```sh
npm version patch        # bumps package.json and creates the tag
git push --follow-tags
```

## Licence

MIT, see [LICENSE](LICENSE). Bundled third-party assets keep their own licences: the Tesseract language data is Apache-2.0 (`resources/ocr/`), and the wallpaper photos in `public/wallpapers/` are from [Pexels](https://www.pexels.com/license/) under the Pexels licence.
