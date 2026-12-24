# Changelog

## [1.6.7] - 2026-12-24

> The personalization release: pick your own Western and CJK fonts for editor and preview; the sidebar gets a makeover — four layout presets in one click, folders can wear custom icons, colors, and covers, batch-applied to whole folder trees with an undo safety net; the visual system gets a full polish.

### ✨ Features

- **Custom Fonts with CJK Pairing** — Settings → Editor → Typography now offers separate Western and Chinese font fields for both editor and preview: pair a monospace Latin face with your favorite Chinese serif and mixed-script writing finally looks right. Fonts are referenced from your system — nothing to download.
- **Sidebar Appearance & Layout Presets** — A new "Sidebar look" panel in the file-tree toolbar: four layout presets (Editorial / Library / Gallery / Quiet) switch the sidebar's character in one click; density, counters, and sorting are yours to fine-tune, and layouts can be exported for friends to apply instantly.
- **Folder Icons & Colors** — Right-click any folder to change its icon: 113 curated line icons (searchable, with smart filename-based suggestions), 64 emojis, or import your own SVG artwork; ten folder colors round it out, and recently used icons stay within reach.
- **Batch-Apply to Subfolders** — Choose "Include all subfolders" when changing an icon and the whole folder tree adopts the style at once — no more clicking through dozens of folders; undo is available for 8 seconds after applying.
- **Card Covers** — In card view, folders automatically receive one of twelve hand-drawn paper-texture covers — the same folder name always gets the same cover; "Document covers" and "Folder covers" toggle independently, and you can always pick one manually.
- **Personalization Travels with You** — Icons, colors, covers, and layouts sync across devices and ride along in backup archives; export your whole icon set as a pack to share with other vaults or friends.
- **Theme Visual Upgrade** — A system-wide visual polish: controls, focus rings, radii, and layering are more consistent, and neutral themes no longer tint controls.
- **Attachment Manager Entry** — A direct "Attachment Manager" entry now lives in Settings → Attachment Storage: the feature always existed — now you can actually find it.

### 🐛 Fixes

- **Incomplete Theme at Startup** — Fixed accent-colored controls appearing washed out or nearly invisible at startup (they only recovered after switching themes once); the full theme now applies from the start.
- **More Reliable Background Tasks** — Fixed background tasks such as automatic sync being throttled to a halt by the system while the window sits in the tray; also fixed silent startup resetting background-running configuration.

---

## [1.6.6] - 2026-12-03

> The stability-and-polish release: a full upgrade of the underlying runtime means fewer unexpected quits; search is faster and startup lighter. Wide tables can now wrap or scroll to your preference, documents can open in separate windows for side-by-side writing, and AI assistants can be connected to each vault individually.

### ✨ Features

- **Three Table Layout Modes** — Wide tables no longer have to scroll horizontally: choose "always wrap" (every table fits on screen) or "column-count threshold" (narrow tables wrap, wide ones scroll) under Settings → Editor → Display → Table Layout. Each table adapts independently, and switching takes effect instantly.
- **Open in New Window** — Right-click a file in the tree or its tab to open it in a separate window for side-by-side reference; vault files show a "switch to main window" entry, and unsaved changes are saved automatically first — nothing gets lost.
- **Per-Vault AI Connections (MCP)** — When connecting AI assistants like Claude to your vaults, generate credentials and configs for each vault separately — no more switching back and forth; multiple configs pasted into one client no longer overwrite each other.
- **Command Palette Improvements** — `Ctrl+Shift+P` now shows "Recent Documents" at the top for quick jumping, and matched characters are highlighted.

### 🐛 Fixes

- **Slow Search in Large Vaults** — Fixed searches stalling for over ten seconds in large vaults; search is noticeably faster.
- **Duplicate Scanning at Startup** — Fixed the vault being scanned again shortly after launch; startup is lighter.
- **Table Settings Required Reopening** — Fixed table layout changes only applying after closing and reopening the document; they now take effect instantly.
- **Invisible Code Block Selection** — Fixed selected text being nearly invisible on dark code blocks (#121).
- **macOS Trackpad Accidental Drags** — Fixed light trackpad touches triggering accidental drags on macOS (#121).
- **AI Chat Tables Wrapping Early** — Fixed tables in AI chat and snapshot previews still wrapping prematurely on wide screens.

---

## [1.6.5] - 2026-11-17

> The multi-document workspace release: document tabs arrive — open several documents side by side; single-click opens a lightweight preview tab that promotes to a permanent tab on edit, double-click, pin, drag, or Ctrl+Alt+Enter. The backlinks panel gains an "Unlinked Mentions" view that converts bare name-drops into `[[wikilinks]]` in one click; Lite quick-view mode can now export documents; search learns `path:`/`tag:`/`-negation` operators, and the outline drags whole sections.

### ✨ Features

- **Document Tabs** — Open several documents at once: single-click opens a lightweight preview tab that stays out of the way; editing, double-clicking the tab, pinning, dragging, or `Ctrl+Alt+Enter` (customizable) promotes it to a permanent tab. Pin tabs, close tabs to the right, reopen closed tabs, arrow-key navigation, and an overflow list are all included; preview tabs can be turned off entirely under Settings → Tabs.
- **Unlinked Mentions** — A new "Mentions" tab in the backlinks panel finds places in the vault that name the current document without linking to it — convert them to `[[wikilinks]]` per line or all at once.
- **Lite Mode Export** — The quick-look window for external files gains an export entry: use the title-bar icon or shortcut to export as HTML / PDF / DOCX. Switching back to the main window preserves your scroll position, and the window title now shows the document name.
- **Search Operators** — Global search accepts `path:folder`, `tag:tag`, and `-exclusion` filters, with inline autocomplete suggesting real folders and tags from your vault.
- **Outline Drag-Reorder** — Drag a heading between its siblings in the outline panel and the whole section (heading + body + subsections) moves with it — restructuring without cut and paste.

### 🐛 Fixes

- **Background Errors When Opening HTML Files** — Fixed continuous error logging when opening HTML and other non-Markdown files in the editor.
- **macOS Cold-Launch via File Association** — Fixed cases where double-clicking a .md file to launch the app on macOS failed to open it correctly.
- **Excalidraw Rendering Error** — Fixed a rendering exception affecting Excalidraw diagrams in some scenarios.
- **Premature Table Cell Wrapping** — Fixed table cells wrapping early despite ample horizontal space: the cell width cap now scales with the visible container width instead of a fixed value (#119).
- **Occasional Silent Exit** — Updated the underlying window-runtime libraries, mitigating rare cases where the app could exit after the window was hidden to the tray.

---

## [1.6.4] - 2026-11-10

> The knowledge-management release: wikilinks go block-level — reference an exact paragraph and embed it verbatim in another note; hover cards and anchor-grouped backlinks make the note network genuinely usable. A task kanban, file-tree sorting, and a status-bar outline indicator join in; AI gains automatic context triage and truncation continuation, and the macOS CJK input overlap is fixed.

### ✨ Features

- **Block-Level Wikilinks** — Links can now target paragraphs: `[[note#Heading]]` references a section, `[[note#^blockId]]` an exact block; typing `[[` lists linkable headings and blocks. Ctrl/Cmd-hover previews the target without jumping.
- **Transclusion** — `![[note#^blockId]]` embeds a block, a whole section, or an entire document inline; embeds stay in sync with the source.
- **Anchor-Grouped Backlinks** — The backlinks panel can group by anchor: every place citing the same paragraph clusters together, one click to the source line.
- **Wikilink Export Presentation** — When exporting to DOCX / PDF / HTML, `[[wikilinks]]` offer three presentations: styled text, end-of-document footnotes (real page-bottom footnotes in DOCX), or an appendix section that collects cited content — whole-document links can be collected as excerpts or in full; `![[embeds]]` expand to their real content in exports, and `^block-id` markers never leak into published output.
- **Lite Preview Wikilinks** — Quick-look mode renders `[[wikilinks]]` and block anchors as well.
- **Task Kanban** — Task lists render as a three-column board; drag cards to update state, written back to the source markdown. Cancelled column toggleable, done column auto-truncated.
- **File-Tree Sorting** — A toolbar sort button offers name / modified time × ascending / descending (folders always first); the card view follows the same order. Recently modified files float to the top — no more scrolling.
- **Section Breadcrumb** — The status bar shows the current heading path (e.g. `Overview › Install › Quick Start`) so you always know where you are in long documents.
- **Copy Wikilink** — The context menu gains “Copy Wikilink”, copying a ready `[[NoteName]]` reference.
- **AI for Long Documents** — When input exceeds the model window, referenced notes are shed before truncating your text; cut-off replies automatically continue; reasoning text from more providers no longer leaks into the document.

### ♻️ Improvements

- **Accessibility** — All dropdown menus support arrow-key cycling, Esc-to-close with focus return, and keyboard opening; the current selection is announced correctly to screen readers.
- **Indent Guides** — Every ancestor level now draws a guide line, making deep folder nesting readable at a glance.
- **Compact Export Dialog** — Mode pickers are now segmented controls with a contextual one-line description.

### 🐛 Fixes

- **macOS CJK Input Overlap** — Fixed garbled, overlapping wrapped lines when typing Chinese on macOS (#115).
- **Splash Version Number** — Fixed the version number occasionally missing on the splash screen.

---

## [1.6.3] - 2026-10-28

> A stability-focused release: fixes the "instant crash when opening a vault" issue affecting some users since v1.6.1, and ships built-in crash self-diagnostics — should a low-level crash ever happen again, a ready-to-share report pops up automatically. **Recommended update for all 1.6.1 / 1.6.2 users.**

### 🐛 Fixes

- **Vault Crashes on Open** — Fixed an issue where certain vaults quit instantly during startup or vault switching. When a document contained a link on a CJK / emoji line longer than 200 characters, building the backlink index hit a low-level error that terminated the whole app. Such vaults now open and index normally.
- **Corrupt Index Causing Repeat Crashes** — If a vault's index cache was corrupted or a previous initialization was interrupted, every launch used to crash again. The app now quarantines the suspicious index and rebuilds it automatically — the index is a derived cache, so no notes are ever lost — breaking the "bad vault → crash loop".

### ♻️ Improvements

- **Automatic Crash Reports** — If a low-level crash ever happens again, a diagnostic report is generated and opened in your text editor automatically; copy its contents to report the issue, no log-hunting required.
- **Broader Error Logging** — Uncaught interface errors are now written to the application log as well, and startup / scan steps leave milestone entries that pinpoint where a problem occurred.

---

## [1.6.2] - 2026-10-27

> A smarter AI core: 2026-era models are recognized automatically, and reasoning models now stream their thinking process in a collapsible view; Groq, MiniMax, and OpenCode Go join the built-in provider list alongside custom request headers; the inline-AI preview gets a thorough polish — plus fixes for Mermaid export and Linux / macOS startup issues.

### ✨ Features

- **New Models, Plug and Play** — GPT-5/6, Claude 4/5, Gemini 4, DeepSeek V4/R1, Qwen3.x, Kimi, GLM-5, Grok 4, MiniMax M2 and other next-gen models are recognized automatically — context length, vision input, and reasoning capability included. No manual configuration needed.
- **Watch the Thinking** — Reasoning models like DeepSeek R1 and the o-series now show a collapsible "thinking" stream while composing, outlining, or refining; reasoning never leaks into your document.
- **More Providers** — Groq, MiniMax, and OpenCode Go are built in; each provider supports custom request headers for API gateways, with credential-grade encrypted storage.
- **Inline-AI Preview Upgraded** — The result card flips above the cursor when space below runs out, pins to the editor edge instead of vanishing on scroll, marks the source range with a theme-aware highlight, and keeps partial output when you cancel mid-stream.
- **Per-Block Line Wrap** — Beyond the global default, each code block gets a toolbar toggle for wrap / no-wrap — without touching the document source.

### ♻️ Improvements

- **Smarter Reasoning Requests** — Unsupported sampling parameters are stripped automatically and output budget is reserved for thinking, eliminating "thought itself out of words" empty replies; connectivity checks use low reasoning effort for faster feedback.
- **Large-Document Guard** — When input exceeds the model's context, the output budget shrinks automatically; if it still won't fit you get a readable message instead of a cryptic error.
- **No More Thinking Timeouts** — The streaming idle limit is relaxed to accommodate long reasoning phases.

### 🐛 Fixes

- **Empty Replies from Reasoning Models** — Fixed thinking tokens exhausting the output budget and returning an empty response.
- **Outline Generation Appearing Frozen** — Reasoning models left the outline dialog blank for tens of seconds; progress now streams in real time like Compose.
- **Mermaid Export** — Fixed text drift in exported PNGs and extra-wide diagrams clipped by page width; preview and export now share one rendering pipeline.
- **Linux Won't Launch** — AppImage no longer crashes on distributions missing system-tray libraries; it degrades gracefully to a tray-less mode.
- **macOS Black Space After Closing Fullscreen** — Closing a fullscreen window no longer leaves a black desktop space behind.
- **Occasional Startup Stall** — Tray initialization can no longer block and stall the whole startup sequence.

---

## [1.6.1] - 2026-10-16

> WebDAV sync arrives: sync your vault to WebDAV services like Nutstore or NextCloud, with sync-plan preview and interval auto-sync — alongside auto link-renaming sync and Excalidraw external-file embeds.

### ✨ Features

- **WebDAV Sync** — Besides Git, you can now sync your vault to WebDAV-compatible services such as Nutstore and NextCloud. Enter the server address and account to enable it, and saving auto-syncs. Review the sync plan (which files will be uploaded / downloaded / deleted) before running it, or set a fixed interval (5 minutes by default) for automatic syncing. Adds, edits, and deletions propagate both ways across devices.
- **Conflict Protection** — When the same file is edited on both ends, neither side is overwritten: the remote version is saved as a copy (`filename (conflicted copy YYYY-MM-DD).ext`) and appears under "Pending Copies" for you to pick which to keep — nothing is lost.
- **Reliable on Flaky Networks** — Sync automatically retries with backoff on network drops, timeouts, or server-side rate-limiting (up to 8s, 4 attempts), honoring the server's suggested retry delay. Deterministic errors such as auth failures are not retried. A single failed item doesn't block the rest, and retries never create duplicates.
- **Sync Activity Log & Multi-Device Overview** — Review the upload / download / conflict details of every sync run; "Multi-Device Sync Status" shows each device's platform and last sync time at a glance.
- **Plain-HTTP Interception on Public Networks** — Plaintext `http://` sync endpoints on public networks are blocked by default to prevent credential leaks; LAN / self-hosted / Tailscale environments are automatically exempted, with an explicit opt-out switch.
- **Auto Link-Renaming Sync** — Rename or move a file / folder and MarKing updates every `[[wikilink]]` across the vault automatically (aliases, block / heading refs, embeds, image links, and directory-prefix paths). Preview the change list before applying, undo any time, and pick auto / manual / preview preference — code samples are left untouched.
- **Excalidraw External-File Embed** — Save a canvas as a standalone `.excalidraw` file and embed it with the Obsidian-compatible `![[file.excalidraw]]` syntax (coexists with the inline base64 mode) — ideal for large canvases and reusing the same canvas across documents.

### ♻️ Improvements

- **Sync Channel Selection** — Choose Git or WebDAV as your sync channel in settings; each channel is configured independently.
- **Faster File-List Summaries** — The second line of the file list now uses a derived excerpt cache: plain-text summaries are extracted instantly on scan / save (markup and code blocks stripped), so large vaults load faster.
- **Multi-Device State Merge** — Categories, favorites, tags, and templates merge entity-level over sync; concurrent edits on two devices no longer lose one side.

### 🐛 Fixes

- **Backlinks & Graph Coverage Gap** — Documents arriving via sync, created externally, or never opened previously didn't appear in backlinks or the knowledge graph; they are now indexed vault-wide, and external renames / moves update link targets accordingly.
- **Mermaid Diagrams Too Small** — Small diagrams used to render at natural size and look tiny, while extra-wide charts were shrunk until illegible with no way to zoom. Small diagrams now scale up to fill the container width (up to 2x), and extra-wide charts render at natural size with horizontal scrolling; double-click a diagram to open the fullscreen viewer, which now fits the viewport on open.
- **CJK Summary Marker Residue** — Fixed `**` markers leaking into list summaries for adjacent CJK bold text (e.g. 「文字**加粗**文字」).
- **Sync Reliability Hardening** — Self-healing missing remote directories, remote-deletion safeguards, serialized concurrent syncs, macOS / Windows filename Unicode normalization, and conflicted-copy name-deduplication.

---

## [1.6.0] - 2026-09-30

> Git sync arrives, vault config sync & local backup/restore, document compare & file history, document zoom, table editor rework, and CJK auto-spacing.

### ✨ Features

- **Git Sync** — Sync your vault to a remote repository via Git. The sidebar shows live sync status, and saving auto-commits and pushes. On conflicts, compare each file's differences and choose which version to keep — nothing is lost. Browse per-commit changes, switch branches, or pause anytime. Credentials are stored encrypted; disabling sync keeps your local history intact.
- **Vault Config Sync** — Optionally sync vault-level settings (attachment directory, folder templates). API keys and access credentials are never synced or included in backups; the local database and snapshots stay out of sync but are preserved in your backups.
- **Document Compare** — Right-click a file → "Compare Document" to view side-by-side differences against a snapshot or another document. For the file you're editing, the comparison includes unsaved changes.
- **File History** — For vaults containing a Git repository (once synced, even if sync is now off), right-click → "View File History" to browse commits, preview any previous version, and restore it with one click.
- **Document Zoom** — `Ctrl+Wheel` to zoom, `Ctrl+±` / `Ctrl+0` to adjust and reset. Click the percentage in the status bar for a slider; set a global default in Settings. Display-only — your content is never modified.
- **Table Editor Upgrade** — Visual table editing is now triggered manually instead of popping up automatically. Cells support real line breaks; the panel adapts to content width with maximize/restore and `Esc` to close.
- **CJK Auto-Spacing** — Preview automatically inserts visual spacing between CJK and Latin/digit characters for more professional typography. Wide tables wrap instead of scrolling horizontally. Optional in Settings.

### 🐛 Bug Fixes

- **Extra Spaces After Saving Tables** — Fixed the table editor padding cells with spaces and rewriting your original format on save. CJK-width alignment, escaped characters, and list-indented tables are now preserved as written.
- **Backup Restore Path Safety** — Each path inside a backup archive is now validated during restore, preventing malicious archives from writing files outside the vault.

### ♻️ Improvements

- **LiteMode Visual Unification** — Quick external file viewing now fully uses the theme color system, with better dark-mode consistency.

---

## [1.5.5] - 2026-09-09

> Shortcuts panel crash fix + find/replace paste + macOS clipboard + cross-platform print fixes.

### 🐛 Bug Fixes

- **Shortcuts Panel Crash** — Fixed a crash when clicking "Help → Shortcuts".
- **Find/Replace Panel Paste** — Fixed text being inserted into the editor body instead of the find/replace input when pressing Ctrl+V inside the panel. Also fixed the find panel tooltip being obscured by the toolbar.
- **macOS Image Paste System Dialog** — Fixed a system Paste confirmation dialog appearing when pasting screenshots on macOS.
- **Cross-Platform Print** — Fixed Ctrl+P printing the app shell instead of the document on Windows, and print being unresponsive on macOS. Unified Ctrl+P handling across platforms.

---

## [1.5.4] - 2026-09-04

> Immersive writing mode, HTML file support, comprehensive visual polish.

### ✨ Features

- **Immersive Mode** — Three levels of distraction-free writing to help you enter a flow state. Light mode hides the sidebar; Standard mode also hides toolbars; Deep mode hides everything but the editor. In Deep mode, move your mouse to the top or bottom of the screen to temporarily reveal the title bar and status bar. Press `Ctrl+Shift+Enter` to toggle, or press `Esc` twice to exit. Optional settings to link Focus Mode (typewriter + paragraph focus) and auto-fullscreen.
- **HTML File Support** — You can now open, edit, and preview HTML files directly in your vault. The editor provides HTML syntax highlighting, and the preview area safely renders web content with automatic loading of external stylesheets and relative-path assets. Drag-and-drop import and new HTML file creation are supported.
- **Export Shortcut** — Press `Ctrl+Shift+E` to quickly open the export dialog without navigating through menus.
- **Floating Layout Switcher** — The edit / split / preview layout buttons are now floating for easier access, with improved content alignment in split mode.

### 🐛 Bug Fixes

- **MCP Backlink Loss** — Fixed backlinks to a file not working after writing to it via MCP (AI clients like Claude Desktop). Broken links to newly created files are also auto-repaired.
- **MCP Windows Path** — Fixed MCP file operations failing on certain Windows path formats.
- **Single `~` False Strikethrough** — Fixed a single tilde in content being mistakenly rendered as strikethrough syntax.
- **External Images Not Loading** — Fixed images from certain hosts (e.g., WeChat) not displaying in preview due to hotlink protection.
- **Drag-Import to Wrong Folder** — Fixed files being dropped into the wrong folder when dragging into the file tree on high-resolution displays.
- **CSV Import Preview** — Improved CSV file parsing and preview rendering.
- **macOS Tray Icon** — Adapted tray icon to macOS menu bar conventions for better dark-mode appearance.
- **Shortcut Conflict** — Resolved `Ctrl+Shift+E` conflict between the sidebar Files tab and the export function.

### ♻️ Improvements

- **Visual Polish** — Removed excessive decorative effects: overly heavy image borders and shadows, gradient dividers, button scale animations, and unnecessary blurs. The interface now has a cleaner, more professional feel.
- **Dark Mode Consistency** — Significantly improved color consistency in dark mode, fixing numerous background and text color mismatches.
- **Title Bar Simplified** — Removed the brand text area from the title bar to free up space for file paths.
- **Table Hover Effect** — Table row hover now uses a theme-color highlight instead of the previous gray-white effect.
- **Editor Line Numbers** — Line number colors now automatically adapt to the selected theme.

---

## [1.5.3] - 2026-08-28

> Vault migration, interaction polish, empty-state illustrations, editor fixes.

### ✨ Features

- **Vault Migration** — Move any vault to a new location from the Vault Manager, with cross-drive support and real-time progress. Setting a "default location" guides you to create new vaults there.
- **Delete Undo** — A undo prompt appears for 8 seconds after deleting a file — one click to restore, no need to dig through the recycle bin.
- **Command Palette Memory** — The command palette remembers your recently used commands and pins them to the top for quick access.
- **Crash Page Localization** — The app crash page now displays in Chinese on Chinese systems.
- **Empty-State Illustrations** — Refined illustrations added to empty states (no results, empty folder, no tasks, no history), with theme-color responsiveness and automatic dark-mode adaptation.

### 🐛 Bug Fixes

- **Mermaid Fullscreen Zoom** — Fixed content overflow being unscrollable after zooming, large diagrams freezing the UI, zoom reset overrun, and flowchart node text not displaying.
- **Code Highlight False Match** — Fixed `==` inside code blocks being mistakenly parsed as highlight syntax, swallowing C/C++ code content.
- **Preview Checkbox** — Fixed checkboxes in preview mode not responding to uncheck actions.
- **Linux Chinese Spacing** — Fixed uneven character spacing for Chinese text on Linux.
- **Export Images Missing** — Fixed images in hidden directories not appearing in PDF/HTML exports.
- **Word Count Accuracy** — Improved word count algorithm for more accurate results.
- **Toast Duration** — Fixed error/warning toasts disappearing too quickly.
- **Windows Path Display** — Fixed mixed path separators in displayed paths.

### ♻️ Improvements

- Vault Manager interface adapted for dark mode.

---

## [1.5.2] - 2026-08-14

> Core editor capabilities gap-fill: global find & replace, heading folding, global hotkey quick capture, spell check, cursor position memory.

### ✨ Features

- **Global Find & Replace** — Ctrl+Shift+H opens the global replace panel with regex support. Snapshots are auto-created before "Replace All" for rollback.
- **Markdown Heading Folding** — H1-H6 headings can be folded/expanded. Command palette supports "fold to level N" for efficient long-document navigation.
- **Global Hotkey Quick Capture** — System-wide hotkey (Ctrl+Alt+M) summons a mini popup to capture ideas instantly, auto-saved to Inbox.
- **English Spell Check** — Misspelled words show red squiggly underlines with right-click correction suggestions. Code blocks and links are excluded.
- **Cursor Position Memory** — Switching files and back restores the cursor to its last position. Up to 50 files remembered (LRU eviction).
- **HTML Browser Preview** — Right-click an HTML file to preview it in the system default browser.

### 🐛 Bug Fixes

- **macOS Dock Icon Restore** — Fixed clicking the Dock icon not restoring the hidden window in tray mode.
- **i18n Interpolation Syntax** — Unified i18n interpolation to single-brace syntax.
- **Empty Shortcut Display** — Unbound shortcuts now show "Unbound" instead of blank.

---

## [1.5.1] - 2026-08-10

> AI writing flow polish, task priority & due dates, independent print style, context menu Inline AI, stability and accessibility fixes.

### ✨ Features

- **Task Priority & Due Dates** — Tasks support priority markers (High/Medium/Low) and due dates. Sidebar supports priority filtering, overdue highlighting, and localized date display.
- **Independent Print Style** — Print style (light/dark/follow theme) can be configured independently from the app theme, solving dark-theme ink waste when printing.
- **Context Menu Inline AI** — Right-click in the editor to access Inline AI directly — select text and invoke continue, polish, translate, or summarize.
- **AI Writing Flow Upgrade** — Unified brand visuals, shortcut hints, enhanced token usage display, improved provider onboarding, and source document annotations.
- **Multi-Platform Icon Optimization** — Improved app icon display across platforms.

### 🐛 Bug Fixes

- **Settings Not Applying After Backup Restore** — App now automatically reloads after restore; settings take effect immediately without manual restart.
- **Compose Refine Discards Edits** — Fixed user edits being discarded during refine, and edits silently lost when switching view modes.
- **Diff Split Row Alignment** — Fixed row misalignment in Diff split mode; Diff button now shows after edits.
- **AI Writing Flow Stability** — Fixed multiple race conditions, memory leaks, and unabort requests on hook unmount.
- **Light Mode Contrast** — Secondary text contrast improved to meet WCAG AA standards.
- **Update Dialog** — Added focus trap and install failure toast notification.
- **Windows Draft Save Path** — Fixed path separator concatenation error on Windows.
- **i18n & Accessibility** — Completed missing translations, improved Esc key semantics, corrected cross-platform shortcut display.

### ♻️ Improvements

- AI writing flow architecture refactor, lightweight Inline AI experience, display details benchmarked against industry-leading products.
- Unified global typography and preview spacing rules.
- Update dialog, delete confirmation dialog, and print option cards aligned with unified design system.

---

## [1.5.0] - 2026-07-31

> AI-assisted writing, MCP Server, task system, network drive performance, export fixes.

### ✨ Features

- **AI Formatting**: One-click AI optimization for document formatting and structure with per-change diff preview. Shortcut `Ctrl+Alt+F`.
- **Inline AI**: Select text to invoke AI for continuation, polishing, translation, or summarization with real-time streaming output.
- **AI Writing Flow**: Select multiple notes to auto-generate a combined article (Compose), or extract outlines from existing notes (Outline). Supports multi-round interactive editing with drafts saved to your vault.
- **AI Service Management**: 18+ built-in provider templates (OpenAI, Anthropic, DeepSeek, Tongyi Qianwen, Zhipu, Moonshot, etc.), API keys encrypted at rest, one-click connection verification and model list fetching, supports custom compatible APIs.
- **MCP Server**: Built-in standard protocol server — Claude Desktop, Cursor, Cline and other AI clients can directly read and write your vault: file management, full-text search, metadata operations, and task management.
- **Task System**: Automatically recognizes todo markers in documents, unified sidebar view and management, checking a task writes back to the document.
- **Daily Note Shortcut**: `Ctrl+Alt+D` to quickly create or open today's daily note. Supports custom directory and date format.
- **Base64 Image Auto-fold**: Ultra-long base64 image lines auto-fold into placeholders to keep the editor responsive.

### 🐛 Bug Fixes

- **Network Drive Freezing**: Thoroughly resolved UI freezing caused by file scanning on SMB/NFS network drives.
- **Word Export Line Break Loss**: Fixed Pandoc DOCX export dropping text and table line breaks.
- **Export Images Not Showing**: Fixed relative-path images not displaying in exported HTML/PDF.
- **App Icon Blurry**: Fixed macOS Dock icon appearing too small and Windows taskbar icon being blurry.
- **Sidebar New Button Text Wrapping**: Fixed button text wrapping at default sidebar width.

---

## [1.4.7] - 2026-07-12

> Import plugin system, file type icons, system default app for non-Markdown files, SVG image fix, tooltip binary file preview fix.

### ✨ Features

- **Import Plugin System**: New plugin-based import architecture supporting three engines — Pandoc (Word/HTML/EPUB etc.), PDF extraction, and MinerU cloud/local. New plugin settings panel (Settings → Import) for plugin status, API key configuration, and format preference auto-matching. Shortcut `Ctrl+Shift+L` to quickly open the import dialog.
- **File Type Icons**: File tree, card view, and hover tooltips now show type-specific icons — Markdown files use a dedicated note icon, while images, code, JSON, spreadsheets, archives, audio, and video each have their own icon. Colors follow the theme system.
- **System Default App for Non-Markdown Files**: Clicking non-Markdown files (PDF, HTML, Excel, images, etc.) in the file tree now opens them with the system default application.
- **Unified Markdown Extension Recognition**: Now consistently recognizes both `.md` and `.markdown` extensions, fixing issues where `.markdown` files were missed in trash restore, file duplication, and drag-drop metadata operations.

### 🐛 Bug Fixes

- **SVG Image Lightbox Cache Loading**: Fixed cached SVG images not displaying when opened in fullscreen preview.
- **Tooltip Binary File Preview Garbled Text**: Fixed Excel, PDF, and image files showing garbled text in hover tooltips by attempting to read binary content as text. Now only text-based files trigger content preview.

---

## [1.4.6] - 2026-06-28

> Attachment storage modes, migration tool, outline panel independent close, LiteMode navigation back, editor layout fix.

### ✨ Features

- **Attachment Storage Modes**: Three storage modes — centralized (`.marking/assets/`), custom directory, and same-as-doc (optional subfolder). Switch in Settings → Attachments; supports automatic Obsidian config detection.
- **Attachment Migration Tool**: Automatically prompts to migrate existing attachments when switching storage modes. Files are flattened to the target directory root, with auto-renaming for conflicts (`_1`, `_2`); only migrates attachments actually referenced in documents; automatically updates all Markdown reference paths; optional old file deletion (enabled by default, auto-retained on migration errors).
- **Outline Panel Independent Close**: The outline panel now has its own close button, allowing it to be closed independently without affecting other panels.
- **LiteMode Navigation Back**: Lightweight mode supports quick backward navigation between documents; fixed internal link resolution.

### 🐛 Bug Fixes

- **Editor layout on window resize**: Fixed editor area not responding correctly when the window is resized.

---

## [1.4.5] - 2026-06-15

> LaTeX cross-references, new card view, outline panel three-column layout, preview line-height config, Linux clipboard fix, and link navigation optimization.

### ✨ Features

- **LaTeX Cross-References**: Mark block formulas with `\label{name}` for automatic numbering; reference them with `\eqref{name}` or `\ref{name}` — click to jump to the target formula. Override auto-numbering with manual `\tag{}`; references update automatically when numbers change.
- **Card-Style File Browsing**: Brand-new card view with tree/card mode toggle; compact/standard/relaxed density options; breadcrumb navigation and quick folder jump; drag-and-drop .md files into specific folders; keyboard navigation (arrow keys/Enter/Backspace); multi-select (Shift+arrow/Ctrl+click/Ctrl+A).
- **Outline Panel Three-Column Layout**: New right-side independent panel layout mode for the outline, with draggable width and auto-saved preferences. Defaults to traditional sidebar tab mode; switch in Appearance → Outline Panel Layout.
- **Preview Line-Height Config**: New preview area line-height setting, adjustable from 1.0 to 2.2 in 0.1 steps. Available in Appearance → Typography.

### 🐛 Bug Fixes

- **Virtual keyboard covering formula**: Fixed MathLive virtual keyboard obscuring the formula editor. The editing area now moves up automatically so formulas stay visible.
- **Block formula paste format loss**: Fixed `$$...$$` multi-line formulas being downgraded to inline `$...$` when pasted.
- **Linux clipboard issues**: Fixed copy/paste not working properly on Linux by adding a cross-platform clipboard compatibility module.
- **Link navigation errors**: Fixed relative and absolute path resolution causing internal links to fail; added anchor jump support; blocked unsafe protocol links.
- **Duplicate label formulas missing numbers**: Fixed formulas with the same label not getting numbers after the first occurrence.
- **`\tag*{}` not recognized**: Fixed starred `\tag*{}` not being recognized as manual numbering.

### ⚡ Improvements

- **Virtual keyboard theme**: Keyboard background uses frosted glass effect, automatically adapting to light/dark mode.
- **Editor close cleanup**: Virtual keyboard is now automatically hidden when closing the formula editor.
- **File management optimization**: Auto-refresh document metadata on window focus; recycle bin filename decoding compatibility; fixed context menu flicker; unified path normalization and Unicode handling.
- **Lightweight mode font sync**: Preview area and editor font styles in lightweight mode now stay consistent with main window settings.

---

## [1.4.4] - 2026-06-07

> Window state persistence across sessions, Mermaid rendering upgrade, and multiple experience fixes.

### ✨ Features

- **Window state persistence**: The app now remembers your main window size, position and maximized state across sessions, restoring seamlessly on next launch with zero flicker.
- **Mermaid rendering upgrade**: Preview mode renders diagrams at native resolution for crisp text and icons; fullscreen mode adds Ctrl+scroll zoom (0.25x–4x), mouse drag panning and one-click zoom reset.

### 🐛 Bug Fixes

- **Window restore flicker**: Fixed brief flicker when restoring from tray, and full-screen flash when launching minimized-to-tray after a maximized exit.
- **Long formula truncation**: Fixed inline and block formulas being clipped in preview and export.
- **Template name conflict**: Renaming a template now warns if the new name is already taken; old files and references are cleaned up automatically after a rename.

### ⚡ Improvements

- **UI consistency**: Dialog colors and button interactions now adapt uniformly to the active theme for consistent appearance in both light and dark modes.
- **Security dependency upgrades**: Updated core dependencies, patching multiple upstream vulnerabilities.

---

## [1.4.3] - 2026-05-26

> Smart completion for math and code, responsive navigation, and a batch of polish fixes.

### ✨ Features

- **Smart math completion**: Type `\` inside `$...$` / `$$...$$` to surface common LaTeX commands — Greek letters, fractions, integrals, matrices, arrows, and more. Triggers only inside math context. Toggle in *Settings → Editor → Smart Input*.
- **Code fence language completion**: After typing ```` ``` ```` on a new line, suggest common languages (Python / TypeScript / Rust / Go / Mermaid / YAML, etc.) with shorthand expansion (`py` → `python`, `yml` → `yaml`). Toggle in *Settings → Editor → Smart Input*.
- **Responsive breadcrumb**: The path breadcrumb collapses middle segments based on available width; an overflow `…` reveals the full ancestor chain and sibling navigation via dropdown.

### ⚡ Improvements

- **File tree adds "Collapse All" and "Reveal Current File"**: Keyboard shortcuts `Alt+Shift+C` / `Alt+Shift+L`, remappable from *Settings → Keyboard Shortcuts*.
- **Math block hover toolbar simplified**: Reduced to a single "Edit" entry; preview styling follows the editor theme.

### 🐛 Bug Fixes

- **Linux .deb conflicts with system `pandoc`**: Resolved on distributions where `pandoc` is already installed (e.g. Kubuntu 24.04 / Debian).
- **Browser default context menu in the desktop app**: Suppressed in blank areas, preview panel, and other regions; custom context menus unaffected.
- **Drop overlay residual after opening a dragged `.md`**: Fixed the blue overlay not clearing once the drop completes.
- **Breadcrumb overlap and dropdown clipping on narrow windows**: Fixed path-vs-toolbar overlap and dropdowns clipped by parent containers.
- **Breadcrumb dropdown unresponsive on directories**: When a folder has no direct `.md` children, it now opens the nearest nested `.md`.

---

## [1.4.2] - 2026-05-18

> v1.4.2 is a stability and cross-platform experience release: expanded Mermaid diagram coverage, plus fixes for macOS IME input, editor interaction and Linux installation/runtime issues.

### ✨ Features

- **Expanded Mermaid diagram support**: Upgraded to Mermaid 11 and added 8 new diagram types — Architecture, Block, Wardley, Timeline, Quadrant, XY Chart, Sankey and C4. Insert them via the editor's "Diagrams" dropdown or snippet prefixes such as `mermaidarch`. The floating Mermaid assistant now correctly identifies `architecture-beta` / `C4Context` and other new code blocks and surfaces matching tools and hints.

### ⚡ Improvements

- **macOS IME (Chinese / Japanese input)**: Resolved occasional character ghosting while typing in the editor — input is now stable across compositions.
- **Editor visual polish (split mode)**: Wrapped long paragraphs no longer touch the right divider; the editor leaves a deliberate visual gutter between text and the splitter.

### 🐛 Bug Fixes

- **`/` and `?` are usable inside the editor again**: These keys were previously intercepted by global shortcuts while typing in a document. They now only trigger shortcuts outside the editor.
- **DOCX export strips frontmatter**: Aligned with HTML / PDF export — exported documents no longer carry `tags:` / `status:` etc. at the top.
- **C4 and new Architecture diagram export**: Fixed rendering failures where `C4Context` and similar Mermaid 11 diagrams reverted to source code in PDF / DOCX / HTML exports.
- **Wide-image sizing in DOCX export**: Fixed cases where some Pandoc versions ignored percentage widths and let oversized diagrams overflow the page.

### 🐧 Linux Install & Startup

- **deb / AppImage failing to launch after install**: Corrected the deb dependency names for the modern WebKitGTK ABI; the AppImage now ships with a FUSE3-compatible runtime, so Ubuntu 22.04+ users no longer need to install `libfuse2` manually.
- **White screen / loading hang / unresponsive UI on newer distributions**: On environments such as Ubuntu 24.04 + Wayland, the AppImage now enables WebKitGTK compatibility flags out of the box.
  - The system must have `libwebkit2gtk-4.1-0` installed (default on Ubuntu 22.04+ / Fedora 38+ / Arch).

### 🛡️ Security & Maintenance

- **Core dependency upgrades**: Mermaid 11; tightened transitive dependencies including `lodash-es`; resolved several upstream CVE advisories.

---

## [1.4.1] - 2026-05-10

> v1.4.1 extends the writing toolchain (Paste as Markdown, Document Templates) and adds typography and interface density controls.

### ✨ Features

- **Paste as Markdown** (`Ctrl+Shift+V`): turn rich text from web pages, Notion or WeChat MP into clean Markdown. Recognizes 10+ common sources; if the clipboard is already Markdown, content is pasted verbatim with no double-escaping. The default `Ctrl+V` flow is untouched.
- **Document Templates**: 6 built-in templates (Blank / Diary / Meeting / Reading / Tech Doc / Weekly Report) with `{{date}}` / `{{cursor}}` and other variables; drop your own under `.marking/templates/`.
- **Typography**: new "Appearance → Typography" pane — independent font size (5 levels) and font family for editor and preview; 20+ preset fonts including **LXGW WenKai**. Exports use their own font configuration.
- **Interface Density**: "Appearance → Interface Density" — compact / standard / comfortable; the default ("standard") matches v1.4.0 visually.
- **Hide Dotfile Folders**: on by default — `.obsidian/` / `.git/` / `.vscode/` and other metadata directories are hidden when opening third-party note vaults; MarKing's internal directories stay hidden either way.

### 🔧 Polish

- Recent Edits on Vault Overview: up to 2 real-color tag chips + "+N" overflow badge per row, hover for the full list.
- Template preview "Final Output" now performs real markdown rendering plus a frontmatter chip group.

### 🐛 Bug Fixes

- Fixed "Words this week" staying at zero on first save of a newly created document.
- Fixed stats not updating and the Data Integrity Center misreporting "missing" after deleting documents.
- Fixed YAML frontmatter `null` / `boolean` / `number` fields being coerced to strings on save/read round-trip — types are now preserved end-to-end, restoring compatibility with tools like Obsidian Dataview and Notion API.

---

## [1.4.0] - 2026-05-05

> v1.4.0 introduces Web URL Import and the Vault Overview, hardens scroll-sync stability for large documents, and refines the overall Markdown writing toolchain.

### ✨ Features

#### Web URL Import

- **Save any web page directly as a Markdown note**: Open the command palette and search "Import", or right-click a folder in the file tree and choose "Import from URL to here". Paste a URL to generate the note. No browser extension required.
- **High-fidelity conversion**: Preserves code block languages, table alignment, task lists, strikethrough, highlights, super/subscripts and hard line breaks; intra-page relative links are rewritten to absolute URLs.
- **Automatic source metadata**: Title, source URL and clipping timestamp are written into frontmatter, with an `imported` tag attached; common ad-tracking parameters are stripped automatically.
- **Clipboard auto-fill**: When the import dialog opens, a valid URL on the clipboard is pre-filled into the input.
- **Clear error messages**: Login walls, restricted access, oversized pages, non-HTML content and request timeouts are each surfaced with a dedicated bilingual message.
- **Baseline security**: Requests targeting private or reserved network ranges are rejected; per-page size, per-image size and request duration are capped to keep the application stable in the face of unusual URLs.

#### Vault Overview

- **Overview panel**: A consolidated view of total notes, total words, category and tag distribution, favorites, items needing attention and recent edits — designed to give a quick read on the state of the knowledge base.
- **Folder hover stats**: Hovering any folder in the file tree reveals its file count and last-updated time.

### ⚡ Performance & Experience

- **Scroll-sync stability**: In long documents containing Mermaid diagrams, Excalidraw boards or images, the preview no longer jumps during async render; the mapping is silently refreshed once content settles.
- **Large-document scrolling**: The scroll-sync path no longer triggers extra layout passes, keeping documents with many embedded diagrams responsive.
- **Modular Markdown formatter**: The `Shift+Alt+F` formatter has been split into independently toggleable rules (trailing whitespace, collapse blank lines, full-width spaces, indentation, final newline). Code blocks, math blocks and frontmatter are protected from modification.
- **Quick Switcher ranking**: `Ctrl+P` file switching now ranks results by exact, prefix, substring matches combined with recent-use frequency for more accurate hits.

### 🐛 Bug Fixes

- **Files missing from search in large vaults**: Fixed an issue where, in vaults exceeding a certain file count, some files could not be matched by global search.
- **Search results flickering during background saves**: Fixed result-list jitter caused by background saves re-triggering search.
- **Repeated-character search highlighting**: Highlights for queries with repeated characters (e.g. `aa`) no longer skip occurrences.
- **Quick switcher dropping results**: Fixed a case where rapid consecutive keystrokes could lose partial matches.
- **Word counting**: Corrected counting at boundaries involving emoji, CJK punctuation and grapheme clusters.
- **YAML frontmatter handling**: Hardened delimiter detection, tag add/remove and strip/restore consistency.

---

## [1.3.3] - 2026-04-30

> 🚑 v1.3.3 is a stability hotfix addressing a few editor experience issues reported on v1.3.2. **All v1.3.2 features are preserved.** All v1.3.2 users are encouraged to upgrade.

### 🐛 Bug Fixes

- Fixed an occasional character-overlap issue when switching documents — editor text rendering is back to normal.
- Improved input stability for macOS IME (Chinese / Japanese / etc.) — fixed sporadic character ghosting during typing.
- Fixed text selection in the editor — selection events were registering (a highlight indicator appeared on the right scrollbar) but the selection overlay itself wasn't visible. Selection now works as expected.
- Restored document open speed — back to the fast load experience users had on v1.3.1.

### 📝 Notes

No new features in this release. v1.3.3 focuses solely on resolving the editor regressions introduced in v1.3.2. If you upgraded to v1.3.2 and ran into any of the issues above, upgrading to v1.3.3 is strongly recommended.

---

## [1.3.2] - 2026-04-28

### ✨ Features

- **Clipboard Quick Capture**: A new clipboard-capture toggle in the status bar; when enabled, a lightweight popup window appears whenever the clipboard changes. Automatically identifies the content type (Markdown / code / error logs / config files / etc.) and lets you save it as a new note in one click — without ever switching back to the main window. 
- **Document Properties Panel**: Right-click any file in the tree or use a shortcut to open a properties panel showing title, path, word count, reading time, backlinks, created/modified timestamps and more — all in a single view. The status bar offers click-to-jump access.
- **Attachment Manager Upgrade**: Scans every image, audio, video, and attachment across your Vault and groups them into "Referenced / Unreferenced / Broken references". Full toolbox: search, sort, filter, individual delete, bulk cleanup, open-in-folder, and clear stale references.
- **Tray & Status Bar Personalization**: New settings for "Tray click behavior" and "Status bar content" let you tailor quick panels to your habits.
- **Smart Copy Detection**: Copied content is now classified as Markdown / code / link / error log / etc., enabling smarter handling on the next paste.

### 🐛 Bug Fixes

- Fixed a brief "partial blank" hiccup in preview when editing 10K+ word documents; ordinary-sized notes now render in a single frame.
- Fixed F2 rename shortcut occasionally acting on items other than the currently focused one.
- Fixed PDF export failing when Microsoft Edge wasn't on the system PATH — common install locations are now auto-detected.
- Fixed Focus Mode state going inconsistent after switching between Vaults.

---

## [1.3.1] - 2026-04-25

### ✨ Features

- **Tag & Category System Overhaul**: A new Info Bar above the editor replaces the old properties dialog, paired with a popover Picker and `Alt+T` / `Alt+C` shortcuts for instant tagging. YAML frontmatter and inline `#tag` syntax now sync bi-directionally, with smart Monaco autocomplete (sorted by usage frequency).
- **Custom Shortcuts**: Every built-in shortcut can now be remapped with a single keystroke — applies and persists immediately. Shortcuts displayed in the Help Center, menus, and documentation automatically reflect your customization.
- **Auto-Start at Login**: New "Launch on system startup" toggle in Settings, with native Windows / macOS / Linux support.
- **Help Center Redesign**: Streamlined to 5 compact tabs (Feature Overview / FAQ / Shortcuts / Snippets / About), with cross-tab search and hit-count badges to find any answer in 30 seconds.
- **Refreshed App Icons**: Master icon and all platform-specific assets (Windows / macOS / Linux / Android) fully redesigned for greater clarity and craftsmanship.

### ⚡ Performance & Experience

- **Editor Scroll Sync Rewrite**: Switched to piecewise linear interpolation under the hood, eliminating Y-axis jumps, quantization jitter, and sub-pixel wobble during cross-block scrolling.
- **Theme Preload Guard**: Synchronously preloads the active theme on startup, completely eliminating cold-start theme flicker.
- **Quieter Toast Notifications**: Following the "Silent success, loud failure" principle — removed "in progress..." toasts for high-frequency operations like document formatting, and shortened success-toast duration.

### 🎨 Themes & UI

- **Light Theme Contrast Fixes**: Buttons and icons in paper-series themes (washi-paper / paper-white) no longer suffer from "white-on-white" syndrome — 10+ dialogs migrated to theme-aware adaptive colors.
- **Modernized Category/Tag Creation Dialog**: Linear-style single-row palette with live preview, replacing the heavy gradient blocks.
- **Snapshot Manager Theme Adaptation**: All hardcoded colors replaced with theme tokens, fixing visual breakage in light themes.
- **Dracula Night Theme Refresh**: Repositioned as a low-saturation black-purple professional workbench — purpose-built for long deep-work sessions.
- **Modern Brand Wordmark**: Switched from serif to a contemporary sans-serif stack (Inter / system-ui) with stable cross-platform fallbacks.

### 🐛 Bug Fixes

- Fixed app-wide i18n placeholder issue where `{{var}}` was rendered literally (e.g., `{1}`, `{name}` showing in the UI) instead of being interpolated.
- Fixed knowledge graph (global / document) still showing stale data after switching vaults.
- Fixed table cells being stretched by long URLs, which would compress short-content columns into vertical single characters.
- Fixed intermittent failures of the `?` and `F1` Help shortcuts.
- Fixed redundant double-toast notifications when formatting documents.
- Corrected 7 FAQ entries that did not match actual product behavior (DOCX templates, file import, categories vs. tags, search, snippet count, etc.).

---

## [1.3.0] - 2026-04-20

### ✨ Features

- **Bi-directional Links & Knowledge Graph**: Full `[[WikiLink]]` backlink system paired with an interactive knowledge graph featuring force-directed layout, zoom & pan, node highlighting, and focus-based navigation. Handles 10K+ nodes smoothly, with graph export (PNG/SVG), immersive fullscreen, node filtering, and link-density analysis.
- **Command Palette**: `Ctrl+Shift+P` to summon a global search-and-execute panel for all editor commands and shortcuts.
- **Quick Switcher**: `Ctrl+P` for instant fuzzy file-name search with millisecond-level navigation to any document.
- **Breadcrumb Navigation**: A real-time directory path breadcrumb above the editor, with clickable segments for quick folder traversal.
- **Focus Mode**: One-click immersive writing environment featuring Typewriter Mode (current line always centered) and Highlight Mode (dims non-active paragraphs) for distraction-free authoring.
- **Callout Blocks**: Renders `> [!NOTE]`, `> [!WARNING]` and other admonition types in real-time, compatible with both GitHub Alerts and Obsidian Callout syntax.
- **Tray Close Strategy**: On window close, presents a choice between quitting entirely or minimizing to tray, with a "Remember my choice" option for future sessions.

### 🎨 Themes & UI

- **Paper-Series Dual Themes**: Added washi-paper and sepia-yellow presets inspired by East-Asian aesthetics, with a full-scope theme audit and UI refinements.
- **Global Theme Consistency**: Vault Manager, Vault Switcher, Lightweight Mode, and more fully adapt to the active theme — no more hardcoded backgrounds.
- **macOS Compatibility**: Fixed styling issues on older Safari / WebKit versions.
- **File Tree Hover Cards**: Hover over any file to see size, modification date, word count, and more at a glance.
- **Sidebar Tree Layout**: Refined file-tree indentation and template entry placement for clearer visual hierarchy.
- **Command Palette & Switcher Styling**: Unified frosted-glass popover aesthetics and keyboard-driven navigation.
- **Splash Screen & Transition Polish**: Improved loading skeleton and fade-in transitions on first launch.
- **About Page Logo Refresh**: Updated app icon rendering on the About dialog.
- **Update Dialog Layout**: Pinned download / install actions to a fixed footer — no more scrolling past changelogs to install.

### 🐛 Bug Fixes

- Fixed macOS double-click titlebar failing to toggle fullscreen.
- Fixed text copy in the preview area not working.
- Fixed first-run tips failing to persist, causing repeated pop-ups.
- Fixed Data Integrity Center showing false alerts after importing a vault in Lightweight Mode.
- Fixed inability to select subdirectories when importing a vault in Lightweight Mode.
- Fixed file content desync between Lightweight Mode and the main editor after saving.
- Fixed horizontal rule `---` inadvertently affecting subsequent content rendering.
- Fixed drag-and-drop anomalies in the visual table editor.

---

## [1.2.1] - 2026-04-12

### ✨ Features

- **MathLive Formula Editor**: Integrated visual math formula editing with WYSIWYG support for inline and block equations, a virtual math keyboard, and offline MathML export — no manual LaTeX required.
- **Excalidraw Whiteboard**: Embed freeform hand-drawn flowcharts, architecture sketches, and diagrams directly within your documents.
- **DOCX Export v2.0**: Completely redesigned template-based export architecture with live layout preview and fine-grained typography controls for professional Word document generation.
- **Smart URL Paste**: Automatically fetches page titles when pasting URLs, instantly generating properly formatted Markdown links.
- **Preview Border Control**: Added a toggle for decorative theme borders on images and videos in the preview area.

### 🐛 Bug Fixes

- Fixed images not being correctly embedded during PDF/HTML export.
- Fixed external image links failing to render in the preview area.
- Fixed inaccurate prompts and data residue when purging missing files in the Data Integrity Center.
- Completed missing i18n text across editor components for full bilingual coverage.
- Improved state persistence and resource cleanup during application shutdown.

### 📋 Compliance

- Added `THIRD-PARTY-NOTICES.md` with a complete inventory of all third-party open-source components and their licenses.
- Bundled Pandoc GPL v2 full license text (`PANDOC-LICENSE.txt`) alongside the application binary.

---

## [1.2.0] - 2026-03-28

### ✨ Features

- **Cross-Platform Domination**: Penetrating the system boundaries! Native, flawless compatibility is now achieved for macOS (both Intel & M-series Apple Silicon) and Linux, bringing an incredibly silky and uniform experience across all major operating systems.
- **File System Overhaul**: We introduced a heavyweight native right-click floating menu in the sidebar (supporting Copy, Paste, and Cut) along with comprehensive keyboard shortcut mappings, significantly boosting your file organization efficiency.
- **Maximized UI Flexibility**: Experience the silky-smooth drag-to-resize boundary line between the File Tree and the Editing Area, complete with optimized visual drop-shadow tracking when dragging document icons.
- **Themes & Visual Polish**: Expanded our dark-mode code preview themes with ultra-high contrast options, and perfected the edge rendering on window borders across all operating systems to ensure premium rounded corners.

### 🐛 Bug Fixes

- **Giant-File Performance Meta-Shift**: We've completely rewritten the document parsing algorithm inside "Lite Mode.
- **Squashing False Alarms**: Fixed a rare bug where deleting a file would inadvertently trigger a "Missing File" warning popup.
- **Explorer Logic Enhancement**: Patched an underlying parsing flaw that prevented clicking and opening files/folders that contained "spaces" in their names.
- **Picture Preview Fix**: Resolved an edge-case visual glitch in specific dark themes where exceptionally tall images failed to zoom correctly upon clicking.

---

## [1.1.2] - 2026-03-19

### 🚀 Architecture & Core Evolution
- **Core Engine Overhaul**: Fully upgraded the underlying architecture, unlocking superior performance ceilings, noticeably faster response times, and rock-solid system stability.
- **Standalone Lite Mode**: Implemented a standalone, single-page Lite mode for unindexed external files, streamlining fast-reading scenarios. Added native "Open in File Explorer" and "Copy Absolute Path" quick actions.

### ✨ Editor & Table Experience 
- **Inline Table Toolbar**: Say goodbye to clunky floating windows and right-click menus! Text formatting, cell alignment, and row/column management are now elegantly integrated right above your cursor via an instantaneous, minimalist Inline Toolbar.
- **Preview Enhancements**: Added a toggle for custom long-screen (full-width) display in the right-hand preview panel, satisfying hardcore developers' dense-reading habits.

### 🎨 UI & Interactive Polish
- **Dialogs Remastered**: Completely redesigned the core "Delete Document" and "Move Document" confirmation panels. Injected top-layer Portal rendering, customized danger-red neumorphic highlights, and exquisite card-type drop shadows.
- **Badge Logic**: Beautifully optimized the badge calculation and visual rendering logic for the Recent and Favorite lists.
- **Visual Overhaul**: Brought glassmorphism and transition animations to the document rename input modal.

---## [1.1.1] - 2026-03-06

### 🐛 Bug Fixes

- **Editor Functions Fixed**: Resolved issues where code snippets and list features failed under certain conditions
- **Language Switching Optimized**: Fixed UI elements not updating properly after language switch
- **Image Paste Improved**: Enhanced stability of clipboard image pasting
- **Link Function Fixed**: Resolved Markdown link functionality issues

### ✨ Feature Enhancements

- **Backup System Upgraded**: Brand new backup interface and logic with flexible backup scope selection for better data security
- **File Management Enhanced**: Improved file status monitoring with smarter change detection
- **Attachment Handling Refined**: Optimized upload and drag-drop experience for images, audio, and video
- **Editing Tools Expanded**: Added multiple useful Markdown editing tools, including Mermaid diagram assistant
- **Table Editor Optimized**: Enhanced visual table editor user experience
- **Snapshot System Improved**: Optimized document snapshot storage and preview functionality

### 🎨 UI Improvements

- **Visual Polish**: Refined application border radius for a more polished look
- **Toolbar Fixed**: Resolved toolbar overlap issues when expanded
- **Update Experience**: Beautified application update notification interface

---

## [1.1.0] - 2026-02-25

### ✨ UI & Experience Upgrades

- **Compact Professional Layout**: Redesigned the editor interface with tighter typography and streamlined menus, bringing the visual experience closer to top-tier developer tools.
- **Outline View Tweaks**: Reduced the indentations in the left-hand outline tree so that longer headings are easier to read without scrolling.
- **Status Bar & Bottom Panel**: Reduced the height of the bottom region, firmly centering your visual focus on the writing area.
- **Export Dialog Revise**: Compressed the spacing inside the export options dialog for a sleeker console-like appearance and improved the visual previews before exporting.

### 🌍 Internationalization Fixes

- **Code Snippets Instant Sync**: Solved the issue where the "Code Snippets" dialog would still display Chinese text after the app language was switched to English. All 60+ built-in snippets will now **instantly switch** to the correct language without delay.

### 🐛 Bug Fixes

- **Trash Stat Calculation**: Fixed a bug where the Trash menu might display `NaN` for file counters after an empty-trash command.
- **UI Improvements**: Fixed a transient visual jitter affecting sidebar sliding animations, and resolved minor cropping issues in the theme configuration menu.

---

## [1.0.11] - 2026-02-14

### ✨ New Features

#### In-App Update System
- **Update Dialog Crash Fix**: Resolved a crash occurring under specific conditions in the update dialog.
- **Update Dialog UI Enhancement**: Improved visual and interactive experience of the update dialog.
- **Update Download Diagnostics**: Added diagnostic capabilities to help troubleshoot download issues.

### 🎨 UI & Aesthetics

#### Window Corner Radius
- **Windows 11 Rounded Corners Update**: Applied native window rounded corner styling.
- **Theme Synergy**: Corner radiuses perfectly match both light and dark themes.

#### Editor Reading Experience
- **Line Number Spacing**: Increased padding between line numbers and text content for reading clarity.
- **Prompt Displays**: Improved the layout and visual presentation of editor prompts.
- **Widescreen Code Blocks**: Optimized code block presentation layout heavily for ultra-wide monitors.

### 🐛 Bug Fixes

- **System Tray Minimize**: Fixed a bug preventing the app from minimizing directly to the system tray on Windows.
- **Simplifying Options**: Dropped an obsolete settings toggle for system tray visibility.

---

## [1.0.10] - 2026-02-11

### ✨ New Features

#### Application Boot Time Optimization
- **Splash Screen**: Added a beautiful splash screen providing clear progress feedback.
- **Progressive Loading Strategy**: Boot phased into 3 distinct parts (Critical Assets → Core Functionality → Secondary Services).
- **Performance Thresholds**: Achieved <100ms Splash render, <500ms Critical load, and <2s overall boot sequence.

### 🎨 Interface Polish

#### Monaco Code Snippet Floating Window
- **Glassmorphism Style**: Implemented `backdrop-filter: blur(16px)` on the snippet suggestion list.

---

## [1.0.8] - 2026-02-03

### 🌍 Internationalization Upgrade

- **Bilingual Interface**: Seamless translation mapping (zh-CN & en-US) injected into essentially all app areas (Editor, Modals, Settings).
- **Instant Swap**: Real-time language toggling without needing app reboots.

---

## Versioning Info

- **Major**: Architecture renovations / Breaking changes.
- **Minor**: Feature additions (backwards compatible).
- **Patch**: Bug fixes & polishing.
