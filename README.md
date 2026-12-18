# DriveDrop

Download Google Drive folders file by file in Chrome, keeping the folder structure without creating a ZIP archive.

![DriveDrop for Google Chrome](media/marquee.png)

DriveDrop lets you review a folder before downloading it. Paste a Google Drive folder link, scan its subfolders, then select the files you want. Chrome saves each file in its original place under `Downloads/DriveDrop/`, so you can open completed files while the rest are downloading.

[Visit the DriveDrop product site](https://drivedrop-app.vercel.app)

## Key features

- **Selective downloads** — Search and filter scan results by file type, then choose individual files across subfolders.
- **Google Workspace exports** — Save Docs as DOCX, Sheets as XLSX, Slides as PPTX and Drawings as PDF. Other downloadable files keep their original format.
- **Queue controls** — Pause or resume the whole queue, cancel individual files and retry failed transfers.
- **Permission checks** — See which files the owner has restricted and which formats Drive cannot export. DriveDrop skips both.
- **Filename handling** — Flag duplicate names during scanning and add numbered suffixes when local paths collide.

## Screenshots

| Folder scan | Download progress | Filtered results | Restricted files | Settings |
| --- | --- | --- | --- | --- |
| ![Scanned folder](media/screenshot-scanned.png) | ![Active downloads](media/screenshot-downloading.png) | ![Filtered file list](media/screenshot-filtered.png) | ![Locked items](media/screenshot-locked.png) | ![Extension settings](media/screenshot-settings.png) |

## How it works

### Chrome extension

1. **Connect.** The React popup in `src/popup/` sends requests to the Manifest V3 service worker in `src/background/index.ts`. Chrome Identity manages OAuth sign-in and token refresh for read-only Drive access.
2. **Scan.** The scanner in `src/drive/` walks folders breadth-first using the Google Drive API v3. It reads every page of metadata, records relative paths and tracks folder IDs to prevent shortcut loops. Scans stop at 5,000 entries or 25 levels and flag incomplete results.
3. **Download.** The queue in `src/background/` starts up to three transfers at a time through Chrome’s download manager. Drive handles Workspace exports. Each selected file goes directly from Drive to Chrome, preserving paths such as `Downloads/DriveDrop/Project/Notes/Brief.docx`.

### Licensing backend

A separate Cloudflare Worker in `server/` manages licenses and device activations in D1. It verifies signed Polar webhooks and checks the order with Polar before updating license records for purchases or refunds. Resend handles license emails, and Cloudflare Turnstile protects the recovery form.

The extension verifies signed license tokens locally. The licensing server stays out of the file transfer path.

## Tech stack

| Area | Technologies |
| --- | --- |
| Extension | TypeScript, React, Vite, Chrome Manifest V3 |
| Drive integration | Google Drive API v3, Chrome Identity, Chrome Downloads |
| Licensing | Cloudflare Workers, D1, Wrangler, Polar, Resend, Turnstile |
| Testing | Vitest, Testing Library, jsdom, Puppeteer Core |

## About this repository

DriveDrop is a commercial product, so its source code stays private. This public repository documents the product and its architecture. The paths and commands below refer to the private project. This showcase has no runnable build.

### Local development and testing

With the private source, Node.js 20+, npm 10+ and Google Chrome installed, run each command from the project root as needed.

| Command | Purpose |
| --- | --- |
| `npm install` | Install extension dependencies. |
| `npm run dev` | Preview the popup with mock data, without Google sign-in. |
| `npm run build` | Type-check and bundle the extension into `dist/` for loading unpacked in Chrome. Live sign-in requires OAuth configuration. |
| `npm test` | Run Vitest tests for scanning, queue behavior and the popup. |
| `npm run test:e2e` | Exercise the extension in real Chrome using a local mock Drive API. |
| `npm --prefix server install` | Install licensing server dependencies. |
| `npm --prefix server test` | Run the server’s Vitest suite. |

## Project status

The extension targets Google Chrome. The licensing backend is in sandbox testing. End-to-end purchase, activation and refund verification remains pending before production rollout.
