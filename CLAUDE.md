# CLAUDE.md - AI Assistant Guide for AI Overview Extractor

> **Purpose**: This document helps AI assistants (like Claude) understand the AI Overview Extractor codebase, its architecture, development workflows, and conventions. Last updated: 2025-12-06 for v1.0.8

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Architecture & Design Patterns](#architecture--design-patterns)
4. [Development Workflow](#development-workflow)
5. [Code Conventions](#code-conventions)
6. [Common Tasks](#common-tasks)
7. [Testing & Debugging](#testing--debugging)
8. [Git & Deployment](#git--deployment)
9. [Important Files Reference](#important-files-reference)
10. [Gotchas & Pitfalls](#gotchas--pitfalls)

---

## Project Overview

### What This Extension Does

AI Overview Extractor is a **cross-browser extension** (Chrome/Firefox) that:
- **Detects** Google's AI Overview sections on search result pages
- **Extracts** content and converts it to clean Markdown format
- **Automates** expansion of collapsed AI Overview sections and sources
- **Sends** extracted data to external webhooks for integration with automation tools (n8n, Zapier, etc.)

### Key Technologies

- **Manifest V3** - Modern extension standard
- **Vanilla JavaScript** - No frameworks, pure ES6+ classes
- **Chrome Extension APIs** - Storage, Runtime messaging
- **TurndownJS** - HTML to Markdown conversion library
- **MutationObserver** - DOM change detection

### Current Version

**v1.0.8** (December 2025)
- Focus: Fixed auto-expand sources button detection
- Architecture: Modular class-based with state machine automation control

---

## Codebase Structure

### Directory Layout

```
ai-overview-extractor/
├── manifest.json              # Extension configuration (Manifest V3)
├── styles.css                 # In-page UI styles for modal/buttons
├── README.md                  # User-facing documentation
├── CHANGELOG.md               # Version history (CRITICAL for understanding changes)
├── AI_SUMMARY.md              # Technical overview for AI systems
├── LICENCE                    # MIT License
│
├── src/                       # All JavaScript source files
│   ├── content.js             # 🎯 MAIN ORCHESTRATOR - Entry point, coordinates all modules
│   │
│   ├── settings-manager.js    # Settings persistence (chrome.storage)
│   ├── webhook-manager.js     # HTTP webhook handling
│   │
│   ├── automation-state-machine.js      # State machine for automation flow
│   ├── automation-circuit-breaker.js    # Failure protection & recovery
│   ├── container-detection-manager.js   # Unified AI Overview detection
│   │
│   ├── auto-expander-overviews.js       # Auto-expand AI Overview sections
│   ├── auto-expander-sources.js         # Auto-expand source lists
│   ├── auto-webhook.js                  # Auto-send webhook after extraction
│   │
│   ├── extraction-orchestrator.js       # Manual extraction coordination
│   ├── content-extractor.js             # HTML content & source extraction
│   ├── markdown-generator.js            # Markdown conversion & formatting
│   ├── ui-manager.js                    # In-page modal UI management
│   │
│   ├── popup.js               # Extension popup logic (settings UI)
│   ├── popup.html             # Popup interface structure
│   ├── popup.css              # Popup styling
│   │
│   ├── turndown.js            # Third-party: HTML→Markdown library
│   └── README.md              # Source code documentation
│
├── icons/                     # Extension icons (16-128px)
├── images/                    # Documentation images
├── workflows_templates/       # n8n workflow templates
├── n8n-template-submission/   # n8n Template Store materials
└── docs/                      # Store submission documentation
```

### File Load Order (manifest.json)

**CRITICAL**: Scripts load in this specific order:

```javascript
"js": [
    "src/turndown.js",                      // 1. Third-party library
    "src/webhook-manager.js",               // 2. Utilities
    "src/settings-manager.js",              // 3. Settings
    "src/automation-state-machine.js",      // 4. Automation control
    "src/automation-circuit-breaker.js",    // 5. Failure protection
    "src/container-detection-manager.js",   // 6. Detection system
    "src/auto-expander-overviews.js",       // 7. Auto-expansion modules
    "src/auto-expander-sources.js",
    "src/auto-webhook.js",
    "src/content-extractor.js",             // 8. Extraction system
    "src/markdown-generator.js",
    "src/ui-manager.js",
    "src/extraction-orchestrator.js",
    "src/content.js"                        // 9. LAST - Main orchestrator
]
```

**Why this matters**: Dependencies must load before their consumers. `content.js` must load last as it instantiates all other classes.

---

## Architecture & Design Patterns

### Overall Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Extension Core                          │
│  content.js (AIOverviewExtractor) - Main orchestrator      │
│  settings-manager.js - Configuration persistence           │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│                  Automation Control Layer                   │
│  automation-state-machine.js - State transitions           │
│  automation-circuit-breaker.js - Failure protection        │
│  container-detection-manager.js - Unified detection        │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│                  Auto-Expansion Pipeline                    │
│  1. auto-expander-overviews.js                             │
│  2. auto-expander-sources.js                               │
│  3. auto-webhook.js                                        │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│                  Manual Extraction System                   │
│  extraction-orchestrator.js → content-extractor.js         │
│  → markdown-generator.js → ui-manager.js                   │
└─────────────────────────────────────────────────────────────┘
```

### Key Design Patterns

#### 1. State Machine Pattern (v1.0.7+)

**File**: `automation-state-machine.js`

Manages automation flow with clear state transitions:
```
IDLE → EXPANDING_OVERVIEW → EXPANDING_SOURCES → SENDING_WEBHOOK → COMPLETE
```

**Why**: Replaced callback-based system to prevent race conditions and infinite loops.

#### 2. Circuit Breaker Pattern (v1.0.7+)

**File**: `automation-circuit-breaker.js`

Protects against cascading failures:
- Tracks failure counts per module
- Opens circuit after threshold (2-3 failures)
- Auto-recovery with timeout (30-60s)

**Why**: Prevents infinite button clicking and DOM manipulation loops.

#### 3. Singleton Pattern

**Usage**: Each module class is instantiated once in `content.js` constructor

```javascript
class AIOverviewExtractor {
    constructor() {
        this.settingsManager = new SettingsManager();        // Single instance
        this.webhookManager = new WebhookManager();          // Single instance
        this.autoExpanderOverviews = new AutoExpanderOverviews(this.settingsManager);
        // ...
    }
}
```

#### 4. Observer Pattern

**Usage**:
- `MutationObserver` for DOM changes
- State machine callbacks for state transitions
- Settings change listeners between popup and content scripts

#### 5. Strategy Pattern

**File**: `container-detection-manager.js`

Multiple detection strategies with fallbacks:
1. Primary: `#m-x-content` selector
2. Fallback: `[data-attrid="AIOverview"]`
3. Universal: Text-based content detection

---

## Development Workflow

### Setting Up Development Environment

1. **Clone Repository**
   ```bash
   git clone https://github.com/romek-rozen/ai-overview-extractor
   cd ai-overview-extractor
   ```

2. **Load in Chrome**
   - Navigate to `chrome://extensions/`
   - Enable "Developer mode" (top-right toggle)
   - Click "Load unpacked"
   - Select the `ai-overview-extractor/` directory

3. **Load in Firefox**
   - Navigate to `about:debugging`
   - Click "This Firefox"
   - Click "Load Temporary Add-on..."
   - Select `manifest.json` file

4. **Open DevTools**
   - For content scripts: Right-click on page → "Inspect" → Console tab
   - For popup: Right-click extension icon → "Inspect popup"
   - For background: Go to extension details → "Inspect views: service worker"

### Making Changes

#### Typical Development Cycle

1. **Edit Source Files**
   - Make changes to `.js` files in `src/` directory
   - Update `styles.css` for UI changes

2. **Reload Extension**
   - Chrome: Go to `chrome://extensions/` → Click "Reload" on extension
   - Firefox: Go to `about:debugging` → Click "Reload" on extension

3. **Test Changes**
   - Navigate to Google Search: `https://www.google.com/search?q=diabetes`
   - Open DevTools Console
   - Look for `[Module Name]` prefixed log messages
   - Test all affected features

4. **Check Console Logs**
   - All modules use consistent logging format: `[ModuleName] Message`
   - Example: `[AutoExpanderSources] Sources expansion started`

### Common Development Commands

**Debugging in Console**:
```javascript
// Check if AI Overview container exists
document.querySelector('#m-x-content')

// Get current settings
chrome.storage.local.get('ai-overview-settings', console.log)

// Get saved webhook URL
chrome.storage.local.get('ai-overview-webhook-url', console.log)

// Check state machine status (if exposed)
// Note: May need to add global reference for debugging
```

---

## Code Conventions

### Naming Conventions

```javascript
// Classes: PascalCase
class SettingsManager { }
class AutoExpanderOverviews { }

// Methods & Variables: camelCase
async getSettings() { }
const webhookManager = new WebhookManager();

// Constants: UPPER_SNAKE_CASE
const DEFAULT_TIMEOUT = 5000;
const STORAGE_KEY = 'ai-overview-settings';

// Private methods/properties: Prefix with underscore (convention only)
_internalMethod() { }
this._privateProperty = value;
```

### Module Structure Pattern

Every module follows this structure:

```javascript
/**
 * Brief description of module purpose
 */
class ModuleName {
    constructor(dependencies) {
        // Initialize properties
        this.dependency = dependency;
        this.config = { };

        // Initialize state
        this.isReady = false;

        console.log('[ModuleName] Initialized');
    }

    /**
     * Main public method
     * @param {Type} param - Description
     * @returns {Promise<Type>} - Description
     */
    async mainMethod(param) {
        try {
            console.log('[ModuleName] Operation started');

            // Main logic
            const result = await this._internalOperation();

            console.log('[ModuleName] Operation completed');
            return { success: true, data: result };

        } catch (error) {
            console.error('[ModuleName] Error:', error);
            return { success: false, error: error.message };
        }
    }

    /**
     * Internal helper method
     */
    _internalOperation() {
        // Implementation
    }
}
```

### Error Handling Pattern

**Always use try-catch for async operations**:

```javascript
async someMethod() {
    try {
        const result = await riskyOperation();
        console.log('[ModuleName] Success message');
        return { success: true, data: result };
    } catch (error) {
        console.error('[ModuleName] Descriptive error:', error);
        return { success: false, error: error.message };
    }
}
```

### Console Logging Standards

**Format**: `[ModuleName] Description`

```javascript
console.log('[AIOverviewExtractor] Initializing...');
console.log('[SettingsManager] Settings loaded:', settings);
console.warn('[AutoWebhook] Webhook URL not configured');
console.error('[WebhookManager] Request failed:', error);
```

**Why**: Makes it easy to filter logs by module in DevTools Console

### Async/Await vs Promises

**ALWAYS use async/await** - Do NOT use `.then()` chains:

```javascript
// ✅ CORRECT
async function fetchData() {
    const settings = await this.settingsManager.getSettings();
    const result = await this.processSettings(settings);
    return result;
}

// ❌ WRONG - Don't use promise chains
function fetchData() {
    return this.settingsManager.getSettings()
        .then(settings => this.processSettings(settings))
        .then(result => result);
}
```

### DOM Selector Conventions

```javascript
// AI Overview container
const container = document.querySelector('#m-x-content');

// Expansion button - IMPORTANT: Use *= for jsaction
const expandButton = element.querySelector('[jsaction*="trigger"]');

// Sources container
const sourcesContainer = container.querySelector('div[style*="height: 100%"]');

// Hidden elements to remove
const hiddenElements = container.querySelectorAll('[style*="display:none"]');

// MSC (Most Shared Content) elements to remove
const mscElements = container.querySelectorAll('[data-subtree="msc"]');
```

**IMPORTANT**: Google uses dynamic `jsaction` attributes. Always use `*=` (contains) instead of `^=` (starts with) or `$=` (ends with).

---

## Common Tasks

### Adding a New Feature

#### Example: Add New Auto-Expansion Option

1. **Add Setting to SettingsManager**

   Edit `src/settings-manager.js`:
   ```javascript
   this.defaultSettings = {
       autoExpandOverviews: false,
       autoExpandSources: false,
       autoSendWebhook: false,
       autoExpandImages: false  // NEW
   };
   ```

2. **Create Module File** (if needed)

   Create `src/auto-expander-images.js`:
   ```javascript
   class AutoExpanderImages {
       constructor(settingsManager) {
           this.settingsManager = settingsManager;
           console.log('[AutoExpanderImages] Initialized');
       }

       async expandImages() {
           const settings = await this.settingsManager.getSettings();
           if (!settings.autoExpandImages) {
               return { success: false, reason: 'disabled' };
           }

           // Implementation
       }
   }
   ```

3. **Add to manifest.json**

   ```json
   "js": [
       // ... other files
       "src/auto-expander-images.js",
       "src/content.js"
   ]
   ```

4. **Integrate in content.js**

   ```javascript
   constructor() {
       // ...
       this.autoExpanderImages = new AutoExpanderImages(this.settingsManager);
   }
   ```

5. **Add UI Toggle in Popup**

   Edit `src/popup.html`:
   ```html
   <div class="setting-item">
       <label for="autoExpandImages">Auto expand images</label>
       <input type="checkbox" id="autoExpandImages">
   </div>
   ```

   Edit `src/popup.js`:
   ```javascript
   setupEventListeners() {
       // ...existing listeners
       document.getElementById('autoExpandImages')
           .addEventListener('change', (e) => {
               this.handleSettingChange('autoExpandImages', e.target.checked);
           });
   }
   ```

6. **Test Thoroughly**
   - Load extension in dev mode
   - Open popup, toggle new setting
   - Check chrome.storage in DevTools
   - Test on Google Search
   - Verify console logs

### Modifying Extraction Logic

**Files to modify**: `src/content-extractor.js`

Example: Change how titles are extracted from sources:

```javascript
// In ContentExtractor class
extractSources(container) {
    // ... existing code

    sources.forEach(link => {
        const href = link.href;
        const cleanUrl = this.cleanGoogleUrl(href);

        // MODIFY THIS PART
        let title = link.textContent.trim();
        if (!title) {
            // Fallback to hostname
            title = new URL(cleanUrl).hostname;
        }

        // Add custom processing
        title = this._customTitleProcessing(title);

        // ... rest of code
    });
}

_customTitleProcessing(title) {
    // Your custom logic
    return title;
}
```

### Changing UI/Styling

**Files to modify**:
- In-page modal: `styles.css`
- Extension popup: `src/popup.css`

**Example**: Change modal background color:

```css
/* In styles.css */
.ai-extractor-modal {
    background: #1a1a1a;  /* Changed from white */
    color: #ffffff;       /* Add contrast */
}
```

**IMPORTANT**: After CSS changes:
1. Reload extension
2. Hard refresh Google Search page (Ctrl+Shift+R)
3. Clear browser cache if changes don't appear

### Adding a New DOM Selector Fallback

**File**: `src/container-detection-manager.js`

```javascript
async detectContainer() {
    // Try primary selector
    let container = document.querySelector('#m-x-content');
    if (container) return container;

    // Try fallback 1
    container = document.querySelector('[data-attrid="AIOverview"]');
    if (container) return container;

    // ADD NEW FALLBACK
    container = document.querySelector('.ai-overview-new-class');
    if (container) return container;

    return null;
}
```

---

## Testing & Debugging

### Testing Checklist

Before committing changes, test:

- [ ] **Auto-expand overviews** - Verify collapsed AI Overviews expand automatically
- [ ] **Auto-expand sources** - Check source lists expand (look for "Show all" buttons)
- [ ] **Manual extraction** - Click "Extract to Markdown" button
- [ ] **Markdown generation** - Verify content is properly formatted
- [ ] **Source extraction** - Check all sources are captured with clean URLs
- [ ] **Webhook configuration** - Test saving, loading, and sending webhooks
- [ ] **Settings persistence** - Toggle settings in popup, verify they persist
- [ ] **Cross-browser** - Test in both Chrome AND Firefox
- [ ] **Console errors** - No errors in console during normal operation
- [ ] **Edge cases** - Test with queries that have/don't have AI Overviews

### Test Queries

Use these Google searches for testing:

```
https://www.google.com/search?q=diabetes
https://www.google.com/search?q=machine+learning
https://www.google.com/search?q=climate+change
https://www.google.com/search?q=python+programming
https://www.google.com/search?q=keto+diet
```

**Note**: AI Overviews may not appear for all queries. Google's AI Overview availability varies by region, language, and query.

### Debugging Techniques

#### 1. Console Filtering

In DevTools Console:
- Filter by module: Type `[AutoExpander` to see only auto-expansion logs
- Clear console before action to isolate relevant logs
- Enable "Preserve log" to keep logs across page navigations

#### 2. Breakpoint Debugging

Set breakpoints in DevTools:
- Open Sources tab
- Find extension files under `Content scripts` or `chrome-extension://`
- Set breakpoint at start of method you want to debug
- Trigger action (e.g., click button)
- Step through code with F10 (step over) and F11 (step into)

#### 3. Inspect Element

- Right-click AI Overview section → "Inspect"
- Verify selectors match actual DOM structure
- Check for dynamic attributes (especially `jsaction`)

#### 4. Network Tab

- Monitor webhook requests in Network tab
- Filter by `Fetch/XHR`
- Check request payload, response status
- Look for CORS errors (should not occur with proper webhook URLs)

#### 5. Extension Reload

After code changes, **always reload extension**:
- Chrome: `chrome://extensions/` → Reload button
- Firefox: `about:debugging` → Reload button
- Then **hard refresh** the Google Search page (Ctrl+Shift+R)

### Common Debugging Scenarios

#### Problem: Button doesn't appear

```javascript
// Check in console:
document.querySelector('#m-x-content')  // Should return element if AI Overview exists

// Check logs:
// Look for "[AIOverviewExtractor] Container found"
// Look for "[AIOverviewExtractor] Adding button"
```

#### Problem: Auto-expansion not working

```javascript
// Check settings:
chrome.storage.local.get('ai-overview-settings', console.log)

// Verify setting is true:
// { autoExpandOverviews: true }

// Check logs:
// "[AutoExpanderOverviews] Starting expansion"
// "[AutoExpanderOverviews] Expansion complete"
```

#### Problem: Webhook not sending

```javascript
// Check webhook URL:
chrome.storage.local.get('ai-overview-webhook-url', console.log)

// Test webhook manually:
const wm = new WebhookManager();
await wm.testWebhook('http://localhost:5678/webhook/test');

// Check Network tab for request details
```

---

## Git & Deployment

### Branch Strategy

- **Main branch**: Stable releases only
- **Development**: Create feature branches from main
- **Branch naming**: Use descriptive names like `fix/auto-expand-sources` or `feature/image-extraction`

### Commit Message Format

Follow this pattern:

```
<type>: <description>

[optional body]

[optional footer]
```

**Types**:
- `feat:` - New feature
- `fix:` - Bug fix
- `refactor:` - Code restructuring without behavior change
- `docs:` - Documentation changes
- `style:` - Code style changes (formatting, no logic change)
- `test:` - Adding tests
- `chore:` - Build process, dependencies

**Examples**:
```
fix: Auto-expand sources button detection with jsaction selector

Changed from ^= to *= to match dynamic Google jsaction attributes.
Fixes issue where "Show all" button wasn't being clicked.

feat: Add image auto-expansion feature

Implements automatic expansion of image carousels in AI Overview.
Includes new settings toggle and circuit breaker protection.
```

### Version Bumping Process

**When updating version**:

1. **Update manifest.json**:
   ```json
   "version": "1.0.9"
   ```

2. **Update CHANGELOG.md**:
   Add new section at top:
   ```markdown
   ## [1.0.9] - 2025-12-XX

   ### Fixed
   - Description of fixes

   ### Added
   - Description of new features
   ```

3. **Update version display** (if shown in UI):
   - `src/popup.html` - If version is displayed
   - `src/webhook-manager.js` - Update `extensionVersion` in metadata

4. **Git tag**:
   ```bash
   git tag -a v1.0.9 -m "Version 1.0.9: Description"
   git push origin v1.0.9
   ```

### Creating Release Package

**For Chrome Web Store**:
```bash
zip -r ai-overview-extractor-v1.0.9-chrome.zip . \
  -x "*.git*" "node_modules/*" ".DS_Store" "*.log" "*.md"
```

**For Firefox Add-ons**:
```bash
zip -r ai-overview-extractor-v1.0.9-firefox.zip . \
  -x "*.git*" "node_modules/*" ".DS_Store" "*.log" "*.md"
```

**Files to include**:
- `manifest.json`
- `src/` directory (all files)
- `styles.css`
- `icons/` directory
- `LICENCE`

**Files to exclude**:
- `.git/`
- `README.md` (store has separate description)
- `CHANGELOG.md`
- `AI_SUMMARY.md`
- `docs/`
- `workflows_templates/`
- Any development/testing files

---

## Important Files Reference

### Critical Files - Always Read First

1. **`manifest.json`** - Extension configuration
   - Defines permissions, content scripts, popup
   - **Script load order matters!**

2. **`CHANGELOG.md`** - Version history
   - Essential for understanding recent changes
   - Explains why certain code patterns exist

3. **`AI_SUMMARY.md`** - Technical overview
   - High-level architecture explanation
   - Module responsibilities

4. **`src/README.md`** - Source documentation
   - Detailed module documentation
   - API interfaces

### Entry Points

1. **`src/content.js`** - Main extension logic
   - Instantiates all modules
   - Coordinates automation flow
   - Handles container detection

2. **`src/popup.js`** - Settings UI
   - User-facing settings interface
   - Communicates with content scripts

### Core Modules (Read for Architecture Understanding)

1. **`src/automation-state-machine.js`** - State management
2. **`src/automation-circuit-breaker.js`** - Failure protection
3. **`src/container-detection-manager.js`** - Detection strategies

### Extraction Pipeline (Read for Data Flow)

1. **`src/extraction-orchestrator.js`** - Coordinates extraction
2. **`src/content-extractor.js`** - Extracts HTML and sources
3. **`src/markdown-generator.js`** - Converts to Markdown
4. **`src/ui-manager.js`** - Displays modal

### Configuration & Storage

1. **`src/settings-manager.js`** - Settings CRUD operations
2. **`src/webhook-manager.js`** - Webhook configuration & HTTP

---

## Gotchas & Pitfalls

### 1. Script Load Order

**Problem**: Classes instantiated before they're defined

**Solution**: Always check `manifest.json` load order. Base classes and utilities must load before consumers.

```javascript
// ❌ WRONG - content.js loads before dependencies
"js": ["src/content.js", "src/settings-manager.js"]

// ✅ CORRECT - dependencies load first
"js": ["src/settings-manager.js", "src/content.js"]
```

### 2. Dynamic Google Selectors

**Problem**: Google frequently changes DOM structure and attributes

**Solution**: Use flexible selectors with fallbacks

```javascript
// ❌ FRAGILE - Exact attribute match
button.querySelector('[jsaction="trigger.Wyhgxe"]')

// ✅ ROBUST - Contains match
button.querySelector('[jsaction*="trigger"]')
```

**Always use `*=` (contains) for Google's dynamic attributes**.

### 3. Timing Issues

**Problem**: DOM elements not ready when script executes

**Solution**: Use delays, MutationObserver, or retry logic

```javascript
// ❌ UNRELIABLE - Immediate query
const container = document.querySelector('#m-x-content');

// ✅ RELIABLE - Retry with delays
async detectContainer() {
    for (let i = 0; i < 10; i++) {
        const container = document.querySelector('#m-x-content');
        if (container) return container;
        await new Promise(resolve => setTimeout(resolve, 500));
    }
    return null;
}
```

### 4. Circuit Breaker Thresholds

**Problem**: Too low = frequent failures, too high = infinite loops

**Current settings** (tested and working):
```javascript
{
    overview: { maxFailures: 2, resetTimeout: 30000 },
    sources: { maxFailures: 3, resetTimeout: 45000 },
    webhook: { maxFailures: 2, resetTimeout: 60000 }
}
```

**Don't change these** without extensive testing.

### 5. Chrome Storage vs LocalStorage

**Problem**: Using localStorage in extension context fails

**Solution**: Always use chrome.storage.local with fallback

```javascript
// ✅ CORRECT - From settings-manager.js
if (typeof chrome !== 'undefined' && chrome.storage && chrome.storage.local) {
    await chrome.storage.local.get([this.storageKey]);
} else {
    localStorage.getItem(this.storageKey);
}
```

### 6. Infinite Loop Prevention

**Problem**: Auto-expansion triggers repeatedly

**Solution**: Use state machine and circuit breakers

```javascript
// ❌ WRONG - No state tracking
async expandSources() {
    await clickButton();
    await this.expandSources();  // Infinite recursion!
}

// ✅ CORRECT - State machine prevents re-entry
if (this.stateMachine.getCurrentState() !== 'IDLE') {
    return;  // Already processing
}
```

### 7. Console Log Removal

**Problem**: Leaving debug logs in production

**Convention**: Keep `[ModuleName]` logs for debugging but remove excessive logs

**Keep**:
```javascript
console.log('[ModuleName] Initialized');
console.log('[ModuleName] Operation completed');
console.error('[ModuleName] Error:', error);
```

**Remove before release**:
```javascript
console.log('temp debug:', someVariable);
console.log('testing 123');
```

### 8. Webhook URL Validation

**Problem**: HTTP URLs rejected (except localhost)

**Solution**: Check validation logic in webhook-manager.js

```javascript
isValidWebhookUrl(url) {
    if (!url || typeof url !== 'string') return false;

    try {
        const urlObj = new URL(url);
        // Allow http only for localhost
        if (urlObj.protocol === 'http:' && urlObj.hostname !== 'localhost') {
            return false;
        }
        return true;
    } catch {
        return false;
    }
}
```

### 9. Settings Not Persisting

**Problem**: Settings reset on extension reload

**Cause**: Not using `await` when saving settings

```javascript
// ❌ WRONG - Fire and forget
this.settingsManager.saveSettings(settings);

// ✅ CORRECT - Wait for save
await this.settingsManager.saveSettings(settings);
```

### 10. Modal Z-Index Issues

**Problem**: Modal appears behind Google's UI elements

**Solution**: Use high z-index in styles.css

```css
.ai-extractor-overlay {
    z-index: 999999;  /* Very high to ensure it's on top */
}
```

---

## Quick Reference: Key Selectors

```javascript
// AI Overview container (primary)
const container = document.querySelector('#m-x-content');

// AI Overview by attribute (fallback)
const container = document.querySelector('[data-attrid="AIOverview"]');

// Collapsed overview expansion button
const expandBtn = document.querySelector('[aria-expanded="false"][aria-controls="m-x-content"]');

// Sources "Show all" button (IMPORTANT: use *= not ^=)
const sourcesBtn = element.querySelector('[jsaction*="trigger"]');

// Sources container
const sourcesContainer = container.querySelector('div[style*="height: 100%"]');

// Source links list
const sourcesList = sourcesContainer.querySelector('ul[class]');

// MSC elements to remove
const mscElements = container.querySelectorAll('[data-subtree="msc"]');

// Hidden elements to remove
const hiddenElements = container.querySelectorAll('[style*="display:none"]');
```

---

## Quick Reference: Storage Keys

```javascript
// Settings object
const SETTINGS_KEY = 'ai-overview-settings';

// Webhook URL string
const WEBHOOK_KEY = 'ai-overview-webhook-url';

// Access patterns
chrome.storage.local.get([SETTINGS_KEY], (result) => {
    const settings = result[SETTINGS_KEY];
});

chrome.storage.local.set({ [SETTINGS_KEY]: settingsObj });
```

---

## Additional Resources

### External Documentation

- [Chrome Extension Developer Guide](https://developer.chrome.com/docs/extensions/)
- [Firefox Extension Workshop](https://extensionworkshop.com/)
- [Manifest V3 Migration](https://developer.chrome.com/docs/extensions/mv3/intro/)
- [TurndownJS Documentation](https://github.com/domchristie/turndown)

### Repository Links

- **GitHub**: https://github.com/romek-rozen/ai-overview-extractor
- **Chrome Web Store**: https://chromewebstore.google.com/detail/ai-overview-extractor/cbkdfibgmhicgnmmdanlhnebbgonhjje
- **Firefox Add-ons**: https://addons.mozilla.org/en-US/firefox/addon/ai-overview-extractor/

---

## Contact & Support

**Author**: Roman Rozenberger
- GitHub: https://github.com/romek-rozen
- Website: https://rozenberger.com

**Issues**: Report bugs and request features via GitHub Issues

---

**Last Updated**: December 6, 2025 (v1.0.8)
**Document Version**: 1.0
**Maintained By**: Roman Rozenberger

---

*This document is designed to help AI assistants understand and work effectively with the AI Overview Extractor codebase. When working on this project, always refer to this guide first for conventions, patterns, and best practices.*
