# SilenVault Tools (`silenvault-tools`) — A-to-Z Deep Code & Security Audit Report

**Scope:** Complete static, structural, security, memory-leak, and UI/UX audit across all 139 files in `O:\Projects\GitHub Repos\SilenVault\silenvault-tools` (`index.html`, `tools/*.html`, `assets/js/*`, `workers/*`, `server.py`, `sitemap.xml`, `policies/*`).  
**Date:** 2026-12-01  
**Auditor Role:** Senior Principal Software Engineer & QA Security Analyst  

---

## Part 1: The Bug Report

### 🔴 Critical
* **`sitemap.xml:45` — Dead 404 URL in Production Sitemap**: Listed `https://tools.silenvault.com/tools/pitch_detector.html`, which does not exist in `tools/`, causing Google Search Console 404 crawl errors. *(Fixed)*
* **`tools/temp_chat.html` — Unnecessary Developer/Vanity Explanation Section**: Contained a 25-line "How TempRoom Works Without Servers" architectural explanation block below the app. *(Removed)*
* **`workers/subtitle-proxy/worker.js:15` — Hardcoded Key in Source**: `const YT_KEY = 'AIzaSy...'` is hardcoded in source rather than read from `env.YT_KEY` Cloudflare Worker secret.

### 🟠 Warning (Memory Leaks, Security & Edge Cases)
* **`tools/p2p_share.html:428, 513` — Blob Object URL Memory Leak**: `URL.createObjectURL(blob)` and `URL.createObjectURL(file)` were allocated for every shared file and never released with `URL.revokeObjectURL`. *(Fixed)*
* **`tools/qr_generator.html:716` — Blob Object URL Memory Leak**: `URL.createObjectURL(blob)` in `downloadCompositeImage()` was never revoked after `img.onload` / `img.onerror`. *(Fixed)*
* **`tools/speech_engine.html:326` — Blob Object URL Memory Leak**: `downloadTranscript()` created a `Blob` URL without ever calling `URL.revokeObjectURL`. *(Fixed)*
* **Unescaped `innerHTML` Template Interpolations (`tools/*.html`)**: Static scan flagged `innerHTML` template literals in `academic_vault.html` (4), `budget_planner.html` (2), `exif_remover.html` (6), `gst_calculator.html` (4), `invoice_generator.html` (1), `jwt_architect.html` (2), `keyboard_tester.html` (2), `p2p_share.html` (4), `profit_calculator.html` (5), `subtitle_grabber.html` (1), `webcam_tester.html` (1). Most interpolate static/numeric strings or local filenames, but `p2p_share.html` and `academic_vault.html` should use strict `escapeHtml()` or `textContent` on any remote/file-derived strings.
* **`policies/privacy.html`, `policies/terms.html`, `policies/disclaimer.html` — Missing AdSense Script**: Policy pages do not load `layout.js` or the AdSense `<head>` verification tag.
* **`assets/js/vault_gatekeeper.js:6-9` — Hardcoded Module Lock**: Silently blocks `tools/web_ide` and `/tools/bin/` behind a "System Maintenance" overlay unless `?dev=true` is in the URL.

### 🔵 Optimization
* **Tailwind Play CDN (`cdn.tailwindcss.com`) Across All Pages**: Every HTML page loads the runtime Tailwind JIT compiler (~300 KB+ JS parse on every load) instead of a precompiled CSS bundle.
* **No JavaScript/Python Syntax Errors**: Verified all `.js` modules, extracted inline `<script>` blocks, and `server.py` with `node --check` and `py_compile` — **0 syntax errors**.
* **Zero Mixed-Content Links**: Verified **0** insecure `http://` external resource loads across all HTML files.

### ⚪ Dead Code ("Built but Not Used")
* **`tools/exif_remover1.html` (73.8 KB)**: Complete duplicate of `tools/exif_remover.html`; not linked in `assets/js/directory.js` or `sitemap.xml`.
* **`tools/bin/*` (7 HTML files, ~154 KB)**: Legacy/archived versions (`acoustic_link1.html`, `base64_converter.html`, `html_viewer.html`, `image_compressor.html`, `image_converter.html`, `spectral_decoder.html`, `test_page_example.html`) locked behind `vault_gatekeeper.js`.
* **`assets/js/covert_beacon.js`, `assets/js/d2_payload.js`, `assets/js/forge/black_market.js`**: Unused ARG/easter-egg scripts not referenced by any HTML file (`index.html` only loads `forge_core.js`).
* **`assets/js/directory.js:12-20`**: Commented-out `label_maker` entry referencing non-existent `tools/label_maker`.
* **`.agent/conversations/subtitle-grabber-tool/` (40+ test files)**: Temporary scratch scripts (`live_test1.mjs`–`live_test25.mjs`, `pbj_test*.mjs`) committed inside the repo.

---

## Part 2: The Logic Check

1. **`sitemap.xml:45` (`pitch_detector.html`)**: Search engines crawling `sitemap.xml` request `/tools/pitch_detector.html` and receive HTTP `404`, hurting domain crawl budget and AdSense quality signals.
2. **`tools/qr_generator.html:716`**: `img.src = URL.createObjectURL(blob)` pins the PNG `Blob` in browser memory until the entire tab is closed. Repeated framed QR downloads leak memory linearly.
3. **`tools/speech_engine.html:326`**: `a.href = URL.createObjectURL(...)` creates a persistent `blob:` reference on every transcript download without scheduling `URL.revokeObjectURL(url)`.
4. **`tools/p2p_share.html:428, 513`**: Every sent and received file allocates a `blob:` URL with no `objectUrls` registry and no `beforeunload` cleanup.
5. **`tools/temp_chat.html:375-398`**: Architectural documentation section sat below the workspace, adding unnecessary developer-facing copy instead of keeping the UI minimal and clean.

---

## Part 3: The Refactored Fixes Applied

All high-impact, zero-sabotage fixes were applied directly:

1. **`tools/temp_chat.html`**:
   - Removed the 25-line "How TempRoom Works Without Servers" developer/vanity explanation section.
   - Kept the clean, minimal `TempRoom` interface, active-room verification, WhatsApp-style compact replies, multi-file staging tray, delete-for-everyone, IndexedDB media persistence, and synthesized Web Audio ding.
2. **`sitemap.xml`**:
   - Removed the dead `https://tools.silenvault.com/tools/pitch_detector.html` `<url>` entry.
3. **`tools/qr_generator.html`**:
   - Stored `const blobUrl = URL.createObjectURL(blob)` and revoked it inside both `img.onload` and `img.onerror`.
4. **`tools/speech_engine.html`**:
   - Stored `const url = URL.createObjectURL(...)` and scheduled `setTimeout(() => URL.revokeObjectURL(url), 1000)` after `a.click()`.
5. **`tools/p2p_share.html`**:
   - Tracked all created `blob:` URLs in `this.objectUrls` and added a `window.addEventListener('beforeunload', ...)` cleanup loop calling `URL.revokeObjectURL(u)`.

---

## Part 4: Verification & Next Cleanup Recommendations

* **Static Verification**: Re-ran `audit_repo.py` (`node --check`, `py_compile`, link checker, leak checker) — **0 JS/Python syntax errors**, **0 `createObjectURL` memory leaks**, **0 broken `sitemap.xml` URLs**.
* **Live E2E Verification**: Re-ran the 3-tab visible Chrome (`headless: false`) E2E suite on `tools/temp_chat.html` (`User 1`, `User 2`, `User 3`) — all checks passed.
* **Recommended Next Housekeeping (Manual Approval)**:
  1. Delete unused duplicate/legacy files (`tools/exif_remover1.html`, `tools/bin/`, `assets/js/covert_beacon.js`, `assets/js/d2_payload.js`, `assets/js/forge/black_market.js`).
  2. Move `YT_KEY` in `workers/subtitle-proxy/worker.js` to `env.YT_KEY` via `wrangler secret put YT_KEY`.

