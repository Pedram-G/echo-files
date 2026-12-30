# Echo Files

A Telegram Mini App for the Echo file-relay bot: a small, design-led
dashboard for files and music sent to a personal assistant through Telegram.

## Design

Cream and ink with a single orange accent, oversized typography, a vinyl
motif and an audio waveform. Persian, right-to-left, built for Telegram's
Web App container with a graceful fallback in a plain browser.

## How it works

- Static front end (single `index.html`, no build step), hosted on GitHub Pages.
- Reads the Telegram Web App user for a personal greeting.
- File upload currently routes through the companion bot
  ([@echo_files_bot](https://t.me/echo_files_bot)); direct in-app upload is
  planned once Telegram Serverless access is granted.

## Run locally

Open `index.html` in any browser, or serve the folder:

```bash
python3 -m http.server
```
