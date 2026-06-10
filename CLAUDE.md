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
  - Wraps each image in a container with a toggle (+/-) button that switches between responsive (`max-height: 100%`) and full-size display
  - Injects an inline `<script>` tag to register a `keyup` listener for K (previous) and L (next) keyboard navigation

Because content scripts cannot directly access `window`-scoped variables on the page, keyboard navigation is implemented by injecting an inline `<script>` element into the DOM rather than running in the content script context itself.
