# Firefox DevTools Extension for Gemini CLI

Firefox browser automation via WebDriver BiDi. Navigate pages, fill forms, click elements, take screenshots, and monitor console/network activity.

## What's Included

This extension provides:

- **MCP Server** - Connects Gemini CLI to Firefox automation.
- **Expert Skills** - Specialized knowledge for browser automation, testing, and scraping.
- **Dedicated Agents** - Specialized sub-agents for focused E2E testing and web scraping tasks.
- **Namespaced Commands** - Direct slash commands for common tasks (`/firefox:navigate`, etc.).

## Installation

### Standard Installation
Install directly from the GitHub repository:
```bash
gemini extensions install https://github.com/mozilla/firefox-devtools-mcp
```

### Manual Installation (Development)
For local development or manual installation, clone the repository and link the directory:
```bash
git clone https://github.com/mozilla/firefox-devtools-mcp
cd firefox-devtools-mcp
gemini extensions link plugins/gemini/firefox-devtools
```

## Updates

### Automatic Updates
To enable automatic updates during installation:
```bash
gemini extensions install https://github.com/mozilla/firefox-devtools-mcp --auto-update
```

### Manual Updates
To update an already installed extension:
```bash
gemini extensions update firefox-devtools
```
*Note: Extensions installed via `gemini extensions link` do not need to be updated, as they point directly to your local files.*

## Commands

### /firefox:navigate
Navigate to a URL and take a DOM snapshot:
```
/firefox:navigate https://example.com
```

### /firefox:screenshot
Capture the current page or a specific element:
```
/firefox:screenshot       # Full page
/firefox:screenshot e15   # Specific element
```

### /firefox:debug
Show console errors and failed network requests:
```
/firefox:debug console
/firefox:debug network
```

## Agents & Delegation

Gemini CLI uses the `@` symbol for agent delegation. Tasks are automatically delegated to relevant agents, but you can be explicit to guide the model:

```
@e2e-tester Test the login flow on https://app.example.com
@web-scraper Extract product prices from https://shop.example.com 
```

> **Note:** Since Gemini CLI bundles a `chrome-devtools-mcp` by default, always specify "Firefox" in your prompts if you want to ensure this extension is used.

## Skill Activation

The extension includes a `browser-automation` skill. While the model usually activates this automatically when needed, you can prime the session by asking:
*"Activate the browser-automation skill and navigate to example.com"*

## Key Workflow

1. `take_snapshot` - Creates DOM snapshot with UIDs (e.g., `e42`)
2. Interact using UIDs - `click_by_uid`, `fill_by_uid`, etc.
3. Re-snapshot after DOM changes

## Requirements

- Firefox 120+
- Node.js 20.19.0+

## Links

- [Repository](https://github.com/mozilla/firefox-devtools-mcp)
- [npm](https://www.npmjs.com/package/firefox-devtools-mcp)
