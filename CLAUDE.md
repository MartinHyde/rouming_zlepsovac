# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

"Rouming zlepšovač" is a Firefox browser extension (Manifest v2) that enhances image gallery browsing on rouming.cz and roumenovomaso.cz. It resizes images to fit the page and adds K/L keyboard navigation for previous/next images.

## Loading the Extension

No build step required. Load directly in Firefox:
1. Navigate to `about:debugging#/runtime/this-firefox`
2. Click "Load Temporary Add-on"
3. Select `manifest.json`

## Architecture

The extension is two files:

- **manifest.json** — declares permissions and injects `resize.js` as a content script on `*://*.rouming.cz/*` and `*://*.roumenovomaso.cz/*`
- **resize.js** — the entire extension logic; runs in the page context and:
  - Finds `<img>` elements whose `src` contains `.cz/upload`
  - Wraps each image in a container with a toggle (+/-) button that switches between constrained (`width: auto; max-height: 100%`) and full-size display
  - Injects an inline `<script>` tag that registers a `keyup` listener: K clicks `#leftImage`, L clicks `#rightImage` — both are existing navigation anchors already in the site's HTML

Keyboard navigation is done via an injected `<script>` element (rather than directly in the content script) to run in the page's JavaScript context, which is required for `.click()` on page-owned elements to trigger the site's own navigation handlers.

Note: `resize.js` contains several leftover `console.log` debug statements (lines 95–100) and a block of commented-out code (lines 101–107) that have not been cleaned up.
