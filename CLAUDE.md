# CLAUDE.md - AI Assistant Development Guide

**Document Purpose:** Guide AI assistants (Claude, GPT, etc.) in understanding and contributing to the MCP-Server-Playwright codebase.

**Last Updated:** 2025-01-17
**Repository:** https://github.com/Automata-Labs-team/MCP-Server-Playwright

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Codebase Structure](#2-codebase-structure)
3. [Key Technologies & Dependencies](#3-key-technologies--dependencies)
4. [Architecture Patterns](#4-architecture-patterns)
5. [Development Workflows](#5-development-workflows)
6. [Code Conventions](#6-code-conventions)
7. [Testing Strategy](#7-testing-strategy)
8. [Common Tasks](#8-common-tasks)
9. [Debugging Guide](#9-debugging-guide)
10. [Important Considerations](#10-important-considerations)

---

## 1. Project Overview

### What This Project Does
MCP-Server-Playwright is a **Model Context Protocol (MCP) server** that provides browser automation capabilities to Large Language Models. It acts as a bridge between LLMs (like Claude) and web browsers, enabling AI assistants to:

- Navigate web pages
- Interact with DOM elements (click, fill, select, hover)
- Capture screenshots
- Execute JavaScript in browser context
- Monitor browser console output

### Architecture at a Glance
```
┌─────────────┐
│ LLM Client  │ (Claude Desktop, etc.)
│  (Claude)   │
└──────┬──────┘
       │ MCP Protocol (stdio)
       │
┌──────▼───────────────────┐
│  MCP Server              │
│  (index.ts)              │
│  ┌─────────────────────┐ │
│  │ Request Handlers    │ │
│  │ - ListTools         │ │
│  │ - CallTool          │ │
│  │ - ListResources     │ │
│  │ - ReadResource      │ │
│  └─────────┬───────────┘ │
│            │             │
│  ┌─────────▼───────────┐ │
│  │ Browser Manager     │ │
│  │ - ensureBrowser()   │ │
│  │ - handleToolCall()  │ │
│  └─────────┬───────────┘ │
└────────────┼─────────────┘
             │
    ┌────────▼────────┐
    │   Playwright    │
    │   (Firefox)     │
    └─────────────────┘
```

### Project Status
- **Version:** 1.2.1 (stable)
- **Status:** Production-ready with known limitations
- **Test Coverage:** ❌ None (critical gap)
- **Platform Support:** Windows, macOS, Docker (Linux manual setup)

---

## 2. Codebase Structure

### File Organization

```
MCP-Server-Playwright/
│
├── index.ts                     # ⚡ MAIN SOURCE FILE (758 lines)
│   ├── Enums & Constants        # Lines 22-156
│   │   ├── ToolName enum        # Tool identifiers
│   │   └── TOOLS array          # Tool definitions with schemas
│   │
│   ├── Global State             # Lines 158-162
│   │   ├── browser: Browser     # Playwright browser instance
│   │   ├── page: Page           # Current page instance
│   │   ├── consoleLogs[]        # Console output buffer
│   │   └── screenshots Map      # Screenshot storage
│   │
│   ├── Core Functions           # Lines 164-650
│   │   ├── ensureBrowser()      # Browser lifecycle manager
│   │   ├── handleToolCall()     # Tool execution dispatcher
│   │   └── checkPlatformAndInstall()  # Auto-installer
│   │
│   ├── MCP Server Setup         # Lines 652-720
│   │   ├── runServer()          # Server initialization
│   │   ├── ListToolsRequestHandler
│   │   ├── CallToolRequestHandler
│   │   ├── ListResourcesRequestHandler
│   │   └── ReadResourceRequestHandler
│   │
│   └── CLI Entry Point          # Lines 722-758
│       └── yargs command parser
│
├── package.json                 # NPM configuration
├── tsconfig.json               # TypeScript config (strict mode, ES2022)
├── Dockerfile                  # Multi-stage container build
├── smithery.yaml              # Deployment config
├── README.md                  # User documentation
├── CHANGELOG.md              # Version history
├── UPDATES.md                # Status report (this document's companion)
└── .github/workflows/         # CI/CD automation
    ├── npm-publish.yml        # Automated publishing
    └── release.yml           # Release automation
```

### Single-File Architecture
**Important:** This project uses a **monolithic single-file design** (`index.ts`). All functionality is in one file for simplicity, but this creates maintenance challenges.

**When modifying code:**
- Understand the entire flow before making changes
- Changes can have cascading effects
- Test thoroughly (once tests exist)

---

## 3. Key Technologies & Dependencies

### Runtime Dependencies

#### @modelcontextprotocol/sdk (v0.5.0)
**Purpose:** MCP protocol implementation
**Key Imports:**
```typescript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import {
  CallToolRequestSchema,
  ListResourcesRequestSchema,
  ListToolsRequestSchema,
  ReadResourceRequestSchema,
} from "@modelcontextprotocol/sdk/types.js";
```

**Usage:**
- Server initialization
- Request schema validation
- stdio transport for communication

#### playwright (^1.48.0)
**Purpose:** Browser automation
**Configuration:**
- **Browser:** Firefox (`playwright.firefox`)
- **Mode:** Non-headless (`headless: false`)
- **Reason:** Visibility for debugging

**Key Usage:**
```typescript
import playwright, { Browser, Page } from "playwright";

const browser = await playwright.firefox.launch({ headless: false });
const page = await browser.newPage();
```

#### yargs (^17.7.2)
**Purpose:** CLI argument parsing
**Usage:** Installation command (`npx @automatalabs/mcp-server-playwright install`)

### Development Dependencies

- **typescript (^5.6.2):** Type checking and compilation
- **@types/node (^22.10.2):** Node.js type definitions
- **@types/yargs (^17.0.33):** Yargs type definitions
- **shx (^0.3.4):** Cross-platform shell commands

### Build Configuration

**TypeScript (tsconfig.json):**
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "outDir": "./dist",
    "strict": true,
    "esModuleInterop": true
  }
}
```

**Package.json Scripts:**
```json
{
  "build": "tsc && shx chmod +x dist/*.js",
  "prepare": "npm run build",
  "watch": "tsc --watch"
}
```

---

## 4. Architecture Patterns

### Model Context Protocol (MCP) Pattern

#### Request Flow
```
1. Client sends MCP request via stdio
2. Server receives request (StdioServerTransport)
3. Request handler validates against schema
4. Handler executes business logic
5. Response sent back via stdio
6. Client processes response
```

#### Request Types Implemented

**1. ListToolsRequest**
- Returns array of 10 available browser automation tools
- Each tool includes name, description, and JSON schema

**2. CallToolRequest**
- Receives tool name and arguments
- Dispatches to `handleToolCall()` function
- Returns `CallToolResult` with content array

**3. ListResourcesRequest**
- Returns available resources (console logs, screenshots)
- Updates dynamically as new resources are created

**4. ReadResourceRequest**
- Returns specific resource content
- Supports text (console logs) and images (screenshots)

### Browser Lifecycle Pattern

#### Lazy Initialization
Browser is created on first use, not at server startup:

```typescript
async function ensureBrowser() {
  if (!browser) {
    browser = await playwright.firefox.launch({ headless: false });
  }
  if (!page) {
    page = await browser.newPage();
    // Set up console monitoring
    page.on('console', (msg) => {
      consoleLogs.push(`[${msg.type()}] ${msg.text()}`);
      // Notify MCP clients of resource update
      server.notification({
        method: "notifications/resources/list_changed",
      });
    });
  }
  return page;
}
```

**Why Lazy Init?**
- Faster startup time
- Browser only launches when needed
- Reduces resource usage if no tools called

**⚠️ Issue:** No cleanup mechanism. Browser runs until process terminates.

### Tool Execution Pattern

#### Central Dispatcher with Retry Logic
```typescript
async function handleToolCall(
  name: ToolName,
  args: any
): Promise<CallToolResult> {
  const page = await ensureBrowser();

  try {
    // Tool-specific logic
    switch (name) {
      case ToolName.BrowserClick:
        await page.click(args.selector);
        break;
      // ... other cases
    }
  } catch (error) {
    // Smart retry for strict mode violations
    if ((error as Error).message.includes("strict mode violation")) {
      // Retry with .first() to select first matching element
      // ... retry logic
    }
    throw error;
  }

  return {
    content: [{ type: "text", text: "Success" }]
  };
}
```

**Retry Logic:** Playwright's "strict mode" requires unique selectors. If multiple elements match, the server automatically retries with `.first()`.

### Resource Management Pattern

#### Dynamic Resource Lists
Resources are created dynamically as tools execute:

```typescript
// Console logs always available
const resources = [{
  uri: "console://logs",
  mimeType: "text/plain",
  name: "Browser console logs"
}];

// Screenshots added as they're captured
screenshots.forEach((data, name) => {
  resources.push({
    uri: `screenshot://${name}`,
    mimeType: "image/png",
    name: `Screenshot: ${name}`
  });
});
```

**⚠️ Issue:** No size limits. Resources grow unbounded.

---

## 5. Development Workflows

### Local Development Setup

#### Prerequisites
```bash
# Node.js 20.16.0 (check .nvmrc)
nvm use

# Install dependencies
npm install

# Build TypeScript
npm run build

# Watch mode for development
npm run watch
```

#### Testing Locally
```bash
# Build first
npm run build

# Run directly
node dist/index.js

# Or via NPX
npx .
```

**Connect to Claude Desktop:**
Edit `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS):
```json
{
  "mcpServers": {
    "playwright": {
      "command": "node",
      "args": ["/absolute/path/to/MCP-Server-Playwright/dist/index.js"]
    }
  }
}
```

### Build & Release Process

#### Conventional Commits
This project uses **conventional commits** for automated changelog generation:

```bash
# Feature
git commit -m "feat: add new browser tool"

# Bug fix
git commit -m "fix: resolve memory leak in console logs"

# Breaking change
git commit -m "feat!: change tool argument format"

# Other types
git commit -m "docs: update README"
git commit -m "chore: update dependencies"
git commit -m "refactor: split index.ts into modules"
```

#### Automated Release Flow
1. Push commits to main branch
2. GitHub Actions detects commit types
3. Conventional changelog generates CHANGELOG.md
4. Version bumped in package.json (semver)
5. Git tag created (e.g., v1.2.2)
6. NPM package published automatically
7. GitHub release created

#### Manual Build
```bash
npm run build
# Outputs to dist/index.js
# Sets executable permissions automatically
```

### Docker Development

#### Build Container
```bash
docker build -t mcp-playwright .
```

#### Run Container
```bash
docker run -i mcp-playwright
```

**Multi-stage Build:**
- **Builder:** Installs deps, compiles TypeScript
- **Release:** Minimal Node 20-slim image with built artifacts

---

## 6. Code Conventions

### TypeScript Style

#### Strict Mode Enabled
```typescript
// All code must satisfy:
// - No implicit any
// - Strict null checks
// - No unused locals
// - No fallthrough cases
```

#### Enum Usage
Always use the `ToolName` enum, never raw strings:

```typescript
// ✅ Good
case ToolName.BrowserClick:
  await page.click(args.selector);
  break;

// ❌ Bad
case "browser_click":
  await page.click(args.selector);
  break;
```

#### Async/Await Pattern
All async functions use async/await (no `.then()` chains):

```typescript
// ✅ Good
async function example() {
  const page = await ensureBrowser();
  await page.click('.button');
  return result;
}

// ❌ Bad
function example() {
  return ensureBrowser()
    .then(page => page.click('.button'))
    .then(result => result);
}
```

### Error Handling

#### Try-Catch Wrapper
Every tool handler wrapped in try-catch:

```typescript
try {
  // Tool logic
  await page.click(args.selector);
  return {
    content: [{ type: "text", text: "Clicked successfully" }]
  };
} catch (error) {
  return {
    content: [{
      type: "text",
      text: `Error: ${error instanceof Error ? error.message : String(error)}`
    }],
    isError: true
  };
}
```

#### User-Friendly Messages
Errors converted to user-readable text:

```typescript
// Return format for errors
return {
  content: [{
    type: "text",
    text: "Error clicking element: Element not found"
  }],
  isError: true
};
```

### Naming Conventions

#### Variables
- `camelCase` for variables and functions
- `UPPER_CASE` for constants
- Descriptive names (no single letters except loop indices)

#### Functions
- Verb-based names: `ensureBrowser()`, `handleToolCall()`
- Async functions prefixed naturally: `async function launchBrowser()`

#### Types
- PascalCase for enums: `ToolName`
- Import types from libraries: `Browser`, `Page` from Playwright

---

## 7. Testing Strategy

### Current State: ❌ No Tests

**This is a critical gap.** The project has zero test coverage.

### Recommended Testing Approach

#### Test Framework: Vitest
**Why Vitest:**
- Fast, modern test runner
- TypeScript support out of the box
- Compatible with ES modules
- Great developer experience

**Setup:**
```bash
npm install -D vitest @vitest/ui
```

**Configuration (vitest.config.ts):**
```typescript
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    globals: true,
    environment: 'node',
  },
});
```

#### Test Structure

**Directory Layout:**
```
test/
├── unit/
│   ├── tools.test.ts           # Unit tests for tool handlers
│   ├── browser.test.ts         # Browser management tests
│   └── utils.test.ts           # Utility function tests
├── integration/
│   ├── mcp-protocol.test.ts    # MCP request/response tests
│   └── browser-automation.test.ts  # End-to-end browser tests
└── fixtures/
    └── mock-data.ts            # Test data and mocks
```

#### Example Unit Test

```typescript
// test/unit/tools.test.ts
import { describe, it, expect, beforeEach, afterEach } from 'vitest';
import { handleToolCall, ToolName } from '../../index.js';

describe('handleToolCall', () => {
  it('should navigate to URL', async () => {
    const result = await handleToolCall(
      ToolName.BrowserNavigate,
      { url: 'https://example.com' }
    );

    expect(result.content[0].type).toBe('text');
    expect(result.content[0].text).toContain('Navigated');
  });

  it('should handle invalid URLs', async () => {
    const result = await handleToolCall(
      ToolName.BrowserNavigate,
      { url: 'not-a-url' }
    );

    expect(result.isError).toBe(true);
  });
});
```

#### Integration Test Example

```typescript
// test/integration/mcp-protocol.test.ts
import { describe, it, expect } from 'vitest';
import { Server } from "@modelcontextprotocol/sdk/server/index.js";

describe('MCP Protocol', () => {
  it('should list all tools', async () => {
    // Test ListToolsRequest
    const tools = await server.listTools();
    expect(tools).toHaveLength(10);
    expect(tools[0].name).toBe('browser_navigate');
  });
});
```

---

## 8. Common Tasks

### Adding a New Browser Tool

**Step 1: Add to ToolName Enum**
```typescript
// index.ts, line ~22
enum ToolName {
  // ... existing tools
  BrowserNewTool = "browser_new_tool"
}
```

**Step 2: Add Tool Definition**
```typescript
// index.ts, line ~36
const TOOLS: Tool[] = [
  // ... existing tools
  {
    name: ToolName.BrowserNewTool,
    description: "Description of what the tool does",
    inputSchema: {
      type: "object",
      properties: {
        param1: { type: "string", description: "Parameter description" },
        param2: { type: "number", description: "Another parameter" }
      },
      required: ["param1"]
    }
  }
];
```

**Step 3: Add Handler in handleToolCall()**
```typescript
// index.ts, inside handleToolCall() function
switch (name) {
  // ... existing cases

  case ToolName.BrowserNewTool:
    try {
      // Implement tool logic
      const result = await page.somePlaywrightMethod(args.param1);

      return {
        content: [{
          type: "text",
          text: `Tool executed: ${result}`
        }]
      };
    } catch (error) {
      return {
        content: [{
          type: "text",
          text: `Error: ${error.message}`
        }],
        isError: true
      };
    }
}
```

**Step 4: Update README**
Add usage example to README.md under "Tools" section.

**Step 5: Test**
Build and test locally with Claude Desktop.

---

### Fixing Memory Leaks

#### Console Logs Circular Buffer

**Current Issue (index.ts:~170):**
```typescript
const consoleLogs: string[] = []; // Grows unbounded
```

**Fix:**
```typescript
const MAX_CONSOLE_LOGS = 1000;
const consoleLogs: string[] = [];

function addConsoleLog(msg: string) {
  if (consoleLogs.length >= MAX_CONSOLE_LOGS) {
    consoleLogs.shift(); // Remove oldest
  }
  consoleLogs.push(msg);
}

// In ensureBrowser():
page.on('console', (msg) => {
  addConsoleLog(`[${msg.type()}] ${msg.text()}`);
  // ... notification
});
```

#### Screenshot LRU Cache

**Current Issue (index.ts:~171):**
```typescript
const screenshots = new Map<string, string>(); // Unbounded
```

**Fix Option 1 - Simple Size Limit:**
```typescript
const MAX_SCREENSHOTS = 20;
const screenshots = new Map<string, string>();

function addScreenshot(name: string, data: string) {
  if (screenshots.size >= MAX_SCREENSHOTS) {
    const firstKey = screenshots.keys().next().value;
    screenshots.delete(firstKey); // Remove oldest
  }
  screenshots.set(name, data);
}
```

**Fix Option 2 - LRU Cache (Better):**
```bash
npm install lru-cache
```

```typescript
import { LRUCache } from 'lru-cache';

const screenshots = new LRUCache<string, string>({
  max: 20, // Maximum 20 screenshots
  maxSize: 50 * 1024 * 1024, // 50MB total
  sizeCalculation: (value) => value.length,
});
```

#### Event Listener Accumulation

**Current Issue (index.ts:~185):**
```typescript
// Listener added EVERY time ensureBrowser() is called
page.on('console', (msg) => { ... });
```

**Fix:**
```typescript
let consoleListenerAdded = false;

async function ensureBrowser() {
  if (!browser) {
    browser = await playwright.firefox.launch({ headless: false });
  }
  if (!page) {
    page = await browser.newPage();
  }

  // Only add listener once
  if (!consoleListenerAdded) {
    page.on('console', (msg) => {
      addConsoleLog(`[${msg.type()}] ${msg.text()}`);
      server.notification({
        method: "notifications/resources/list_changed",
      });
    });
    consoleListenerAdded = true;
  }

  return page;
}
```

---

### Adding Browser Cleanup

**Current Issue:** Browser never closed, runs until process termination.

**Solution:** Add graceful shutdown handlers.

```typescript
// Add this near the end of index.ts

async function cleanup() {
  console.error('Shutting down gracefully...');
  try {
    if (page) {
      await page.close();
      console.error('Page closed');
    }
    if (browser) {
      await browser.close();
      console.error('Browser closed');
    }
  } catch (error) {
    console.error('Error during cleanup:', error);
  }
}

// Handle process termination signals
process.on('SIGINT', async () => {
  await cleanup();
  process.exit(0);
});

process.on('SIGTERM', async () => {
  await cleanup();
  process.exit(0);
});

// Handle uncaught errors
process.on('uncaughtException', async (error) => {
  console.error('Uncaught exception:', error);
  await cleanup();
  process.exit(1);
});
```

---

### Modularizing the Codebase

**Goal:** Split `index.ts` (758 lines) into logical modules.

**Recommended Structure:**
```
src/
├── index.ts                    # Entry point & CLI
├── server/
│   ├── index.ts               # MCP server setup
│   └── handlers.ts            # Request handlers
├── browser/
│   ├── manager.ts             # ensureBrowser(), cleanup()
│   └── state.ts               # Global state management
├── tools/
│   ├── index.ts               # Tool definitions
│   ├── navigation.ts          # browser_navigate
│   ├── interaction.ts         # click, fill, select, hover
│   ├── screenshot.ts          # browser_screenshot
│   └── evaluate.ts            # browser_evaluate
├── resources/
│   ├── console.ts             # Console log resource
│   └── screenshots.ts         # Screenshot resource
└── types/
    └── index.ts               # Shared types and enums
```

**Migration Steps:**
1. Create `src/` directory
2. Extract enums and types to `src/types/index.ts`
3. Extract browser management to `src/browser/manager.ts`
4. Extract tool handlers to `src/tools/*.ts`
5. Extract MCP server setup to `src/server/index.ts`
6. Update `index.ts` to import and wire everything
7. Update `tsconfig.json` to use `src/` as root
8. Update build scripts
9. Test thoroughly

---

## 9. Debugging Guide

### Common Issues

#### Issue 1: "Browser not launching"

**Symptoms:**
- Tool calls fail with "Browser not initialized"
- No browser window appears

**Causes:**
- Playwright not installed: `npx playwright install firefox`
- Permission issues on Linux
- Missing dependencies

**Solution:**
```bash
# Install Playwright browsers
npx playwright install firefox

# Install system dependencies (Linux)
npx playwright install-deps firefox
```

---

#### Issue 2: "Strict mode violation"

**Symptoms:**
```
Error: strict mode violation: selector "button" resolved to 5 elements
```

**Cause:** Playwright requires unique selectors. Multiple elements match.

**Built-in Fix:** The code automatically retries with `.first()`:
```typescript
if ((error as Error).message.includes("strict mode violation")) {
  // Retry with .first()
  await page.locator(args.selector).first().click();
}
```

**Better Solution:** Use more specific selectors:
```javascript
// ❌ Bad (multiple matches)
{ "selector": "button" }

// ✅ Good (unique)
{ "selector": "#submit-button" }
{ "selector": "button[type='submit']" }
{ "selector": "button:has-text('Submit')" }
```

---

#### Issue 3: "Screenshots not showing in Claude"

**Symptoms:**
- `browser_screenshot` succeeds but image not displayed

**Cause:** Screenshot not properly stored or resource URI incorrect.

**Debug Steps:**
1. Check screenshot was stored:
   ```typescript
   console.error(`Screenshots in memory: ${screenshots.size}`);
   ```

2. Verify resource URI:
   ```typescript
   console.error(`Screenshot URI: screenshot://${name}`);
   ```

3. Check Base64 encoding:
   ```typescript
   console.error(`Screenshot size: ${data.length} bytes`);
   ```

---

#### Issue 4: "Memory usage growing"

**Symptoms:**
- Node process memory increases over time
- Eventually crashes with OOM error

**Cause:** Memory leaks (console logs, screenshots, event listeners)

**Solution:** See [Fixing Memory Leaks](#fixing-memory-leaks) section.

---

### Debugging Tools

#### Enable Playwright Debug Mode
```bash
DEBUG=pw:api node dist/index.js
```

#### Enable MCP SDK Debug
```bash
DEBUG=mcp:* node dist/index.js
```

#### Console Logging
The code uses `console.error()` for debug output (stdout used for MCP protocol):

```typescript
console.error('Browser initialized');
console.error(`Screenshot captured: ${name}`);
console.error(`Tool called: ${name}`);
```

**View logs:**
```bash
# In Claude Desktop, logs appear in Developer Tools console
# Or check:
# macOS: ~/Library/Logs/Claude/mcp*.log
# Windows: %APPDATA%\Claude\logs\mcp*.log
```

---

## 10. Important Considerations

### Security Concerns

#### JavaScript Execution Risk
The `browser_evaluate` tool executes arbitrary JavaScript:

```typescript
case ToolName.BrowserEvaluate:
  const result = await page.evaluate(args.script);
```

**Risks:**
- XSS vulnerabilities if MCP client compromised
- Data exfiltration
- Malicious code execution

**Mitigations Needed:**
- Sandbox JavaScript execution (VM module)
- Content Security Policy enforcement
- Input validation and sanitization
- Rate limiting
- Audit logging

**Current Status:** ⚠️ No sandboxing implemented

---

### Performance Considerations

#### Browser Startup Time
- **First tool call:** ~2-3 seconds (browser launch)
- **Subsequent calls:** <100ms (browser reused)

**Optimization:**
- Keep browser alive between calls (current behavior)
- Consider browser pool for concurrent requests (future)

#### Memory Usage
- **Base:** ~100MB (Node + Playwright)
- **Per page:** ~50-100MB
- **Screenshots:** ~500KB-2MB each (Base64)

**Without limits:** Memory grows unbounded

---

### Platform-Specific Notes

#### macOS
- Auto-install: ✅ Works
- Config path: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Browser: ✅ Firefox works well

#### Windows
- Auto-install: ✅ Works
- Config path: `%APPDATA%\Claude\claude_desktop_config.json`
- Browser: ✅ Firefox works well

#### Linux
- Auto-install: ❌ Not supported
- Manual setup required
- xvfb support attempted and reverted (v1.2.0 → v1.2.1)
- **Workaround:** Use Docker

---

### Dependency Management

#### NPM vs Yarn vs Bun
All three package managers supported:
- `yarn.lock` present
- `bun.lockb` present
- NPM works without lock file

**Recommendation:** Use NPM for consistency with CI/CD.

#### Playwright Version Pinning
```json
"playwright": "^1.48.0"
```

**Note:** Caret (`^`) allows minor updates. Consider exact pinning for stability:
```json
"playwright": "1.48.0"
```

---

### Git & Version Control

#### Branch Strategy
- **main:** Production releases only
- **feature branches:** Development work
- **PR required:** All changes reviewed

#### Commit Message Format
**Conventional Commits Required:**
```
type(scope): description

[optional body]

[optional footer]
```

**Types:**
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation
- `chore:` Maintenance
- `refactor:` Code restructuring
- `test:` Adding tests

**Examples:**
```bash
git commit -m "feat(tools): add browser_scroll tool"
git commit -m "fix(browser): prevent event listener accumulation"
git commit -m "refactor: split index.ts into modules"
git commit -m "test: add unit tests for tool handlers"
```

---

### Contributing Guidelines (For AI Assistants)

When making changes to this codebase:

1. **Read First:** Understand the entire flow before modifying
2. **Test Locally:** Build and test with Claude Desktop
3. **Follow Conventions:** Match existing code style
4. **Document Changes:** Update README if adding features
5. **Commit Properly:** Use conventional commit format
6. **Think Modular:** Consider future modularization when adding code
7. **Memory Aware:** Consider memory implications of new features
8. **Error Handling:** Wrap all browser operations in try-catch
9. **User-Friendly:** Return helpful error messages
10. **Security-Conscious:** Validate inputs, consider sandboxing

---

### Future Roadmap

Based on UPDATES.md analysis, priority improvements:

**Immediate (Week 1):**
- [ ] Add Vitest testing framework
- [ ] Write unit tests for core functions
- [ ] Fix memory leaks (console logs, screenshots, listeners)

**Short-term (Weeks 2-4):**
- [ ] Implement browser cleanup handlers
- [ ] Add code organization (split into modules)
- [ ] Improve Linux support

**Medium-term (Months 2-3):**
- [ ] Add configuration system (browser type, headless mode)
- [ ] Implement structured logging
- [ ] Add security enhancements (sandboxing)

**Long-term (Months 4+):**
- [ ] Browser pool for concurrent sessions
- [ ] Network interception capabilities
- [ ] Request/response mocking
- [ ] Performance optimization

---

## Quick Reference

### File Locations
- Main source: `index.ts`
- Build output: `dist/index.js`
- Config: `package.json`, `tsconfig.json`
- Docs: `README.md`, `CHANGELOG.md`, `UPDATES.md`

### Key Functions
- `ensureBrowser()` - Initialize/get browser instance
- `handleToolCall()` - Execute browser tools
- `runServer()` - Start MCP server
- `checkPlatformAndInstall()` - Auto-installer

### Important Constants
- `ToolName` enum - Tool identifiers
- `TOOLS` array - Tool definitions
- Firefox browser, non-headless mode
- stdio transport for MCP

### Common Commands
```bash
npm install          # Install dependencies
npm run build       # Compile TypeScript
npm run watch       # Development mode
node dist/index.js  # Run server
```

### Debugging
```bash
DEBUG=pw:api node dist/index.js    # Playwright debug
DEBUG=mcp:* node dist/index.js     # MCP debug
```

### Resources
- MCP Docs: https://modelcontextprotocol.io
- Playwright Docs: https://playwright.dev
- Repository: https://github.com/Automata-Labs-team/MCP-Server-Playwright
- Issues: https://github.com/Automata-Labs-team/MCP-Server-Playwright/issues

---

**Document Maintainer:** Update this file when making significant architectural changes.

**Last Reviewed:** 2025-01-17
