# Technical Architecture & Maintenance Guide: `files-v2.html`

## 1. Overview & Architecture
`files-v2.html` (designed to be deployed as `files.html` on GitHub Pages) is a zero-dependency, single-file static directory viewer built for administrative management of a public GitHub Pages repository.

### Key Architectural Principles
* **100% Client-Side Execution:** Runs purely in the browser using vanilla HTML5, CSS3, and ES6+ JavaScript—no Jekyll build steps, Node.js bundlers, or external CDNs required.
* **Privacy-First & Stateless:** Uses zero cookies, `localStorage`, or `sessionStorage`, avoiding client-side storage consent requirements while dynamically syncing with the user's OS/browser color scheme.
* **Rate-Limit Optimized:** Executes exactly **2 parallel GitHub REST API calls** per page load (supporting ~30 refreshes per hour under GitHub's unauthenticated 60 requests/hour/IP limit).

---

## 2. File Structure Breakdown

`files-v2.html` is organized into three logical layers within a single file:

| Section | Lines (Approx.) | Responsibility |
| :--- | :--- | :--- |
| **1. `<head>` & CSS Variables** | `1–245` | Responsive layout, light/dark theme tokens, multicolor badge styling, and print/mobile breakpoints. |
| **2. HTML Semantic Shell** | `246–285` | Header (title, subtitle, search input, theme toggle), toolbar (sort & expand/collapse controls), directory mount point, and footer. |
| **3. JavaScript Engine** | `286–605` | Theme controller, blacklist filter engine, badge color generator, GitHub API client, sorting/grouping logic, and DOM renderer. |

---

## 3. CSS & Styling Layer (`<style>`)

### 3.1 Theme Token System (`:root` & `[data-theme="dark"]`)
All colors are controlled via CSS custom properties defined on `:root` (Light Mode) and overridden when `data-theme="dark"` is set on the `<html>` element:
* **Surface & Text Tokens:** `--bg`, `--card`, `--border`, `--text`, `--muted`, `--accent`, `--hover`.
* **Action Button Tokens:** `--btn-bg`, `--btn-hover`, `--success` (used for the green `"Copied!"` feedback state).
* **Metadata Badge Tokens:**
  * Size badge: `--size-bg`, `--size-text`, `--size-border` (sky-blue palette).
  * Date badge: `--date-bg`, `--date-text`, `--date-border` (soft purple palette).

### 3.2 File Row & Selectable Text Layout
* **`.file-name`:** Styled in `--accent` blue (`font-weight: 600`) with `user-select: text` and `cursor: text`. Unlike standard anchor links, clicking or dragging across a filename allows native text selection without triggering navigation.
* **`.actions`:** Flex container holding the **Copy** `<button>` and **Open** `<a>` button (`target="_blank" rel="noopener noreferrer"`).
* **Responsive Breakpoint (`@media (max-width: 600px)`):** Stacks file details above action buttons and switches the toolbar to full-width mobile controls.

---

## 4. HTML Document Structure (`<body>`)

1. **`<header>`:**
   * `.title-group`: Contains `<h1>📁 Available Files</h1>` and `<p class="subtitle">...</p>`.
   * `.header-controls`: Contains `#search` (`<input type="search">`) and `#theme-toggle` (icon-only theme switcher).
2. **`.toolbar`:**
   * `#sort-select`: Dropdown supporting `name-asc`, `name-desc`, `type-asc`, and `size-desc`.
   * `#expand-all` & `#collapse-all`: Buttons toggling the `open` attribute across all `<details>` folder accordions.
3. **`<div id="directory">`:** Dynamic mount container where folder accordions (`<details>`) and file lists (`<ul><li>`) are injected.
4. **`<footer>`:**
   * `#footer-stats`: Displays live filtered vs. total public file counts.
   * `#repo-link`: Automatically populated anchor pointing to the source repository on `github.com`.

---

## 5. JavaScript Modules (`<script>`)

### Module 0: State & Stateless Theme Management
* **Global State:** Initializes `allFiles = []`, `repoLastUpdated = null`, and `isCollapsedAll = false` at the top of the script to prevent Temporal Dead Zone (`ReferenceError`) issues.
* **`applyTheme(theme)`:** Sets `data-theme` on `document.documentElement`, swaps the toggle icon (`🌙` vs. `☀️`), and re-renders file badges so HSL lightness/alpha values adapt immediately.
* **OS Theme Sync:** Uses `window.matchMedia('(prefers-color-scheme: dark)')` on load and listens for live OS theme changes unless `manualThemeOverride` is set to `true` by clicking the toggle button.

### Module 1 & 2: Three-Tier Blacklist Configuration & Filter (`BLACKLIST` & `isBlacklisted()`)
Every file path returned by the GitHub Git Tree API is evaluated by `isBlacklisted(fullPath)` before entering `allFiles`:
1. **Hidden Dotfiles:** Any path starting with `.` (e.g., `.github/`, `.gitignore`, `.vs/`) is automatically excluded.
2. **Folder Blacklist (`BLACKLIST.folders`):**
   * `"/(Root)"` or `"/"` excludes files residing directly in the repository root while keeping subfolders visible.
   * Folder paths (e.g., `"whitepapers/wp1/v1"`) exclude the specified folder and all nested subdirectories (`folderPath === clean || folderPath.startsWith(clean + '/')`).
3. **Exact Filename Blacklist (`BLACKLIST.files`):** Case-insensitive match against the base filename (used to hide `files.html`, `404.html`, `index.html`, `robots.txt`, draft versions, etc.).
4. **Wildcard Extension Blacklist (`BLACKLIST.wildcards`):** Case-insensitive suffix matching for patterns starting with `*` (e.g., `"*.txt"`, `"*.exe"`).

### Module 3: Formatting & Multicolor Badge Engine
* **`formatBytes(bytes)`:** Converts raw byte counts into human-readable units (`B`, `KB`, `MB`, `GB`).
* **`getExtension(fileName)`:** Extracts the uppercase extension after the final `.` (or falls back to `'FILE'`).
* **`TYPE_COLOR_MAP` & `getTypeBadgeStyle(ext)`:**
  * Maps common extensions (`PDF`, `DOCX`, `XLSX`, `HTML`, `PNG`, `ZIP`, etc.) to curated HSL hues.
  * Generates a deterministic hue (`Math.abs(hash) % 360`) for any unrecognized extension.
  * Dynamically computes light-mode (`94%` lightness background, `30%` lightness text) or dark-mode (`22%` alpha background, `76%` lightness text) inline styles.

### Module 4: GitHub API Client & DOM Renderer (`loadDirectory()` & `renderFiles()`)
* **Dynamic Owner/Repo Detection:**
  * Extracts `owner` from `window.location.hostname.split('.')[0]`.
  * Extracts `repo` from the first URL path segment (or defaults to `${owner}.github.io` for user/organization root sites).
  * Constructs hostnames dynamically (`['api', 'github', 'com'].join('.')`) to prevent URL rewriting issues.
* **Parallel Data Fetch (`Promise.all`):**
  1. `GET /repos/{owner}/{repo}/git/trees/HEAD?recursive=1`: Fetches the entire repository tree and byte sizes in one request.
  2. `GET /repos/{owner}/{repo}/commits?per_page=1`: Fetches the latest commit timestamp for the repository.
* **Rate-Limit Handling:** On HTTP `403`, reads the `x-ratelimit-reset` response header and converts the Unix timestamp into a readable local reset time.
* **Grouping & Rendering (`renderFiles()`):**
  * Filters `allFiles` against `#search` input.
  * Groups items by parent folder, sorting `/ (Root)` first followed by alphabetical folder names.
  * Sorts files within each folder according to `#sort-select`.
  * Builds DOM nodes safely using `document.createElement` and `textContent` (preventing HTML injection from special characters in filenames).

---

## 6. Routine Maintenance & Customization Cheatsheet

| Task | Where to Edit | How to Update |
| :--- | :--- | :--- |
| **Change Page Title / Subtitle** | `<title>`, `<h1>`, `.subtitle` | Edit the text inside `<header>` (lines ~248–252). |
| **Hide or Unhide a Folder** | `BLACKLIST.folders` | Add or remove relative folder paths without leading/trailing slashes (e.g., `"archive/2025"`). Remove `"/(Root)"` to show root files. |
| **Hide Specific Files** | `BLACKLIST.files` | Add lowercase filenames (e.g., `"draft.pdf"`). |
| **Block New File Extensions** | `BLACKLIST.wildcards` | Add `"*.ext"` patterns (e.g., `"*.log"`, `"*.tmp"`). |
| **Customize Extension Colors** | `TYPE_COLOR_MAP` | Add or modify `EXT: { hue: 0–360 }` entries (e.g., `SQL: { hue: 195 }`). |
| **Copy Relative Path Instead of Full URL** | `copyBtn` click listener | Replace `navigator.clipboard.writeText(fullUrl)` with `navigator.clipboard.writeText(item.fullPath)`. |
| **Custom Domain Deployment** | `owner` & `repo` constants | If hosting on a custom domain instead of `*.github.io`, hardcode `const owner = 'ThiruFactory';` and `const repo = 'publications';`. |
