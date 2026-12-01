# Development Environment & Tools

> Configure your workspace with the essential editor plugins, linters, and workflow practices required for Gameface development.

> Documentation index: https://guide.coherent-labs.com/llms.txt lists every page of this documentation as Markdown; the full text is in https://guide.coherent-labs.com/llms-full.txt.

Source: https://guide.coherent-labs.com/planning-and-setup/development-environment-and-tools/

To set you up for success with Gameface, we provide a suite of specialized tools designed to streamline your workflow.

This guide covers the core utilities you need to write, preview, and debug your UI, including IDE extensions, engine-specific linters, and the workflow practices that let you build completely independently from the game engine.

## 1. The Code Editor & Plugins

We highly recommend **Visual Studio Code (VS Code)** for Gameface development. Beyond standard code editing, VS Code allows you to attach your debugger directly to the Gameface Player or your game engine. This means you can set breakpoints, step through your UI’s JavaScript, and inspect variables without ever leaving your editor.

To further improve your workflow, we provide several official tools:

### Data Binding Autocomplete

Your frontend will communicate heavily with the game engine’s backend data. The **Data Binding Autocomplete** extension provides context-aware IntelliSense for `data-bind-*` attributes inside VS Code, helping you quickly reference model properties and preventing typos when linking to engine data.

The extension ships as a `.visx` file inside your Gameface package. Install it via **Extensions → Views and More Actions → Install from VSIX** in VS Code. Full installation steps are in the [Data Binding Autocomplete documentation ](https://frontend-tools.coherent-labs.com/data-binding-autocomplete/getting-started/installation/).

### ESLint Plugin for Gameface

Because Gameface is optimized for raw performance, it does not support every web feature found in a standard browser. The official **eslint-plugin-gameface** catches unsupported patterns - in CSS, SCSS, HTML, JSX/TSX, and JavaScript - before you ever run the game.

**Install:**

```bash
npm install --save-dev eslint eslint-plugin-gameface
```

**Configure** by adding an `eslint.config.js` in your project root:

```js
import gameface from "eslint-plugin-gameface";

export default [
    { ignores: ["**/node_modules/**", "dist/**"] },
    ...gameface.configs["flat/recommended"],
];
```

This preset checks HTML, CSS/SCSS, JS, and JSX/TSX files for Gameface-incompatible patterns. To get inline squiggles in VS Code, install the ESLint extension (`dbaeumer.vscode-eslint`) and add the following to `.vscode/settings.json`:

```json
{
    "eslint.validate": [
        "javascript", "javascriptreact",
        "typescript", "typescriptreact",
        "css", "html", "scss"
    ]
}
```

For advanced configuration (custom data-bind attributes, model validation, tuning rule severity), see the full [installation ](https://frontend-tools.coherent-labs.com/eslint-plugin-gameface/getting-started/installation/)and [configuration ](https://frontend-tools.coherent-labs.com/eslint-plugin-gameface/getting-started/configuration/)documentation.

### TypeScript Typings

The linter reports unsupported patterns after you write them. Typings prevent your editor from suggesting them at all.

TypeScript loads the standard DOM library by default, so autocomplete offers the entire browser API surface. Gameface implements a subset of it. Replacing that library with the definitions shipped in your Gameface package converts autocomplete into a constraint check: an API the editor does not offer is one the engine does not implement.

Two definition files ship in `Samples\uiresources\library\` inside your Gameface package:

- **`cohtml.lib.dom.d.ts`** describes the DOM properties Gameface actually implements.
- **`cohtml.d.ts`** covers the Cohtml library itself, including the data-binding API.

Point your `tsconfig.json` at them, and list only the language features you need in `lib` so the default DOM definitions never load:

```json
{
    "compilerOptions": {
        "target": "ES2015",
        "module": "ES2015",
        // No "DOM" entry. Gameface's own definitions replace it
        // through the declaration files included below.
        "lib": ["ES5", "ES2015.Iterable", "ES2015.Promise", "ES2015.Core"]
    },
    // Your own sources must stay listed here, alongside the
    // declaration files, or they are excluded from type-checking.
    "include": ["src/**/*", "lib/**/*.d.ts"]
}
```

**Cannot find name ‘global’:** If this error appears inside `cohtml.js`, install the Node type definitions alongside it:

```bash
npm install --save-dev @types/node
```

The Gameface UI template ships with this configuration in place. This section applies to teams building their own setup or adding typings to an existing project. Full details are in the [TypeScript documentation ](https://docs.coherent-labs.com/cpp-gameface/content_development/typescript/).

## 2. The Local Sandbox: Gameface Player

When building Gameface UI, you preview your work in the **Gameface Player** rather than a standard web browser.

The Player is a standalone, lightweight version of Gameface. It acts as your local sandbox, ensuring that what you see on your development screen is exactly how the UI will render and perform in the final compiled game.

- **Why the Player and not the browser:** The Player renders using the same Gameface engine as the final game. Several CSS properties, fonts, and performance behaviors differ from what Chrome or Firefox produce. Always validate in the Player before declaring anything done.
- **Where to find it:** The `Player.bat` (Windows) or `Player.sh` (macOS) launcher is located in your core Gameface package directory.
- **Full reference:** See The Gameface Player for loading options, keyboard shortcuts, command-line flags, font configuration, and Player Overrides.
- **How to connect it:** See Setting up the Gameface Stack for the step-by-step guide to pointing the Player at your local dev server with HMR.

## 3. The Debugger: Gameface Inspector

The Gameface Inspector is Chrome DevTools connected remotely to the running Player or game engine.

**To open it:**

1. Start the Player (it listens on port `9444` by default).
2. Open **Google Chrome** and navigate to `http://localhost:9444`.
3. A list of available views appears - click the view you want to inspect.

The Inspector lets you:

- Inspect and modify the DOM tree in real-time.
- Tweak CSS values on the fly to perfect your layouts.
- Use the **Data Binding tab** to inspect `data-bind-*` attributes and their evaluated values.
- Profile layout and rendering performance to ensure your UI hits target frame rates.
- View console logs and JavaScript errors thrown inside the engine.

For a full breakdown of all supported DevTools panels and their Gameface-specific features, see The Gameface Player.

## 4. Separation of Concerns: Your Workflow Philosophy

The key to an efficient Gameface project is keeping the UI team completely decoupled from the engine team. In practice, this means:

- **Frontend developers** work entirely within the UI codebase - HTML, CSS, TypeScript - using the Player and mock data. They never wait for a C++ or Blueprint engineer to recompile the game.
- **Engine developers** integrate data models and expose API calls, working off a well-defined contract shared with the UI team.
- **Mock data** stands in for real engine data during development. See Mocking Data Models for the detailed implementation guide.

**Live Reloading Pipeline:** Configure your IDE and Vite dev server so that every file save is immediately reflected in the Player via Hot Module Replacement. This is pre-configured in both Gameface UI starter templates. See Setting up the Gameface Stack for details.

## 5. AI Coding Assistants

A coding agent needs configuring like any other tool on this page. Out of the box it writes CSS for the browser it learned from, and Gameface implements a subset of the web platform, so a good share of that CSS reaches the engine and never renders.

We maintain three things that close most of that gap: an MCP server that connects an agent to a running Player so it can read the engine’s warnings and inspect what it actually built, a searchable version of this guide, and an explicit list of what the engine refuses. Building with AI covers the setup, and is honest about where you still have to review the result yourself.
