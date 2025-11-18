# KnotPractice Technical Design Document

## Table of Contents

1. [Overview](#1-overview)
2. [Application Architecture](#2-application-architecture)
3. [File Structure](#3-file-structure)
4. [Data Structures](#4-data-structures)
5. [Technologies and Dependencies](#5-technologies-and-dependencies)
6. [Core Algorithms](#6-core-algorithms)
7. [User Interface](#7-user-interface)
8. [PWA and Service Worker](#8-pwa-and-service-worker)
9. [Data Persistence](#9-data-persistence)
10. [Function Reference](#10-function-reference)
11. [Configuration](#11-configuration)
12. [Contributing Guidelines](#12-contributing-guidelines)
13. [Future Enhancements](#13-future-enhancements)

---

## 1. Overview

### Purpose

**KnotPractice** is a Progressive Web Application (PWA) designed for learning, practicing, and mastering knots through an adaptive spaced repetition algorithm. The application is entirely client-side, leveraging browser APIs for data persistence and offline functionality.

### Key Features

- Learn knots at different difficulty levels (1-4)
- Track learning progress using spaced repetition (SM-2 algorithm variant)
- Interactive testing with immediate feedback
- Visual progress analytics with Chart.js
- Data import/export for backup and portability
- Full offline support with PWA capabilities
- Responsive mobile-first design

### Target Users

- Scouts and outdoor enthusiasts
- Sailors and boaters
- Climbers and rope technicians
- Anyone learning knot-tying skills

---

## 2. Application Architecture

### Architectural Pattern

KnotPractice follows a **Client-Side Single-Page Application (SPA)** pattern with all logic contained in a single HTML file.

```
┌─────────────────────────────────────────────────────────────┐
│                    Browser Environment                       │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         index.html (Single HTML Document)            │   │
│  │                                                       │   │
│  │  ┌────────────────────────────────────────────────┐  │   │
│  │  │  DOM Elements (6 Section Views)                │  │   │
│  │  │  - Browser | Knot Detail | Add/Edit Knot       │  │   │
│  │  │  - Test Mode | Progress | Import/Export        │  │   │
│  │  └────────────────────────────────────────────────┘  │   │
│  │                                                       │   │
│  │  ┌────────────────────────────────────────────────┐  │   │
│  │  │  JavaScript Runtime (55+ Functions)            │  │   │
│  │  │  State Management, Event Handling, Algorithms  │  │   │
│  │  └────────────────────────────────────────────────┘  │   │
│  │                                                       │   │
│  │  ┌────────────────────────────────────────────────┐  │   │
│  │  │  Data Layer                                    │  │   │
│  │  │  - knotDatabase (in-memory array)              │  │   │
│  │  │  - historicalData (in-memory array)            │  │   │
│  │  │  - currentTestSession (in-memory object)       │  │   │
│  │  └────────────────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────┘  │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │    Storage Layer (Browser APIs)                      │   │
│  │    localStorage | sessionStorage | Cache API        │   │
│  └──────────────────────────────────────────────────────┘  │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │    Service Worker (Offline Support)                 │   │
│  └──────────────────────────────────────────────────────┘  │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow

```
User Interaction
    ↓
Event Listener
    ↓
Function Handler
    ↓
In-Memory Data Modification
    ↓
Persistence Layer (localStorage/sessionStorage)
    ↓
DOM Re-rendering
    ↓
User Visual Feedback
```

### State Management

The application uses global variables for state management:

```javascript
let knotDatabase = [];           // Array of knot objects
let historicalData = [];         // Array of test history records
let currentView = 'browser';     // Current visible section
let currentTestSession = null;   // Active test state
let progressChartInstance = null;// Chart.js instance
```

---

## 3. File Structure

```
/KnotPractice/
├── index.html              # Main application (2,544 lines)
├── manifest.json           # PWA manifest configuration
├── service-worker.js       # Service worker for offline support
├── TECHNICAL_DESIGN.md     # This document
└── icons/                  # App icons (8 sizes)
    ├── icon-72x72.png
    ├── icon-96x96.png
    ├── icon-128x128.png
    ├── icon-144x144.png
    ├── icon-152x152.png
    ├── icon-192x192.png    # Also used as maskable icon
    ├── icon-384x384.png
    └── icon-512x512.png
```

### File Descriptions

| File | Purpose | Size |
|------|---------|------|
| `index.html` | Complete SPA with embedded CSS/JS | ~132 KB |
| `manifest.json` | PWA configuration and metadata | ~2 KB |
| `service-worker.js` | Offline caching and network handling | ~5 KB |
| `icons/` | App icons for various devices/contexts | ~710 KB total |

---

## 4. Data Structures

### Knot Object

```javascript
{
  id: "a1b2c3d4",                    // Unique identifier
  name: "Bowline",                   // Knot name
  description: "A loop knot...",     // Detailed description
  alternateNames: [                  // Alternative names for search
    "Rescue Loop",
    "King of Knots"
  ],
  category: "Loop Knots",            // Classification
  typingLevel: 2,                    // Difficulty (1-4)
  referenceLink: "https://...",      // External reference
  mediaUrls: [                       // Media resources
    {
      type: "image",                 // "image", "video", or "link"
      url: "https://example.com/image.jpg"
    }
  ],
  learning: {                        // Spaced repetition data
    nextReviewDate: "2025-11-25",   // YYYY-MM-DD format
    interval: 7,                     // Days until next review
    easeFactor: 2.5,                 // Quality factor (1.3 - 3.0)
    consecutiveCorrect: 3            // Correct streak count
  }
}
```

### Historical Data Record

```javascript
{
  date: "2025-11-18",   // Test session date (YYYY-MM-DD)
  correct: 8,           // Correct answers
  total: 10             // Total questions
}
```

### Test Session Object

```javascript
{
  knots: [
    {
      id: "a1b2c3d4",
      name: "Bowline",
      result: null       // null (pending), true (pass), false (fail)
    }
  ],
  currentIndex: 0,       // Current question index
  startTime: 1700334000000,
  totalKnots: 10
}
```

### Export Format

```javascript
{
  version: 1.1,              // Format version
  exportDate: "2025-11-18T...",
  knots: [...],              // Full knot data
  history: [...]             // Optional historical data
}
```

---

## 5. Technologies and Dependencies

### Core Technologies

| Technology | Version | Purpose |
|------------|---------|---------|
| HTML5 | Latest | Document structure |
| CSS3 | Latest | Custom styles |
| JavaScript | ES6+ | Application logic |
| Tailwind CSS | Latest (CDN) | Utility CSS framework |
| Chart.js | 4.4.2 | Data visualization |
| Google Fonts | Latest | Typography (Inter font) |
| Lucide Icons | Latest | SVG icons |

### Browser APIs Used

- **localStorage** - Persistent key-value storage
- **sessionStorage** - Session-scoped storage
- **Service Worker API** - Offline functionality
- **FileReader API** - File imports
- **Blob API** - File exports
- **Fetch API** - Network requests

### CDN Resources

```html
<!-- Tailwind CSS -->
<script src="https://cdn.tailwindcss.com"></script>

<!-- Chart.js -->
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.2/dist/chart.umd.min.js"></script>

<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap">

<!-- Lucide Icons -->
<link href="https://unpkg.com/lucide-static@latest/font/Lucide.css">
```

---

## 6. Core Algorithms

### Spaced Repetition Algorithm (SM-2 Variant)

The application implements a modified SuperMemo SM-2 algorithm for optimal learning retention.

#### Configuration Constants

```javascript
const DEFAULT_EASE_FACTOR = 2.5;
const MIN_EASE_FACTOR = 1.3;
const MAX_EASE_FACTOR = 3.0;
const REVIEW_INTERVAL_BASE_1 = 1;   // 1st correct: 1 day
const REVIEW_INTERVAL_BASE_2 = 3;   // 2nd correct: 3 days
const DAILY_REVIEW_LIMIT = 20;
const RANDOM_KNOT_RATIO = 0.2;      // 20% random selection
```

#### Algorithm Flow

**On Correct Answer:**
```
consecutiveCorrect += 1

if consecutiveCorrect == 1:
    interval = 1 day
else if consecutiveCorrect == 2:
    interval = 3 days
else:
    interval = max(interval + 1, ceil(interval * easeFactor))

nextReviewDate = today + interval

// Adjust ease factor (increases slightly)
easeFactor = min(3.0, max(1.3,
    easeFactor + (0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02))))
```

**On Incorrect Answer:**
```
consecutiveCorrect = 0
interval = 1 day
easeFactor = max(1.3, easeFactor - 0.2)
nextReviewDate = today + 1 day
```

### Test Knot Selection Algorithm

Uses an 80/20 deterministic/random mix for balanced practice:

```javascript
function selectKnotsForSession(eligibleKnots, maxKnots) {
  // 1. Get all due knots
  dueKnots = getKnotsForReview(eligibleKnots)

  // 2. Sort by priority:
  //    - Overdue knots first
  //    - Then by review date (earliest first)
  //    - Then by ease factor (lowest/hardest first)

  // 3. Select 80% deterministic (most needed)
  numDeterministic = Math.ceil(maxKnots * 0.8)
  deterministicKnots = dueKnots.slice(0, numDeterministic)

  // 4. Fill remaining 20% with random selection
  randomPool = eligibleKnots.filter(k => !deterministicKnots.includes(k))
  randomKnots = shuffle(randomPool).slice(0, maxKnots - deterministicKnots.length)

  // 5. Return combined and shuffled
  return shuffle([...deterministicKnots, ...randomKnots])
}
```

### Search and Filter Algorithm

Multi-criteria filtering for the knot browser:

```javascript
filteredKnots = knotDatabase.filter(knot => {
  // Search: name or alternate names (case-insensitive)
  const nameMatch =
    knot.name.toLowerCase().includes(searchTerm) ||
    knot.alternateNames?.some(alt => alt.toLowerCase().includes(searchTerm))

  // Level filter
  const levelMatch = filterLevel === 'all' ||
    knot.typingLevel.toString() === filterLevel

  // Category filter
  const categoryMatch = filterCategory === 'all' ||
    knot.category.toLowerCase() === filterCategory

  return nameMatch && levelMatch && categoryMatch
})
```

---

## 7. User Interface

### Main Sections (Views)

| Section ID | Purpose | Navigation |
|------------|---------|------------|
| `browser` | List/search/filter all knots | List icon |
| `knot-detail` | View detailed knot info | Click from browser |
| `add-knot` | Create or edit knot entries | Plus icon |
| `test-mode` | Practice knots with feedback | Test tube icon |
| `progress` | Statistics & charts | Chart icon |
| `import-export` | Backup/restore data | Download/Upload icon |

### Navigation Structure

```
Header: "Knot Testing App"
    ↓
Navigation Bar (Sticky)
├── Browse (Blue)
├── Add Knot (Green)
├── Test (Purple)
├── Stats (Yellow)
└── I/O (Gray)
    ↓
Main Content Area (Single active section)
    ↓
Footer
```

### Keyboard Shortcuts

| Key | Action | Context |
|-----|--------|---------|
| `R` | Reveal answer | Test mode |
| `F` | Mark as failed | Test mode (after reveal) |
| `S` | Mark as success | Test mode (after reveal) |

### Responsive Design

The application uses Tailwind CSS with mobile-first breakpoints:

- **Mobile** (default): Full-width, vertical layout
- **Tablet** (md: 768px): Sticky nav, 2-3 column grids
- **Desktop** (lg: 1024px): Max-width container (56rem)

---

## 8. PWA and Service Worker

### PWA Configuration (manifest.json)

```json
{
  "name": "Knot Testing App",
  "short_name": "KnotApp",
  "description": "Learn and practice knots with spaced repetition",
  "start_url": "/KnotPractice/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#2563eb"
}
```

### Service Worker Lifecycle

**Install Event:**
- Precaches essential resources
- Calls `skipWaiting()` for immediate activation

**Activate Event:**
- Deletes old cache versions
- Claims all clients

**Fetch Event:**
- **JSON files**: Network-first (with cache fallback)
- **Other resources**: Cache-first (with network fallback)
- Skips non-GET requests and cross-origin (except CDNs)

### Precached Resources

```javascript
[
  './KnotPractice/',
  './KnotPractice/index.html',
  'https://cdn.tailwindcss.com',
  'https://cdn.jsdelivr.net/npm/chart.js@4.4.2/dist/chart.umd.min.js',
  'https://unpkg.com/lucide-static@latest/font/Lucide.ttf',
  'https://fonts.googleapis.com',
  'https://fonts.gstatic.com'
]
```

### Offline Capabilities

- Access app shell offline
- View previously loaded knots
- Access cached media
- Full test functionality (data stored locally)

---

## 9. Data Persistence

### Storage Mechanisms

| Storage | Key | Purpose | Persistence |
|---------|-----|---------|-------------|
| localStorage | `knotApp_knots` | All knot data | Until cleared |
| localStorage | `knotApp_history` | Test history | Until cleared |
| sessionStorage | `knotApp_testSession` | Current test state | Browser session |
| Cache API | Service Worker | External resources | Until cleared |

### Data Loading Sequence

```
1. Service Worker Registration (background)
    ↓
2. Load from localStorage
   - knotApp_knots → knotDatabase
   - knotApp_history → historicalData
    ↓
3. Load from sessionStorage
   - knotApp_testSession → currentTestSession (if exists)
    ↓
4. Initialize UI
   - Populate filters
   - Setup event listeners
    ↓
5. Render initial view (browser)
```

### Import/Export Flow

**Export:**
1. Create data object with version and date
2. Include knots array
3. Optionally include history
4. Create Blob and download link
5. Trigger download: `knot-app-backup-{timestamp}.json`

**Import (File):**
1. Read file with FileReader
2. Parse JSON
3. Validate structure
4. Re-assign all IDs (prevent conflicts)
5. Initialize learning data for each knot
6. Save to localStorage
7. Re-render UI

**Import (URL):**
1. Fetch URL (with CORS)
2. Transform Google Drive links if needed
3. Validate JSON structure
4. Preview knot count and size
5. User confirms import
6. Same merge process as file import

---

## 10. Function Reference

### Utility Functions

| Function | Purpose |
|----------|---------|
| `generateId()` | Create unique identifier (timestamp + random) |
| `showLoading()` / `hideLoading()` | Display/hide loading overlay |
| `showToast(message, type)` | Show notification (success/error/info) |
| `getTodayDateString()` | Get current date as YYYY-MM-DD |
| `addDaysToDate(dateStr, days)` | Date arithmetic |
| `parseDateString(dateStr)` | Parse YYYY-MM-DD to Date object |

### Data Management Functions

| Function | Purpose |
|----------|---------|
| `loadKnots()` | Load knots from localStorage |
| `saveKnots()` | Persist knots to localStorage |
| `loadHistory()` | Load test history |
| `saveHistory()` | Persist test history |
| `addKnot(knotData)` | Create new knot |
| `updateKnot(id, data)` | Modify existing knot |
| `deleteKnot(id)` | Remove knot |
| `getKnotById(id)` | Retrieve knot by ID |
| `ensureLearningData(knot)` | Validate/initialize learning structure |

### Algorithm Functions

| Function | Purpose |
|----------|---------|
| `calculateNextInterval(knot, correct)` | SM-2 interval calculation |
| `scheduleReview(knot, correct)` | Set next review date |
| `getKnotsForReview(knots)` | Filter due knots |
| `selectKnotsForSession(eligible, max)` | 80/20 selection algorithm |
| `addHistoricalRecord(correct, total)` | Record test result |

### UI Rendering Functions

| Function | Purpose |
|----------|---------|
| `navigateTo(sectionId)` | Switch between views |
| `renderKnotBrowser()` | Display knot list |
| `renderKnotDetail(id)` | Show knot details |
| `renderProgressOverview()` | Display statistics |
| `renderHistoricalChart()` | Create Chart.js graph |
| `populateCategoryFilters()` | Update filter dropdowns |
| `renderMediaElements(container, mediaUrls)` | Display images/videos |

### Test Mode Functions

| Function | Purpose |
|----------|---------|
| `setupTestMode()` | Initialize test UI |
| `startTest()` | Begin test session |
| `displayCurrentTestKnot()` | Show current question |
| `handleRevealAnswer()` | Show answer and media |
| `handleTestResult(passed)` | Process answer result |
| `endTest()` | Finish session and save |
| `saveTestSessionState()` | Persist to sessionStorage |
| `loadTestSessionState()` | Resume interrupted test |

### Import/Export Functions

| Function | Purpose |
|----------|---------|
| `setupImportExport()` | Initialize I/O UI |
| `handleExport()` | Export to JSON file |
| `handleFileImport()` | Import from file |
| `handleUrlImport()` | Import from URL |
| `validateImportUrl()` | Fetch and validate remote JSON |
| `processImportedData(data)` | Merge imported data |
| `transformGoogleDriveLink(url)` | Convert share→export URLs |
| `handleResetAllData()` | Clear all data |

---

## 11. Configuration

### Modifiable Constants

Located in the `<script>` section of `index.html`:

```javascript
// Spaced Repetition
const DEFAULT_EASE_FACTOR = 2.5;    // Starting ease
const MIN_EASE_FACTOR = 1.3;        // Minimum difficulty
const MAX_EASE_FACTOR = 3.0;        // Maximum ease
const REVIEW_INTERVAL_BASE_1 = 1;   // First interval (days)
const REVIEW_INTERVAL_BASE_2 = 3;   // Second interval (days)
const DAILY_REVIEW_LIMIT = 20;      // Max knots per session
const RANDOM_KNOT_RATIO = 0.2;      // Random selection percentage

// Storage Keys
const KNOT_DB_KEY = 'knotApp_knots';
const HISTORY_DB_KEY = 'knotApp_history';
const SESSION_STORAGE_KEY = 'knotApp_testSession';
```

### Service Worker Cache Version

In `service-worker.js`:

```javascript
const CACHE_NAME = 'knot-app-cache-v1';
```

Update the version number when deploying changes to force cache refresh.

---

## 12. Contributing Guidelines

### Development Setup

1. Clone the repository
2. Open `index.html` in a browser (or use a local server)
3. For PWA testing, use HTTPS or localhost

### Code Style

- **JavaScript**: ES6+ syntax, camelCase naming
- **CSS**: Tailwind utility classes preferred
- **HTML**: Semantic elements, accessibility attributes
- **Comments**: JSDoc style for functions

### Adding New Features

1. **New View/Section:**
   - Add section element with unique ID
   - Add navigation button
   - Update `navigateTo()` function
   - Create render function

2. **New Data Field:**
   - Update knot object structure
   - Update form in add-knot section
   - Update detail view rendering
   - Update import/export validation

3. **New Algorithm:**
   - Document constants at top of script
   - Create pure functions where possible
   - Add unit test comments

### Testing Checklist

- [ ] All existing features still work
- [ ] Responsive design on mobile/tablet/desktop
- [ ] Offline functionality preserved
- [ ] Import/export compatibility maintained
- [ ] No console errors
- [ ] Loading states display correctly
- [ ] Toast notifications appear

### Commit Message Format

```
type: brief description

- Detailed change 1
- Detailed change 2

Fixes #issue (if applicable)
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

---

## 13. Future Enhancements

### Feature Roadmap

**High Priority:**
- Cloud sync (Firebase/Supabase)
- User accounts and authentication
- Knot library sharing
- Advanced statistics (retention curves)

**Medium Priority:**
- Audio pronunciation guides
- GIF animations for knot tying
- Achievement badges and gamification
- Streak tracking

**Low Priority:**
- AI-powered recommendations
- Auto-generated descriptions
- Collaborative learning sets
- Leaderboards

### Technical Improvements

**Architecture:**
- Convert to TypeScript
- Implement module system (ESM)
- Component framework (React/Vue)
- State management library (Redux/Zustand)

**Storage:**
- IndexedDB for larger datasets
- Differential sync
- Conflict resolution

**Performance:**
- Web Workers for heavy processing
- Virtual scrolling for large lists
- Image optimization/lazy loading
- Code splitting

**Testing:**
- Unit tests (Jest/Vitest)
- E2E tests (Cypress/Playwright)
- Visual regression testing

**DevOps:**
- CI/CD pipeline (GitHub Actions)
- Automated deployments
- Analytics integration

---

## Summary

**KnotPractice** is a well-architected Progressive Web Application that demonstrates:

- **Clean Architecture**: Modular, function-based code organization
- **User-Centric Design**: Intuitive navigation, responsive UI
- **Robust Data Management**: Multiple storage strategies, import/export
- **Intelligent Learning**: SM-2 algorithm with adaptive scheduling
- **Offline-First**: Service Worker for seamless offline experience
- **Modern Web Practices**: PWA manifest, accessibility, responsive design

The codebase is maintainable, extensible, and ready for future enhancements.

---

## Quick Reference

| Aspect | Details |
|--------|---------|
| Application Type | Client-side PWA (SPA) |
| Primary Language | Vanilla JavaScript (ES6+) |
| Styling | Tailwind CSS |
| Data Visualization | Chart.js 4.4.2 |
| Storage | localStorage + sessionStorage |
| Key Algorithm | SM-2 Spaced Repetition |
| Offline Support | Full (Service Worker) |
| Mobile Support | Full (Responsive) |
| PWA Installable | Yes |
| Export Format | JSON |

---

*Last updated: November 2025*
