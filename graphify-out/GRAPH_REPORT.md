# Graph Report - المفضلة مقسم  (2026-12-13)

## Corpus Check
- Corpus is ~16,150 words - fits in a single context window. You may not need a graph.

## Summary
- 188 nodes · 353 edges · 18 communities (17 shown, 1 thin omitted)
- Extraction: 96% EXTRACTED · 4% INFERRED · 0% AMBIGUOUS · INFERRED: 14 edges (avg confidence: 0.86)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- HTML Modals & App Shell
- Cloud Sync & IndexedDB Storage
- App Initialization & Theme Utils
- Modal Stack & Admin Actions
- PWA Web App Manifest
- Forms, Curtain & Category Actions
- Home Dashboard & Site Rendering
- Manage Modal & Admin Auth
- Private Category Unlock Flow
- Add Site Modal & Selects
- Manage Modal & Category Dropdowns
- Private Category Lock Controls
- QR Code Modal & Timer
- Drag-and-Drop Sorting & Favorites
- 192px App Icon Visuals
- 512px App Icon Visuals
- URL & Domain Parsing
- Service Worker Precaching

## God Nodes (most connected - your core abstractions)
1. `index.html (Favorites Dashboard)` - 26 edges
2. `renderSites()` - 18 edges
3. `safeSetClass()` - 15 edges
4. `pushOverlayToStack()` - 10 edges
5. `removeOverlayFromStack()` - 10 edges
6. `closeOverlayById()` - 10 edges
7. `openCategoryDrillDown()` - 9 edges
8. `updateTriggerBar()` - 9 edges
9. `showToast()` - 8 edges
10. `proceedOpenPrivateCategory()` - 8 edges

## Surprising Connections (you probably didn't know these)
- `renderSites()` --calls--> `cleanDomain()`  [EXTRACTED]
  app.js → app.js  _Bridges community 16 → community 6_
- `renderSites()` --calls--> `attachMultiTierFavicon()`  [EXTRACTED]
  app.js → app.js  _Bridges community 2 → community 6_
- `onPrivatePromptConfirm()` --calls--> `showToast()`  [EXTRACTED]
  app.js → app.js  _Bridges community 13 → community 8_
- `togglePrivateCategoryLock()` --calls--> `showToast()`  [EXTRACTED]
  app.js → app.js  _Bridges community 13 → community 11_
- `toggleTheme()` --calls--> `showToast()`  [EXTRACTED]
  app.js → app.js  _Bridges community 13 → community 2_

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Site Creation & Management Modals** — index_add_modal, index_manage_modal, index_delete_modal, index_paste_modal [INFERRED 0.85]
- **Private Category Lock & Unlock Flow** — index_app_header, index_private_prompt_modal, index_private_unlock_modal [INFERRED 0.85]
- **Cloud Backup & Device Sync Controls** — index_backup_modal, index_copydevicesynccode, index_restorefromotherdeviceid, index_manualfetchfromcloud [EXTRACTED 1.00]

## Communities (18 total, 1 thin omitted)

### Community 0 - "HTML Modals & App Shell"
Cohesion: 0.06
Nodes (27): Add Category Modal (#addCategoryModalOverlay), Add Site Modal (#addModalOverlay), Admin Password Modal (#adminLoginModalOverlay), Main App Header & Brand Dropdown, app.js, Settings & Backup Modal (#backupModalOverlay), Google Fonts Cairo, Category Curtain (#categoryCurtainOverlay) (+19 more)

### Community 1 - "Cloud Sync & IndexedDB Storage"
Cohesion: 0.22
Nodes (16): copyDeviceSyncCode(), fetchFromCloud(), getEffectiveSyncDeviceId(), getOrCreateDeviceId(), loadActiveSites(), loadFromIndexedDB(), loadSavedCategory(), manualFetchFromCloud() (+8 more)

### Community 2 - "App Initialization & Theme Utils"
Cohesion: 0.15
Nodes (14): applyTheme(), attachMultiTierFavicon(), AVATAR_GRADIENTS, BUILTIN_CATEGORIES, CATEGORY_ICON_OPTIONS, computeHashIndex(), formatUrl(), getInitialsForAvatar() (+6 more)

### Community 3 - "Modal Stack & Admin Actions"
Cohesion: 0.20
Nodes (14): applyManualPaste(), closeAddCategoryModal(), closeAdminLoginModal(), closeChangePassModal(), closeDeleteModal(), closeManualPasteModal(), closeOverlayById(), confirmDelete() (+6 more)

### Community 4 - "PWA Web App Manifest"
Cohesion: 0.14
Nodes (13): background_color, categories, description, dir, display, icons, lang, name (+5 more)

### Community 5 - "Forms, Curtain & Category Actions"
Cohesion: 0.22
Nodes (10): closeCurtain(), createCatCard(), deleteCategoryById(), handlePaste(), MiniQR, modalStack, openCurtain(), openManualPasteModal() (+2 more)

### Community 6 - "Home Dashboard & Site Rendering"
Cohesion: 0.27
Nodes (12): formatEnNumber(), getAllCategories(), getCategoryCounts(), getCategoryIconHtml(), getOrderedHomeCards(), goHomeDashboard(), normalizeArabicText(), normalizeSiteCategory() (+4 more)

### Community 7 - "Manage Modal & Admin Auth"
Cohesion: 0.36
Nodes (8): closeManageModal(), handleSecretTitleClick(), openAdminLoginModal(), openChangePassModal(), openDeleteModalFromManage(), pushOverlayToStack(), safeSetClass(), saveManageEdits()

### Community 8 - "Private Category Unlock Flow"
Cohesion: 0.33
Nodes (7): closePrivatePromptModal(), closePrivateUnlockModal(), getUnifiedPassword(), onPrivatePromptCancel(), onPrivatePromptConfirm(), proceedOpenPrivateCategory(), submitPrivateUnlock()

### Community 9 - "Add Site Modal & Selects"
Cohesion: 0.38
Nodes (7): addCustomSite(), closeAddModal(), closeAllCustomSelects(), openAddModal(), resetAddModalFields(), setupCustomSelectTrigger(), updateAddFavButton()

### Community 10 - "Manage Modal & Category Dropdowns"
Cohesion: 0.29
Nodes (7): openAddCategoryModal(), openManageModal(), populateCategoryDropdowns(), populateCustomSelect(), toggleFavoriteFromManage(), updateCustomSelectDisplay(), updateManageFavButton()

### Community 11 - "Private Category Lock Controls"
Cohesion: 0.47
Nodes (6): isPrivateCategoryLocked(), openCategoryDrillDown(), openPrivatePromptModal(), openPrivateUnlockModal(), togglePrivateCategoryLock(), updatePrivateLockBadgeUI()

### Community 12 - "QR Code Modal & Timer"
Cohesion: 0.40
Nodes (6): closeQrModal(), getEffectiveQrUrl(), openQrModal(), renderQrCode(), stopQrTimer(), updateQrCountdownUI()

### Community 13 - "Drag-and-Drop Sorting & Favorites"
Cohesion: 0.40
Nodes (5): initHomeGridSortable(), initSitesGridSortable(), showToast(), sortActiveSites(), toggleFavoriteDirect()

### Community 14 - "192px App Icon Visuals"
Cohesion: 0.50
Nodes (5): Favorites Folder App Icon (192x192), Glossy Semi-Transparent Blue Folder Motif, Favorites and Bookmarks Organization Purpose, Golden Five-Pointed Star Motif, Glossy 3D Skeuomorphic Icon Style

### Community 15 - "512px App Icon Visuals"
Cohesion: 0.50
Nodes (5): 3D Glossy Perspective Icon Style, Favorites Folder App Icon (512x512), Translucent Glossy Blue Folder Motif, Bookmarks and Favorites Organizer Branding, Golden Five-Pointed Star Motif

### Community 16 - "URL & Domain Parsing"
Cohesion: 0.67
Nodes (3): cleanDomain(), extractCleanHostname(), extractNameFromDomain()

## Knowledge Gaps
- **22 isolated node(s):** `manifest.json (PWA Manifest)`, `Tailwind CSS 3.4.17 CDN`, `SortableJS 1.15.2 CDN`, `Google Fonts Cairo`, `style.css` (+17 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 62 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **What connects `manifest.json (PWA Manifest)`, `Tailwind CSS 3.4.17 CDN`, `SortableJS 1.15.2 CDN` to the rest of the system?**
  _22 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `HTML Modals & App Shell` be split into smaller, more focused modules?**
  _Cohesion score 0.057057057057057055 - nodes in this community are weakly interconnected._
- **Should `PWA Web App Manifest` be split into smaller, more focused modules?**
  _Cohesion score 0.14285714285714285 - nodes in this community are weakly interconnected._