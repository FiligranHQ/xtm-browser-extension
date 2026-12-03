# Changelog

All notable changes to the Filigran XTM Browser Extension will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-03

### Changed
- **First Stable Release**: Same code as 0.1.1, released as the first stable version of the extension

## [0.1.1] - 2026-12-03

### Added
- **Container Creation Failures**: When some entities fail to be created with a container, the failure is shown to the user instead of passing silently (#175)

### Fixed
- **AI Features Hidden on Enterprise Platforms**: The XTM One edition is read from `agentic_enabled` / `edition` instead of the retired `deployment_tier`, so a platform inheriting Enterprise Edition from a connected OpenCTI / OpenAEV no longer reads as Community with every AI feature hidden (#216)
- **Draft Mode for Observables**: Observables are created in the draft workspace when draft mode is enabled (#181)
- **Observable Value Filters**: Lookups use the right field key for each observable type (#176)
- **PDF Snapshot Images**: Images that need the background script to bypass CORS were missing from PDF snapshots, because the generator misread the background response (#234)

### Security
- **Untrusted HTML and URL Sinks**: Page HTML is sanitized before reaching `innerHTML`, including the fallback extractor (non-video iframes removed), and platform/page URLs are scheme-checked or opened through the tabs API (#205, #234)
- **PDF Scanner URL**: The PDF scanner only opens `http(s)`, `file:` and `blob:` URLs, checked before its tab is created (#234)
- **PDF Fallback HTML**: Article HTML is sanitized with DOMPurify before being injected during PDF generation (#200)
- **pdfjs-dist 6.x**: Upgraded `pdfjs-dist` to 6.x for GHSA-hq66-cqwq-w95j (#205)
- **DOMPurify**: Updated `dompurify` to 3.4.15 (#212)
- **CI Hardening**: Pinned third-party GitHub Actions, disabled persisted checkout credentials and generated CI platform credentials per run (#201, #205)

## [0.1.0] - 2026-06-29

### ⚠ BREAKING CHANGE
- **AI features now powered by XTM One**: AI capabilities are now centralized through XTM One instead of individual bring-your-own LLM API keys (OpenAI, Anthropic, Gemini, or custom endpoints). This unifies prompt management, model routing, and output handling server-side. All AI capabilities (description generation, scenario generation, full scenario, atomic testing, email generation, entity discovery, relationship resolution) now run through an XTM One integration. Users configure an XTM One URL and API token in the extension settings. Previous AI provider settings (`apiKey`, `model`, `customBaseUrl`) have been removed (#149)

### Changed
- **AI client simplified**: The `AIClient` is now a thin client that sends structured task payloads to `POST /api/v1/extension/execute-task` and receives structured JSON responses. Prompt management, model routing, and output parsing all move server-side to XTM One agents
- **AI settings UI**: Provider and model dropdowns replaced with XTM One URL + API token fields
- **AI error messages**: All AI-gated UI surfaces now show "AI is not configured. Configure XTM One in extension settings." when XTM One is not set up

### Removed
- `AIProvider` type, `apiKey`, `model`, `customBaseUrl`, `availableModels` from `AISettings`
- Prompt templates (`ai/prompts.ts`), JSON extraction logic (`ai/json-parser.ts`), and their tests
- LLM retry logic, prompt construction, and raw output parsing from background handlers

### Fixed
- **OpenCTI credentials**: Added `credentials: 'omit'` to OpenCTI client fetch calls
- **Error messages**: Added user-friendly 401/404 error messages to OpenCTI and OpenAEV clients

## [0.0.23] - 2026-06-25

### Fixed
- **OpenAEV CSRF 403**: Omit cookies from OpenAEV API requests to avoid CSRF 403 errors (#170)
- **DIA Browser Popup Compatibility**: Fixed browser popup compatibility issue with DIA (#132)

## [0.0.22] - 2026-03-13

### Fixed
- **Panel Stays Open on Page Interaction**: The floating panel no longer auto-closes when clicking on the webpage, allowing users to copy/paste content while keeping their place in the workflow (e.g. report creation) (#86)

### Added
- **Workflow State Persistence**: Panel workflow state (current mode, container form, scan results, platform selection) is now persisted to session storage. If the panel is explicitly closed and reopened, the in-progress workflow is automatically restored. State expires after 30 minutes and is cleared when a workflow completes

## [0.0.21] - 2026-03-07

### Added
- **Local PDF File Support**: Extension can now scan local PDF files opened via `file://` protocol when "Allow access to file URLs" is enabled in browser extension settings

### Fixed
- **AI Configuration Detection**: Fixed AI settings always showing as unconfigured in the popup due to reading the wrong property key (`aiSettings` instead of `ai`)
- **Close Button in Floating Mode**: The panel close button now properly hides the floating panel by sending `XTM_CLOSE_PANEL` to the parent content script
- **PDF Highlight Click**: Clicking a highlighted entity in the PDF scanner no longer inadvertently closes the panel (added `stopPropagation`)
- **PDF Background Click Selector**: Fixed incorrect CSS selector in the PDF scanner that prevented proper click-outside-to-close behavior
- **Theme Default Consistency**: Aligned the default theme between `storage.ts` and `settings.ts` to `'dark'`
- **Stale PDF URL in Message Handler**: Fixed `XTM_GET_PDF_CONTENT` handler using a potentially stale closure instead of the ref
- **Missing Error Handling**: Added `.catch()` to `clearHighlights` `sendMessage` call to prevent unhandled promise rejections
- **Payload Validation**: Added `Array.isArray()` check for `ADD_AI_ENTITIES_TO_PDF` payload to prevent runtime errors on malformed messages
- **useEffect Dependency**: Fixed `scanAndShowPanelRef` sync effect running on every render instead of only when dependencies change

### Changed
- **Deduplicated Entity Value Extraction**: Replaced inline entity value extraction patterns across PDF scanner components with the shared `getEntityValue()` helper
- **Redundant Code Cleanup**: Removed redundant `platformId || platformId` assignments in panel and entity views

## [0.0.20] - 2026-02-17

### Added
- **Inline Entity Editing**: Scan result entities can now be edited directly in the results list. Click the pencil icon to modify the entity name/value and type (e.g., change "Salvador" to "El Salvador" and "City" to "Country"). Includes a "Reset to default" button to revert to the originally detected values
- **Editable Selected Text**: The "Add to scan results" view now allows editing the selected text before adding it as an entity, instead of displaying it as read-only
- **Expanded Entity Type Selection**: Added "City" and "Region" to the selectable entity types for manual entity creation and inline editing
- **URL Auto-Protocol**: Platform URLs without a protocol prefix now automatically get `https://` prepended during normalization, preventing connection failures from missing protocol (#37)

### Changed
- **Resizable Description Field**: The container description text area now auto-grows with content (from 4 to 16 rows) instead of being fixed at 4 rows, making it easier to review and modify longer descriptions (#56)
- **OpenAI Model Compatibility**: The AI client now correctly handles different OpenAI model generations — legacy models (GPT-3.5, GPT-4) use `max_tokens`, modern models (GPT-4o, o-series) use `max_completion_tokens`, and reasoning models (o1, o3) skip the unsupported `temperature` parameter (#32)
- **Custom AI Provider Setup**: Custom AI provider no longer requires the model name at configuration time; validation is deferred to generation time. Test connection now properly sends the custom base URL and model for accurate endpoint validation

### Fixed
- **AI Entity Extraction on PDFs**: Fixed AI-extracted entities from PDFs not displaying or being integrated into the entity list (#31). The panel was gating entity addition on DOM highlighting success, which always fails for PDFs since text is canvas-rendered. AI entities are now directly added to the list and broadcast to the PDF scanner for canvas-based highlighting
- **URL Trailing Punctuation**: URLs and domain names no longer include trailing full stops, commas, or other sentence punctuation that was incorrectly captured from surrounding text (e.g., `https://example.com.` at the end of a sentence is now correctly detected as `https://example.com`) (#56)
- **URL Normalization**: Consolidated scattered URL normalization logic (trailing slash removal, whitespace trimming) into a shared `normalizeUrl()` utility used across platform clients, options page, setup wizard, and entity URL builder (#37)
- **Panel Scrolling**: Fixed panel content area not scrolling properly in certain views by changing overflow behavior from `hidden` to `auto`

### Dependencies
- Updated Node.js from 20 to 24 in CI/release workflows
- Updated `pdfjs-dist` to v5.4.624
- Updated `jspdf` to v4.1.0 (security fix)
- Updated `jsdom` to v28
- Updated `react` monorepo to v19.2.14
- Updated `playwright` monorepo to v1.58.2
- Updated `typescript-eslint` monorepo to v8.56.0
- Updated `globals` to v17.3.0
- Updated `@types/node` to v25.2.3
- Updated GitHub Artifact Actions

## [0.0.19] - 2026-01-23

### Added
- **New TLD Support**: Added `.me` and `.company` TLDs for domain detection, enabling detection of domains like `example[.]me` and `example[.]company` commonly seen in threat intel reports

### Fixed
- **IOC List Highlighting**: Fixed partial highlighting of defanged observables in IOC lists (e.g., on threat intel blog posts). When multiple observables exist in the same text node, all occurrences are now properly highlighted. The fix deduplicates matches by position, sorts for proper DOM traversal order, and applies highlights from end to start to prevent node reference invalidation
- **First IOC Not Highlighted**: Fixed first domain in IOC lists not being highlighted when preceded by a sentence ending with a period (e.g., "Sinkholed by MSTIC." followed by "sopatrasoftware[.]net"). The boundary checker now correctly recognizes DOM text node boundaries, so punctuation from a previous paragraph doesn't incorrectly reject the first item as being "inside an identifier"
- **PDF IOC Highlighting**: Applied same highlighting fix to PDF scanner for consistent behavior when multiple entities appear in the same text region
- **URL Path File Detection**: Fixed incorrect detection of filenames at the end of URLs (e.g., `public-index.7162a3fd.js` in `hxxps://account.proton.me/assets/static/public-index.7162a3fd.js`). Files following a `/` in a URL path are no longer detected as separate entities

## [0.0.18] - 2026-01-07

### Changed
- **Scenario Creation UX**: After clicking "Generate Scenario with AI", users are now redirected to step 2 (inject selection) instead of being stuck on step 1

### Fixed
- **Panel Mode Cancel Button**: Fixed "Cancel" button not working in Create Scenario when using panel mode
- **AI Inject Selection**: Fixed "Select using AI" button in Create Scenario not selecting any injects. The AI prompt now properly includes attack pattern IDs and available inject information for accurate matching

## [0.0.16] - 2025-12-23

### Added
- **MITRE ATT&CK Regex Detection**: Attack patterns are now also detected via regex matching for MITRE IDs (e.g., T1480, T1547.001, TA0007, S0001, G0001). Attack patterns found via regex that are not already in cache are shown as "Not found in OpenCTI" so users can quickly add them
- **Attack Pattern Creation**: Creating attack patterns in OpenCTI now automatically sets the `x_mitre_id` field when the name matches a MITRE ATT&CK ID pattern
- **Add to Scan Results Context Menu**: New right-click context menu option "Add to scan results" allows users to manually add selected text as any entity type to the scan results. A dialog prompts for entity type selection, and the entity is added as "not found" so it can be included in container creation or bulk import to OpenCTI

### Changed
- **Terminology Cleanup**: Renamed internal types from "SDO" to "OpenCTI entity types" for clarity (e.g., `SDO_SEARCH_TYPES` → `OPENCTI_ENTITY_SEARCH_TYPES`)

### Fixed
- **PDF Scanner Attack Pattern Detection**: PDF scanner now correctly detects attack patterns via regex matching (same as web page scanning)
- **Dual Detection (OpenCTI/OpenAEV)**: Fixed entities found in OpenAEV but not OpenCTI not showing dual-color highlighting. OpenAEV entities no longer incorrectly supersede observables, allowing proper mixed-state display
- **PDF Scanner Dual Detection**: PDF scanner now correctly shows dual-color (amber/green gradient) highlighting for entities not found in OpenCTI but found in OpenAEV, matching the behavior of web page scanning
- **Add to OpenCTI Navigation**: Cancel button and new "Back to..." link in the Add to OpenCTI view now correctly navigate back to scan results (if available) or home, instead of always going to home
- **Investigation Mode Scrolling**: Fixed entity list in Investigation Mode not being scrollable when many entities are found. The list now properly scrolls within the available space
- **Investigation Mode Deduplication**: Fixed duplicate entities appearing in the investigation entity list when the same entity (e.g., a CVE) appears multiple times on a page
- **Investigation Mode UI Consistency**: Updated Investigation Mode to match Scan Results styling with 50/50 search field and type filter layout, consistent Select All/Deselect All button styling, and a "Clear" button in the header to clear results and highlights
- **Scan Results Icon**: Changed Scan Results header icon to match the Scan button icon for visual consistency
- **OpenAEV Entity URLs**: Fixed "Open in OpenAEV" links for entities that don't have overview pages. Only Asset, Scenario, and Simulation have individual overview pages; all other entity types (Asset Group, Player, Team, Organization, Attack Pattern, Finding, Vulnerability) now correctly redirect to their list pages with appropriate text search filters pre-applied
- **Add to Scan Results Duplicates**: "Add to scan results" context menu now prevents adding duplicate entities (same type and value)
- **Unused Code Cleanup**: Removed unused component props and fixed ESLint/TypeScript warnings

## [0.0.15] - 2025-12-22

### Added
- **Configurable AI Settings**: New "Advanced Settings" section in Settings → Agentic AI with two configurable parameters:
  - **Max Output Tokens** (default: 10,000): Controls the maximum tokens for AI responses
  - **Max Content Length** (default: 50,000): Controls the maximum page content length sent to AI

### Fixed
- **OpenAEV Connection Test**: Fixed connection test always showing "Connected to OpenAEV" even with invalid URL or API token. The extension now properly reports connection failures
- **AI Scan All**: Fixed "Use AI to discover both entities and relations at once" option returning no findings while individual buttons worked. Increased token limit and content length for combined analysis

## [0.0.14] - 2025-12-22

### Fixed
- **Entity Overview Scrolling**: Fixed vertical scrolling not working in the right panel for entity overviews (both OpenCTI and OpenAEV). The overview content can now be scrolled vertically when it exceeds the panel height, with horizontal scrolling disabled to prevent layout issues

## [0.0.13] - 2025-12-21

### Changed
- **Code Quality**: Comprehensive codebase cleanup and maintenance release
- **Documentation**: Updated project structure documentation in README
- **Dependencies**: Updated all dependencies to latest versions

### Fixed
- **E2E Tests on CI**: Fixed Playwright e2e tests failing on GitHub Actions due to missing X server. Added `xvfb-run` to provide a virtual display for headed Chrome (required for browser extension testing)

## [0.0.12] - 2025-12-20

### Added
- **AI Relationship Discovery**: New AI-powered relationship discovery directly from scan results
- **Clear All Button**: Button to clear all highlights, results, and selections while staying on scan results view
- **New OpenCTI Entity Types**: Added support for Narrative, Channel, System, and Tool entity types
- **PDF Scanning**: Full PDF document scanning with integrated viewer. When clicking "Scan" on a PDF page, the extension opens a dedicated PDF viewer with:
  - Vertical scrolling through all pages (no page-by-page navigation)
  - Real-time entity highlighting directly on PDF content with color-coded overlays (green for found, amber for new, purple for AI-discovered)
  - Interactive highlights with selection checkboxes matching web page behavior
  - Clickable highlights that open entity overview in side panel
  - Tooltips on hover showing entity details, AI confidence, and reasons
  - Native side panel integration for scan results (same behavior as regular page scanning)
  - Toolbar with rescan, clear highlights, zoom controls, and panel toggle
  - Original PDF link to open in browser's native viewer
- **PDF Worker Embedding**: PDF.js worker is now fully embedded in the extension bundle for Chrome Web Store compliance (no external resource loading)
- **Clear Highlights for PDFs**: The "Clear highlights" action from popup, panel, and PDF viewer toolbar now properly clears PDF canvas highlights
- **AI Discovery in PDF Viewer**: AI entity discovery now works in the PDF viewer, with proper text extraction and AI highlight colors
- **OpenAEV-Only Entity Display**: Entities found only in OpenAEV (not importable to OpenCTI) now display correctly without selection checkboxes

### Changed
- **AI Buttons Styling**: Redesigned AI buttons with consistent styling and magic sparkle icons
- **Relationship Display**: Unified relationship display format with entity type icons and proper colors
- **PDF Viewer Styling**: Clean, minimal interface matching the extension's theme (dark/light mode support)
- **PDF Entity Detection**: Uses same detection engine as page scanning for consistent results across formats
- **PDF Highlight Sizing**: Highlights are now more precise, sticking closely to text boundaries to reduce overlaps
- **Disabled Actions on PDF View**: Container, Investigate, Atomic Test, and Scenario buttons are disabled on both native PDF pages and PDF scanner view

### Fixed
- **PDF Viewer**: Fixed iframe panel not closing and AI scanning not working in PDF viewer mode
- **PDF Table Highlighting**: Fixed entities in PDF tables not being highlighted when text is split across multiple PDF text items (e.g., defanged IPs like `203.91.76[.]102` in table cells)
- **AI Scenario Timing**: Fixed table-top scenario inject timing being incorrectly accumulated instead of using absolute timing values (e.g., 5 injects over 60 minutes now correctly spans 0-60 minutes instead of 0-150 minutes)
- **Relationship Persistence**: Resolved relationships now preserved when navigating back from import screen
- **Select All Behavior**: Fixed "Select all" sometimes visually selecting non-importable entities
- **AI JSON Parsing**: Enhanced parsing with more robust strategies for handling truncated AI responses
- **Threat Actor Types**: Properly distinguish between `Threat-Actor-Group` and `Threat-Actor-Individual`
- **PDF Scanner Panel Communication**: PDF scanner now properly communicates with side panel for scan results display
- **PDF Rescan from Popup**: Clicking scan while on PDF scanner page now triggers rescan instead of opening new tab
- **PDF Rescan from Side Panel**: Clicking "Scan" in side panel while on PDF scanner now properly rescans the PDF
- **PDF Highlight Click to Entity Overview**: Clicking a highlight in the PDF scanner now correctly opens the entity overview with full data
- **Firefox PDF Scanner Detection**: Popup now correctly detects PDF scanner pages in Firefox (`moz-extension://` URLs)
- **AI Discovery Content Retrieval**: AI discovery now properly retrieves PDF content when triggered from the side panel
- **Platform Type Consistency**: Detection engine now explicitly sets `platformType` on all enriched entities (observables, OpenCTI entities, CVEs, OpenAEV entities), eliminating reliance on fallback defaults throughout the codebase

## [0.0.11] - 2025-12-19

### Added
- **Labels field improvements**: Labels autocomplete in container form now fetches only initial 10 labels, searches on the fly with 1.2-second debounce, and includes a "+" button to create new labels directly within the field
- **Author field improvements**: Author (createdBy) autocomplete now fetches only initial 50 authors, searches on the fly with debounce, includes a "+" button to create new Organization or Individual directly within the field
- **Hidden content filtering**: Scan results now exclude text from tooltips, popovers, and screen-reader-only elements (e.g., "Skip to content" links) that are not visually displayed but picked up by DOM extraction
- **React/SPA content extraction**: Added fallback extraction methods for React, Next.js, Nuxt.js, and other SPA frameworks that render content dynamically via JavaScript
- **Visible content extraction**: Last-resort extraction method that walks through all visible DOM elements when other methods fail
- **App page content extraction**: Added specialized extraction for complex app pages (like OpenCTI dashboards) that captures visible text with basic structure preservation
- **Firefox sidebar support**: Firefox now fully supports split screen mode using the native sidebar. Enable in Settings > Appearance. The sidebar opens automatically when you scan or perform actions, just like Chrome/Edge. It integrates with Firefox's native panel system and persists across page navigation
- **Selection checkboxes on highlights**: Restored selection checkboxes on the left side of highlights for "Found", "Not Found", "Mixed State", and "AI Discovered" entities. Checkboxes show border when unchecked and filled with checkmark when selected

### Changed
- **Highlight styling refined**: Highlights are now less aggressive and no longer cause layout shifts or distortions on complex pages. Uses `display: inline` instead of `inline-block`, reduced padding, and proper z-index layering
- **Glowing effect improved**: The locate/scroll-to-highlight glow animation now has a gentler 3-pulse pattern over 3 seconds with `ease-in-out` timing for a smoother visual effect
- **Number of injects limit increased**: Maximum number of injects for AI scenario generation increased from 20 to 50
- **Table-top scenario AI prompts improved**: AI-generated table-top exercises now focus on presenting crisis situations without prescribing defensive actions, feature progressive intensity escalation, use varied email senders (SOC, executives, legal, etc.), and create immediately playable exercises
- **Consistent multi-select chip styling**: All multi-select autocomplete fields (Report Types, Labels, Marking Definitions, etc.) now use consistent chip styling with light grey background and 4px border radius
- **Color picker dark mode support**: Label creation color picker now properly respects dark/light theme mode
- **Compact selection indicator**: Selection text in scan results now more compact - shows "X sel." with "(Y new)" only when there are new items, and "X available" instead of verbose text

### Fixed
- **Critical: OpenAEV atomic testing and scenarios not finding attack patterns**: Fixed condition that checked for `platformEntities` instead of `openaevEntities`, causing attack pattern detection to always fail for OpenAEV-only scans
- **Highlight hover conflicts**: Mouse events on highlights now properly block native page hover behaviors using event capture and propagation stopping. Native title-attribute tooltips are temporarily suppressed when hovering on extension highlights
- **Side panel user gesture errors**: Console errors about `sidePanel.open()` requiring user gesture are now suppressed (logged as debug) when the panel is already open or being managed by the popup
- **Number of injects field behavior**: Input field now allows clearing and typing any value (like the duration field) with proper validation and error feedback
- **Exercise duration field behavior**: Input field now allows clearing, accepts values 1-2880 minutes (48 hours max), shows validation errors, and disables Generate button when invalid
- **PDF images at wrong location**: Fixed images being placed at the end of generated PDFs instead of their original position in the content. Images are now rendered inline where they appear in the document
- **Empty PDF/HTML on React websites**: Fixed content extraction returning empty results on React/SPA websites by adding multiple fallback extraction methods
- **Labels loading error**: Fixed "Unknown message type" error when loading labels in container form by adding missing `SEARCH_LABELS` handler in background script
- **Back to actions link consistency**: Entity overview screens now always show a "Back to actions" link for consistent navigation
- **Label creation not adding to selection**: Fixed label creation not properly adding newly created labels to the selected list
- **XTM highlights in extracted content**: Content extraction for PDF/HTML now removes XTM extension highlights before processing, ensuring clean output without colored spans
- **Toast not showing in Edge**: Rewrote toast notification system using Shadow DOM for complete isolation from page styles, ensuring consistent display across all browsers (Chrome, Firefox, Edge)
- **Scan error infinite spinner**: When scanning fails (e.g., connection error), the panel now properly shows "no results" instead of spinning forever
- **Small screen selection bar layout**: Selection indicator and buttons in scan results now properly maintain shape on small screens - text can wrap while buttons stay vertically centered with `flexShrink: 0` and `whiteSpace: nowrap`

### Removed
- **Debug logging**: Removed all debug console.log statements from content script for cleaner production builds

## [0.0.10] - 2025-12-19

### Fixed
- **Split screen mode on MacOS**: Fixed native side panel not opening reliably on Chrome and Edge on MacOS. The popup now opens the side panel immediately in user gesture context before sending scan messages, which is required by the Chrome sidePanel API
- **Dual panel opening**: Fixed both native side panel and floating iframe opening simultaneously in split screen mode. The content script now correctly skips iframe creation when split screen mode is enabled

## [0.0.9] - 2025-12-18

### Added
- **Cross-browser iframe compatibility**: Floating panel now works correctly on Chrome, Firefox, and Edge with unified iframe loading approach using `requestAnimationFrame` for Edge compatibility

### Changed
- **Extension renamed**: Extension name changed from "Filigran Threat Management" to "Filigran XTM" across all browsers for consistency
- **Firefox split screen disabled**: Split screen mode toggle is now visible but disabled on Firefox with explanation that it requires Chrome or Edge. Firefox uses the floating iframe panel exclusively
- **Panel display mode always visible**: The "Panel Display Mode" setting section is now shown on all browsers (previously hidden on Firefox), with clear indication when not supported
- **Unified panel messaging**: Consolidated panel message handling to use `FORWARD_TO_PANEL` exclusively in split screen mode, eliminating redundant message paths that caused state conflicts

### Fixed
- **Edge floating panel not loading**: Fixed iframe content not loading on Edge browser due to timing issues with iframe src and DOM attachment
- **Firefox floating panel**: Removed Firefox sidebar action dependency - Firefox now uses the same floating iframe approach as Chrome/Edge for consistent cross-browser experience
- **Edge scan never completing**: Fixed race condition where panel messages were sent before iframe contentWindow was available
- **Split screen mode highlight click**: Fixed clicking on highlights in native side panel mode not showing entity overview - the `SCAN_RESULTS` message was overwriting the `SHOW_ENTITY` message due to a timing issue
- **Split screen mode panel not opening**: Fixed native side panel not opening when clicking on highlights with panel closed - panel functions now explicitly open the native side panel in split screen mode
- **Split screen "Back to scan results" link**: Fixed "Back to scan results" link not appearing when clicking highlights after closing the native side panel. The issue was caused by duplicate message paths (`SHOW_ENTITY` via `FORWARD_TO_PANEL` and `SHOW_ENTITY_PANEL` directly) where the second message overwrote the `fromScanResults` flag. Now only `FORWARD_TO_PANEL` is used for consistent state management
- **Scan results restoration**: When reopening the native side panel via highlight click, scan results are now properly restored from the message payload, allowing navigation back to results even after the panel was closed
- **Edge tooltip rendering**: Fixed highlight tooltips showing as empty black squares on Edge by using Shadow DOM for proper style isolation

### Removed
- Removed verbose debug logging from panel.ts that was added during Edge troubleshooting
- Removed `visibility: hidden` from hidden panel CSS (was preventing Edge from loading iframe content)
- Removed redundant `SHOW_ENTITY_PANEL` message sends from highlight click handlers (now handled by `showPanel()` function)

## [0.0.8] - 2025-12-18

### Added
- **Empty panel action buttons**: The empty/home panel view now displays the same action buttons as the popup (Scan, Search, Container, Investigate, Atomic Test, Scenario) organized by platform sections, providing a consistent experience and quick access to all features directly from the side panel
- Clear highlights button in empty panel view for easy reset
- **Scanning spinner**: The panel now shows a loading spinner with "Scanning page..." message while a scan is in progress, instead of the empty/home view
- **Back to actions navigation**: All top-level entry point views (Search, Container, Investigation, Atomic Testing, Scenario, Scan Results) now have a "Back to actions" button at the top to return to the action buttons home view
- **Unlimited storage**: Added `unlimitedStorage` permission to remove the 10MB storage limit. Entity cache limits increased from 5,000 to 50,000 per type for OpenCTI and from 2,000 to 20,000 for OpenAEV to support large platforms with thousands of entities
- **Consistent button icon placement**: All action buttons (Add to OpenCTI, Create Container, Create Scenario, Next) now have icons on the left side for visual consistency
- **Search entity type filter**: Federated search now includes a "Type" filter dropdown alongside the platform filter. Both filters are displayed side-by-side (50/50) when results exist, allowing users to narrow results by entity type (e.g., Malware, Threat-Actor, Asset). Types are sorted by result count with cross-platform type deduplication (e.g., OCTI Attack-Pattern and OAEV AttackPattern show as single "Attack Pattern" entry)
- **Cache failure notifications**: After 10 consecutive failed attempts to refresh a platform's cache, a browser notification is shown to warn the user. This helps identify misconfigured or inaccessible platforms so users can take corrective action (e.g., check connectivity or remove the configuration)
- **Matched strings tooltip**: The "Found"/"New" chip in scan results now shows an info icon when multiple strings matched. Hovering displays a tooltip listing all text matches from the page (e.g., entity name, aliases) that resolved to this entity. This helps understand why an entity was detected, especially when matched via aliases

### Changed
- **Context menu rename**: "Search in OpenCTI" context menu item renamed to "Search across platforms" to accurately reflect its federated search functionality across all configured platforms

### Fixed
- **Clear highlights now clears scan results**: Clicking "Clear highlights" now also resets the panel's scan results view, returning it to the empty state instead of showing stale data
- **Entity containers refresh on navigation**: Fixed issue where navigating between entity overviews would show stale "Latest Containers" data - containers are now refetched for each entity
- **Unified search entity overview**: Fixed partial/empty entity overview when clicking on search results - now properly fetches full entity details and containers
- **Context menu panel opening**: Fixed context menu actions (Search across platforms, Add to OpenCTI) not opening the panel reliably in both floating iframe and split screen modes
- **Highlight click re-opens panel in split mode**: Fixed clicking on highlights not re-opening the native side panel if it was previously closed in split screen mode
- **Critical: Storage quota crash loop**: Fixed extension crashing in a loop when OpenCTI/OpenAEV cache exceeds storage quota. The extension now gracefully handles quota errors by trimming oldest cache entries and falling back to a minimal cache with essential data only. Cache refresh continues to retry silently in the background - errors are logged but never crash the extension. Combined with the new `unlimitedStorage` permission, the extension can now handle platforms with tens of thousands of entities.
- **Platform isolation**: One platform's failure during cache refresh no longer affects other platforms. Previously, a single platform error could prevent cache refresh for all configured platforms. Now each platform is handled independently - if Platform A fails, Platform B/C still get their caches refreshed successfully
- **Scroll-to-highlight with alias matching**: Fixed "Scroll to highlight" not working when the entity's display name differs from the text on the page. For example, MITRE technique "TA0007" might be highlighted as "discovery" on the page - scroll now tries both the entity name AND all matched strings to locate the highlight

### Removed
- Deleted unused component and type files

## [0.0.7] - 2025-12-18

### Added
- **Split screen mode**: Optional browser native side panel mode for Chrome, Edge, and Firefox. When enabled in Settings > Appearance, the extension panel uses the browser's built-in side panel instead of a floating iframe. The close button is automatically hidden as the browser controls the panel. Works across all three browsers (Chrome/Edge use `sidePanel` API, Firefox uses `sidebar_action`)
- **Scroll-to-highlight button**: Each entity in scan results now has a dedicated scroll icon (in addition to the expand arrow) that scrolls to and highlights the entity on the page with an enhanced glow effect
- Loading spinner in entity overview while fetching full entity details from OpenCTI/OpenAEV (spinner replaces platform logo during load)
- Multi-entity type support in scan results: entities like "Phishing" matching multiple types (Malware, Attack Pattern) now show combined counts with visual indicators (stacked icon, "N types" chip)
- Compact multi-type entity display with tooltips showing all matched types
- **Cross-platform type mapping**: New `CROSS_PLATFORM_TYPE_MAPPINGS` in registry for declaring equivalent types across platforms (e.g., OpenCTI `Attack-Pattern` ↔ OpenAEV `AttackPattern`). Multi-type displays now deduplicate equivalent types instead of showing duplicates like "Attack Pattern, Malware, Attack Pattern"
- **CVE/Vulnerability support for OpenAEV**: CVEs are now searched in both OpenCTI and OpenAEV platforms. When a CVE is found in both platforms, it shows as a multi-platform match (e.g., "OCTI (1), OAEV (1)"). Added `OAEVVulnerability` type and `getVulnerabilityByExternalId()` API method
- **Per-platform Vulnerability detection settings**: Added `Vulnerability` type to both OpenCTI and OpenAEV detection settings, allowing independent control of CVE detection per platform. If disabled on all platforms, CVE regex detection is skipped entirely for performance
- **AI highlight click re-opens panel**: Clicking on AI-discovered (purple) highlights now re-opens the panel if hidden and automatically applies the "AI Discovered" filter
- **AI results persistence**: AI-discovered entities are now persisted across panel open/close cycles until the next scan or explicit clear
- **Empty scan results with AI access**: When a page scan returns no results, the panel now shows the full layout with search filters and AI discovery button, allowing users to immediately trigger AI-based entity discovery

### Changed
- OpenCTI STIX types now have both `OCTI*` prefixed names and GraphQL API-matching aliases
- **Entity overview containers limited to 5**: "Latest Containers" section now fetches only 5 containers via GraphQL query for efficiency
- **Description truncation**: Entity descriptions in both OpenCTI and OpenAEV overviews are now truncated to 500 characters for better readability

### Improved
- Enhanced PDF extraction for Shadow DOM-heavy sites like Notion
- Content extractor now traverses Shadow DOM for better article content extraction
- Entity state management: added `entityDetailsLoading` state for better UX feedback
- Entity navigation now always fetches fresh data to prevent stale/empty overviews
- **AI relationship resolution accuracy**: Completely rewritten prompts with exhaustive list of valid STIX 2.1 and OpenCTI relationship types with entity compatibility rules to prevent hallucination. Consolidated duplicate relationship definitions into single authoritative source.
- **AI observable relationship rules**: AI now correctly handles observable relationships (Observable → related-to → Threat only, with specific exceptions for C2 communication, DNS resolution, etc.)
- **AI entity discovery filtering**: AI-discovered entities are now post-filtered to only include those that can actually be highlighted on the page (filters out entities from inaccessible DOM like shadow roots)
- **OpenAEV Vulnerability overview**: Complete vulnerability details display including CVE ID, CVSS score, status, published date, remediation, and reference URLs
- **Scroll-to-highlight glow effect**: Enhanced visual feedback with longer duration (3s) and brighter, more visible glow animation
- **Shadow DOM content extraction**: More conservative approach prioritizing `innerText` over Shadow DOM traversal to avoid false positives (e.g., detecting hidden script content like "javascript"). Shadow DOM extraction only triggers when visible text is extremely short (<50 chars)
- **CVE pattern detection**: Extended Unicode dash support for better CVE detection on international sites. Now handles fullwidth hyphen-minus (U+FF0D), horizontal bar (U+2015), small hyphen-minus (U+FE63), and other variants

### Fixed
- PDF generation now properly extracts content from Shadow DOM components
- Content visibility checks now work correctly inside Shadow DOM
- Navigation arrows in entity view now disabled during loading to prevent race conditions
- Scan results now properly merge entities with same name but different types on the same platform
- **Entity overview empty after navigation**: Fixed issue where navigating back and forth between entity overviews would result in empty data - now always fetches fresh details
- **Side panel width on certain websites**: Fixed issue where panel would open full-screen on sites with aggressive CSS (e.g., Malwarebytes) - panel now always respects its intended width using CSS isolation
- **AI results lost on panel close**: Fixed issue where AI-discovered entities would disappear when closing and reopening the panel - results now persist until next scan or clear
- **OpenAEV CVE overview empty**: Fixed issue where navigating to OpenAEV vulnerability overview showed incomplete/empty data
- **Entity overview empty from unified search**: Fixed issue where clicking a search result showed incomplete/empty entity overview - unified search now fetches full entity details (same as scan results flow)
- **Split screen mode toggle**: Disabling split screen mode now properly closes the native side panel and allows the floating iframe to work again without requiring a page reload
- **Default theme selection**: Dark theme is now visually selected by default in Settings > Appearance when it's the active theme
- **Shadow DOM false positives**: Fixed detection of non-visible content (like "javascript" strings from script elements) when extracting text from Shadow DOM
- **CVE detection on CERT-FR pages**: Fixed detection of CVEs using non-standard Unicode dash characters (e.g., CVE-2025-66478 with special dashes)
- **CVE highlighting with mixed dash characters**: Fixed highlighting of CVEs that appear multiple times on a page with different dash characters. CVE detection and highlighting now uses flexible regex matching that accepts any dash variant (hyphen-minus U+002D, non-breaking hyphen U+2011, en dash U+2013, etc.), optional whitespace around dashes, and zero-width characters (U+200B zero-width space, U+200C/U+200D non-joiner/joiner, U+2060 word joiner, U+FEFF BOM) that web rendering may insert.
- **CVE highlighting in same paragraph as other entities**: Fixed issue where CVEs appearing in the same text node as previously highlighted entities (e.g., CVE-2025-66478 in same paragraph as CVE-2025-55182) would fail to highlight. The nodeMap is now rebuilt before processing each entity category (CVEs, OpenAEV entities) to account for DOM modifications from prior highlighting.
- **Multiple occurrence highlighting**: Fixed critical bug where only the first occurrence of an entity was highlighted on a page. Now ALL occurrences of observables, CVEs, cached entities, AI-discovered entities, attack patterns (atomic testing and scenario modes), and investigation entities are properly highlighted. The fix uses reverse-order DOM modification to prevent node position invalidation.
- **Investigation mode CVE support**: Fixed CVE highlighting in investigation mode. CVEs detected via regex are now properly included in investigation results and highlighted with flexible dash matching (same as regular scan mode). Investigation mode now correctly shows and highlights found CVEs from OpenCTI only (OpenAEV entities are excluded as investigation is OpenCTI-specific).
- **Investigation mode multi-platform filtering**: Investigation mode now strictly filters entities to the targeted OpenCTI platform. All entities (observables, cached entities, and CVEs) must have `platformType === 'opencti'` and must match the specified `platformId`. Entities from other platforms (including other OpenCTI instances in multi-platform setups) are excluded.

## [0.0.6] - 2025-12-17

### Added
- Shadow DOM support for content extraction on sites like VirusTotal that use Web Components
- Shadow DOM support for highlighting - styles are now injected into shadow roots
- Recursive shadow root traversal for deeply nested Web Components

### Changed
- Harmonized all back navigation buttons across the app with consistent "Back to X" design pattern
- Back buttons now use text buttons with descriptive labels instead of icon-only buttons
- Detection settings now use "disabled types" approach instead of "enabled types" - all entity types are enabled by default
- Detection settings refactored with clearer naming: `disabledObservableTypes`, `disabledOpenCTITypes`, `disabledOpenAEVTypes`
- Content extraction now only falls back to Shadow DOM when innerText is insufficient (<500 chars)
- Aggressive URL filtering to reduce noise from CDN, social media, and framework URLs

### Fixed
- **Critical**: Detection filtering was excluding all entities on fresh installs or when settings were not configured (empty enabled array filtered everything)
- **Critical**: Scanning and highlighting not working on Shadow DOM-heavy sites like VirusTotal
- Email pattern detection now validates TLDs to reduce false positives (e.g., `example@domain.svg` no longer detected as email)
- Container form, container type, platform selection, and add selection views now have properly aligned back buttons

### Removed
- Removed Firefox `sidebar_action` from manifest (extension uses injected floating panel instead)

## [0.0.5] - 2025-12-17

### Added
- Search field in scan results to quickly filter findings by name, value, or type
- AI-discovered entities are now highlighted on the page with distinct purple styling
- Setup wizard state persistence - URL and token fields are preserved when popup closes during setup
- Changelog-based release notes generation in GitHub workflow
- Entity overview now always fetches full details from OpenCTI/OpenAEV when clicking on scan results
- Scenario form fields (mainFocus, severity, category) now consistent with OpenAEV platform
- Inject selection dropdown now displays injector name and supported platforms with colored chips

### Fixed
- AI entity discovery error "Cannot read properties of undefined (reading 'length')"
- AI "Discover more" creating duplicates of already detected entities (e.g., APT29 as both Intrusion Set and Threat Actor Group)
- Vertical alignment of search and filter fields in scan results view
- Entity overview empty when clicking on scan results after using AI discovery or filter changes
- Scenario form now properly sends mainFocus and severity fields to OpenAEV API
- OpenCTI and OpenAEV entity overviews now have consistent styling (spacing, fonts, margins)
- Scenario and Atomic Testing not finding attack patterns from OpenAEV cache (missing SCAN_OAEV handler)
- Highlighting now shows all occurrences of detected values on the page, not just the first one

### Changed
- Version updated to 0.0.5 across all manifests and user-agent strings
- Consolidated `autoScan` and `scanOnLoad` settings into single `autoScan` setting

## [0.0.4] - 2025-12-15

### Added
- OpenAEV scenario generation with AI assistance
- Atomic testing integration for OpenAEV platform
- PDF generation for threat reports
- Multi-platform support (OpenCTI, OpenAEV)
- Enterprise Edition features for AI-powered analysis

### Fixed
- Duplicate scan results handling
- Defanged indicator detection for OpenAEV

### Changed
- Improved entity type icons in scenario configuration
- Enhanced AI prompts for better scenario generation

## [0.0.3] - 2025-12-10

### Added
- Investigation mode for OpenCTI
- Container creation workflow (Reports, Groupings, Cases)
- Entity preview panel with platform lookup
- Selection management for bulk operations

### Fixed
- Highlight interaction issues on certain websites
- Platform connection status display

### Changed
- Improved UI/UX for entity cards
- Better error handling for API calls

## [0.0.2] - 2025-12-05

### Added
- OpenCTI platform integration
- Observable detection (IPs, domains, hashes, emails, URLs)
- SDO detection (Threat Actors, Malware, Attack Patterns)
- CVE detection and lookup
- Visual highlighting on web pages

### Fixed
- Initial setup wizard flow
- Token validation errors

## [0.0.1] - 2025-12-01

### Added
- Initial release
- Basic extension structure for Chrome, Firefox, and Edge
- Popup interface for configuration
- Side panel for scan results
- Options page for advanced settings

[1.0.0]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.1.1...v1.0.0
[0.1.1]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.23...v0.1.0
[0.0.23]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.22...v0.0.23
[0.0.22]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.21...v0.0.22
[0.0.21]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.20...v0.0.21
[0.0.20]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.19...v0.0.20
[0.0.19]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.18...v0.0.19
[0.0.18]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.16...v0.0.18
[0.0.16]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.15...v0.0.16
[0.0.15]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.14...v0.0.15
[0.0.14]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.13...v0.0.14
[0.0.13]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.12...v0.0.13
[0.0.12]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.11...v0.0.12
[0.0.11]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.10...v0.0.11
[0.0.10]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.9...v0.0.10
[0.0.9]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.8...v0.0.9
[0.0.8]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.7...v0.0.8
[0.0.7]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.6...v0.0.7
[0.0.6]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.5...v0.0.6
[0.0.5]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.4...v0.0.5
[0.0.4]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/FiligranHQ/xtm-browser-extension/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/FiligranHQ/xtm-browser-extension/releases/tag/v0.0.1
