# Figma Dev Plugin — Color Token Injection

Inject color tokens into a Figma file via a local Dev Plugin (manifest.json + code.js). Works entirely inside Figma — no CLI, no API, no MCP required. Suitable for non-coder designers.

## When to use this

| Situation | Recommended |
|-----------|-------------|
| You need to inject a color system (Untitled UI, Tailwind, Radix, custom) into a Figma file | ✅ Dev Plugin |
| You need Light/Dark mode with proper variable aliasing | ✅ Dev Plugin |
| User is a non-coder designer who can follow visual steps in Figma | ✅ Dev Plugin |
| You need to write Figma variables from Hermes (no Figma Desktop access) | ❌ Use Figma REST API (read-only) or Claude Code + Figma MCP |
| You need to bind tokens to components automatically | ❌ Must be done manually (Figma's dev plugin cannot auto-bind) |

## How it works

```
Figma Dev Plugin (local)
  ├── manifest.json          ← Plugin metadata + permissions
  └── code.js                ← Creates Variables via Figma Plugin API
       ├── Collection "Primitives"  (1 mode: Value)
       │   └── Raw hex colors (gray, brand, error, warning, success)
       └── Collection "Semantic"    (2 modes: Light / Dark)
           └── Aliases back to Primitives (background → gray/950 dark)
```

## Anatomy of code.js

### 1. Primitives — the raw color palette

```javascript
const PRIMITIVES = {
  "gray/50":  "#F9FAFB",
  "gray/100": "#F2F4F7",
  // ...
  "brand/600": "#D80822",   // ← F2Tech red
  "error/600": "#D92D20",
  // ...
};
```

Each entry becomes a **Variable** with a single mode ("Value") containing the hex color.

### 2. Semantic — the slot mapping

```javascript
const SEMANTIC = {
  "background":  ["base/white", "gray/950"],   // [Light, Dark]
  "primary":     ["brand/600",  "brand/500"],
  "foreground":  ["gray/900",   "gray/50"],
  "border":      ["gray/200",   "gray/800"],
  // ...
};
```

Each entry becomes a **Variable** with 2 modes ("Light", "Dark"), each mode is an **alias** to a primitive variable.

### 3. Variable creation

```javascript
// Primitives
const primVars = {};
for (const [name, hex] of Object.entries(PRIMITIVES)) {
  const v = figma.variables.createVariable(name, primCol, "COLOR");
  v.setValueForMode(primModeId, hexToRgb(hex));
  primVars[name] = v;
}

// Semantic (aliases)
for (const [slot, [lightRef, darkRef]] of Object.entries(SEMANTIC)) {
  const v = figma.variables.createVariable(slot, semCol, "COLOR");
  v.setValueForMode(lightId, figma.variables.createVariableAlias(primVars[lightRef]));
  v.setValueForMode(darkId, figma.variables.createVariableAlias(primVars[darkRef]));
}
```

## Typical mapping: Untitled UI → Shadcn/ui

| Shadcn slot | Light alias | Dark alias |
|---|---|---|
| background | base/white | gray/950 |
| foreground | gray/900 | gray/50 |
| primary | brand/600 | brand/500 |
| primary-foreground | base/white | base/white |
| secondary | gray/100 | gray/800 |
| muted | gray/100 | gray/800 |
| muted-foreground | gray/500 | gray/400 |
| border | gray/200 | gray/800 |
| input | gray/300 | gray/700 |
| ring | brand/500 | brand/500 |
| destructive | error/600 | error/500 |
| card | base/white | gray/900 |

## Step-by-step for non-coder designers

### 1. Prepare files

Create a folder with two files:

```
my-plugin/
├── manifest.json      ← Plugin metadata
└── code.js            ← Variable creation code
```

**manifest.json:**
```json
{
  "name": "My → Shadcn Tokens",
  "id": "my-shadcn-tokens",
  "api": "1.0.0",
  "main": "code.js",
  "editorType": ["figma"],
  "documentAccess": "dynamic-page",
  "networkAccess": { "allowedDomains": ["none"] }
}
```

### 2. Import in Figma Desktop

1. Open **Figma Desktop App** (not browser)
2. File → Open → paste your Figma file URL
3. Plugins → Development → **Import plugin from manifest…**
4. Select `manifest.json` from your folder
5. Plugin appears in list with tag "Development"

### 3. Run

1. Plugins → Development → Click your plugin name
2. Notification appears: ✓ "Đã tạo Primitives + Semantic (Light/Dark)"
3. Check result: **Local Variables** panel → 2 new collections

### 4. Customize brand color

Before running, edit `code.js` to change the `brand/…` group:

```javascript
"brand/25": "#FFF5F5",
"brand/50": "#FFE4E4",
// ...
"brand/600": "#D80822",  // ← main brand color
"brand/700": "#B0061E",
// ...
"brand/950": "#4A030D",
```

> **Tip:** Keep the same lightness progression as Untitled UI (25 = near-white, 950 = near-black). Use at least 12 steps for proper contrast hierarchy.

### 5. Re-run after changes

1. Edit `code.js` with new colors
2. In Figma: Plugins → Development → click the plugin again
3. ⚠️ This creates **DUPLICATE** collections (e.g. "Primitives 1"). Delete old ones first via Local Variables → right-click → Delete collection.

## Pitfalls

| Pitfall | Solution |
|---------|----------|
| **Duplicate collections on re-run** | Delete old collections manually before re-running, or change collection name in code |
| **MUST use Figma Desktop** | Browser-based Figma cannot import dev plugins |
| **Cannot auto-bind to components** | Variables are created but each component must be manually bound to Semantic slots |
| **No undo** | Deleting collections is destructive — test on a copy of the file first |
| **Plugin API changes** | Figma Plugin API 1.0.0 may change — keep dependencies minimal |

## Comparison with other pathways

| Pathway | Can create variables? | Requires Desktop? | For whom? |
|---------|---------------------|-------------------|-----------|
| **Figma Dev Plugin** (this) | ✅ Create + alias | ✅ Figma Desktop | Designers, non-coders |
| **Figma MCP (Official)** | ✅ Create + alias | ❌ Any | Devs with Claude Code |
| **Figma REST API** | ❌ Read only | ❌ Any | Developers, Hermes Agent |
| **Manual** | ✅ (slow) | ✅ Figma Desktop | Everyone (fallback) |
