# Mocking Data Models

> Learn how to develop and test your Gameface UI without a running game engine by mocking data models, events, and calls entirely in JavaScript.

> Documentation index: https://guide.coherent-labs.com/llms.txt lists every page of this documentation as Markdown; the full text is in https://guide.coherent-labs.com/llms-full.txt.

Source: https://guide.coherent-labs.com/logic-and-interactions/engine-communication--data-mocking/mocking-data/

This article covers how to develop and test your UI without a running game engine by mocking data models , events , and calls entirely in JavaScript. You will learn what a model is, how to detect your environment, and how to simulate the full data lifecycle that would normally come from the game’s backend.

Frontend developers should not have to launch a heavy 3D game engine just to test whether a health bar fills correctly or an inventory grid renders properly. By mocking data models directly in JavaScript, you can build, test, and iterate on your UI completely independently of the game backend. Once you are satisfied with the result, the same UI code works without modification when connected to the real engine.

## What is a Model?

Before diving into mocking, it is important to understand what a model is in the context of Gameface.

A model is a named JavaScript object that represents a slice of game state. It could hold anything the UI needs to display: player health, inventory items, character names, quest progress, or settings. In a production environment, the game engine (the C++ backend) exposes these models to the frontend. During development, you create them yourself in JavaScript.

What makes models powerful is data-binding . Gameface can connect a model’s properties directly to the DOM using special HTML attributes. Instead of manually writing `document.getElementById("health").innerText = player.health` every time a value changes, you declare the relationship once in your HTML and the engine keeps the DOM synchronized automatically.

Here is a minimal example to illustrate the concept:

```js
// Create a model named 'PlayerModel' with initial game state
engine.createJSModel("PlayerModel", {
    health: 100,
    name: "Warrior",
});
```

**SolidJS:**

```tsx
import TextBlock from '@components/Basic/TextBlock/TextBlock';

const PlayerHud = () => (
    <>
        <TextBlock attr:data-bind-value="{{PlayerModel.name}}" />
        <TextBlock attr:data-bind-value="{{PlayerModel.health}}" />
    </>
);
```

**HTML:**

```html
<!-- The DOM automatically displays the model's values -->
<div data-bind-value="{{PlayerModel.name}}"></div>
<div data-bind-value="{{PlayerModel.health}}"></div>
```

The double-curly-brace syntax (`{{PlayerModel.health}}`) is Gameface’s data-binding expression. You will explore this in depth in the Data-Binding Basics article. For now, the key takeaway is: models are the data source, and data-binding is the mechanism that connects them to the DOM.

## Detecting Your Environment

A well-structured project should automatically enable mock data only when the UI is not running inside the actual game engine. This way you keep one codebase that works in both contexts without manual toggling. There are two simple ways to detect your environment:

1. Using the engine’s own event system.
2. Using Vite’s environment variables.

**Engine Event Detection:** The most straightforward approach uses the engine’s own event system. The game backend can fire a specific event (e.g., `"InEngine"`) when the view loads inside the engine. If that event never fires, you know you are running in a standalone browser or the Gameface Player.

```js
let isInEngine = false;

engine.whenReady.then(() => {
    engine.on("InEngine", () => {
        isInEngine = true;
    });

    // The 'InEngine' event fires synchronously during whenReady
    // if the backend triggers it on OnReadyForBindings.
    if (!isInEngine) {
        console.log("Running outside the engine. Loading mock data...");
        // Create Mocked Models here
        initializeMocks();
    } else {
        console.log("Running inside the engine. Using real game data.");
    }
});
```

**How It Works:** The game backend triggers `"InEngine"` synchronously during its ready-for-bindings phase. Because `engine.whenReady` resolves after that phase, the `isInEngine` flag is already set by the time your `if` check runs. If no backend exists (browser/Player), the event never fires and the flag remains `false`.

**Vite Environment Variables:** If your project uses Vite, you can leverage its `--mode` flag to control which environment file is loaded. The idea is simple: different modes load different `.env` files, and a `VITE_MOCK_DATA` variable in those files controls whether mocks are active.

First, create two environment files in your project root:

```bash
VITE_MOCK_DATA=true
```

```bash
VITE_MOCK_DATA=false
```

Then set up your `package.json` scripts so each mode loads the correct file:

```json
{
    "scripts": {
        "dev": "vite dev --mode development",
        "dev:engine": "vite dev --mode engine"
    }
}
```

When you run `npm run dev`, Vite loads `.env.development` and sets `VITE_MOCK_DATA` to `"true"`. When you run `npm run dev:engine`, Vite loads `.env.engine` where mocking is disabled. Your code reads the variable and branches accordingly:

```js
if (import.meta.env.VITE_MOCK_DATA === 'true') {
    console.log("Dev mode: Loading mock data...");
    initializeMocks();
}
```

**Production Builds:** When you build for production (`vite build`), Vite loads `.env.production` by default. Make sure that file does not set `VITE_MOCK_DATA=true`, so no mock data leaks into the final game build.

## Mocking Data Models

### Creating a Model

To create a mock model, use the engine.createJSModel(modelName, modelObject) method. This registers a named JavaScript object as a data-binding model and exposes it as a global variable.

```js
engine.createJSModel("player", {
    maxHealth: 100,
    currentHealth: 75,
    heroType: "warrior",
    pet: {
        type: "wolf",
        name: "Fang",
    },
    traits: [
        { strength: 10, intelligence: 20 },
        { strength: 15, intelligence: 17 },
    ],
});
```

After calling `createJSModel`, a global variable `player` becomes available. You can immediately bind its properties in your HTML:

```html
<div class="player-card">
    <h2 data-bind-value="{{player.heroType}}"></h2>
    <div class="health-bar" data-bind-style-width="{{player.currentHealth}}"></div>
    <p>Pet: <span data-bind-value="{{player.pet.name}}"></span></p>
</div>

<!-- Iterating over arrays -->
<ul data-bind-for="trait:{{player.traits}}">
    <li>STR: <span data-bind-value="{{trait.strength}}"></span></li>
</ul>
```

**Type Restrictions When Migrating:** JavaScript models can be created from any JS type (objects, arrays, nested structures, etc.). However, models exposed from the game backend have stricter type constraints. If you plan to eventually replace your JS mock with a real backend model, keep your mock structure simple.

❌ Avoid structures that rely on JS-specific features the backend cannot replicate:

```js
engine.createJSModel("player", {
    // Functions cannot be exposed from the backend
    getDisplayName: () => "Warrior",
    // Symbols are not serializable
    id: Symbol("player-1"),
    // Maps and Sets are not supported as backend model types
    buffs: new Map([["fire", 10]]),
});
```

Stick to plain objects, arrays, strings, numbers, and booleans.

### Synchronizing Mocked Data

In a real game, the backend pushes updates to data-bound models automatically. When you are mocking in JavaScript, you must manually tell the engine that a model has changed and that it should update the DOM.

Simply changing a property on the model object does nothing to the DOM by itself:

```js
// This changes the JS object but the DOM still shows 75
player.currentHealth = 50;
```

To force the UI to reflect the new value, you need a two-step process:

1. Call engine.updateWholeModel(model) to mark the model as “dirty” (i.e., tell the engine “this model’s data has changed and needs re-reading”).
2. Call engine.synchronizeModels() to flush all dirty models to the DOM. The engine walks through every model you marked in step 1, compares the current values to the bound DOM nodes, and applies the updates.

Here is the correct pattern:

```js
// Update the property
player.currentHealth = 50;

// Notify the engine that this model changed
engine.updateWholeModel(player);

// Flush all pending model updates to the DOM
engine.synchronizeModels();
```

**Helper Function:** Since you will be updating models frequently, you can create a helper function to update a model and synchronize it with the DOM:

```js
function updateModel(modelName) {
    engine.updateWholeModel(modelName);
    engine.synchronizeModels();
}

// Usage
player.currentHealth = 50;
updateModel("player");
```

**Do Not Replace Object References:** When updating nested objects, modify properties on the existing reference rather than replacing the object entirely.

```js
// This will NOT work correctly with data-binding:
player.pet = { type: "cat", name: "Whiskers" };

// Instead, update properties individually:
player.pet.type = "cat";
player.pet.name = "Whiskers";

engine.updateWholeModel(player);
engine.synchronizeModels();
```

Replacing an object reference breaks the internal connection that data-binding uses to track changes.

### Augmenting Existing Models

Sometimes the backend model is only partially implemented while you are building the UI. You might have a `player` model coming from the engine with `health` and `name`, but the UI also needs `gold` and `questLog` that the backend team has not exposed yet.

Use engine.createOrMergeModel(name, jsObject) for this scenario. It checks whether a model with that name already exists:

- If the model does not exist, it creates it (same as `createJSModel`).
- If the model already exists, it adds only the missing properties from your object. Existing values remain untouched.

```js
// Assume the backend already created a 'player' model with:
// { maxHealth: 100, currentHealth: 50, weapon: { name: "sniper" } }

// This adds 'gold' and 'weapon.damage' without touching existing values
engine.createOrMergeModel("player", {
    gold: 500,
    currentHealth: 999, // Ignored: already exists, stays at 50
    weapon: {
        name: "rifle", // Ignored: already exists, stays at "sniper"
        damage: 75, // Added: did not exist before
    },
});
```

**Array Merging Behavior:** The merge works recursively with arrays too: you can add missing properties to existing array elements. However, new elements cannot be added to engine-bound arrays. Extra elements in your merge object will be ignored.

```js
// Backend model: { players: [{ hp: 100 }, { hp: 200 }] }

// Adds 'gold' to each player, but does NOT add a third player
engine.createOrMergeModel("model", {
    players: [
        { gold: 123 },
        { gold: 0 },
        { gold: 500 }, // Ignored: no third element exists in the backend array
    ],
});
```

### Unregistering a Model

When a model is no longer needed (for example, when transitioning between screens or cleaning up after a match), you can remove it entirely:

```js
engine.unregisterModel(player);
```

This removes the model from the data-binding system and deletes the associated global variable. Any DOM elements still bound to this model will no longer receive updates.

## Mocking Events & Calls

In the previous article, you learned about `engine.on`, `engine.trigger`, and `engine.call` for event communication. When developing without the engine, you need a way to simulate the data flow. There are two approaches to this:

### The Universal Approach: engine.on + engine.trigger

An important fact to internalize: engine.on handlers fire regardless of where the event originates. Whether the event is triggered from your own JavaScript code (`engine.trigger`) or from the game’s backend, the same `engine.on` handler catches it.

This means your standard development workflow is straightforward:

```js
// This handler is your real production code.
// It runs the same way whether the trigger comes from JS or from the backend.
engine.on("PlayerHealthChanged", (newHealth) => {
    document.getElementById("healthDisplay").innerHTML = newHealth;
});
```

During development, since there is no backend to trigger the event, you simulate it yourself:

```js
// Simulating the backend during dev - fire the event manually
engine.trigger("PlayerHealthChanged", 80);
```

In production, the backend fires `PlayerHealthChanged` instead, your `engine.on` handler catches it identically, and you simply remove your dev `engine.trigger` calls. This covers the majority of frontend mocking needs.

**Why This Works:**

`engine.on` does not care about the source of the event. It reacts to the event name. This makes your UI handlers inherently portable between dev and production without any code changes to the handler itself.

### Mocking Backend-Side Behavior: engine.mockEvent

`engine.mockEvent` solves a different problem. It is not about mocking your own frontend handlers. It is about simulating what the backend would do in response to events your UI sends out.

Consider this scenario: your UI has a “Quit Game” button that fires `engine.trigger("UI_QuitGame")`. In production, a backend handler catches that event and shuts down the game. During development `mockEvent` lets you simulate that backend reaction:

```js
// Simulate what the backend would do when the UI signals "quit"
engine.mockEvent("UI_QuitGame", () => {
    console.log("Mock backend: Received quit signal. Cleaning up...");
    showExitConfirmation();
});
```

The key behavior of `mockEvent`: once a real backend handler is registered for `"UI_QuitGame"`, the mock automatically becomes inactive. You do not need to remove it manually.

```js
document.getElementById("quit-btn").addEventListener("click", () => {
    // During dev: the mockEvent handler fires
    // In production: the real backend handler fires instead
    engine.trigger("UI_QuitGame");
});
```

**Cleanup Strategy:** When the real backend handlers are in place, your `mockEvent` calls are harmless (they never fire), but they are also dead code. Once you have confirmed the backend integration is working, you can safely search and remove all `engine.mockEvent` calls from your codebase.

### Mocking Calls: engine.mockCall

The same pattern applies to `engine.call`. Use engine.mockCall(eventName, callback) to simulate what the backend would return when your UI requests data. The mock only responds when no real backend handler exists.

Your mock callback should return the data that the real backend would return. This value becomes the resolved value of the Promise returned by `engine.call`:

```js
// Simulate the backend response for a weapon data request
engine.mockCall("getActiveWeapon", (playerIdx) => {
    return {
        __Type: "Weapon",
        name: "Sniper",
        damage: 100,
        rarity: "legendary",
    };
});

// Your UI code works identically in dev and production
engine.call("getActiveWeapon", 1).then((weapon) => {
    console.log(`Equipped: ${weapon.name} (${weapon.damage} dmg)`);
});
```

This is where `mockCall` is genuinely useful: your UI uses `engine.call` to request data, and during dev the mock provides a response. In production, the real backend handler resolves the Promise instead, and the mock becomes inactive automatically.

**The \_\_Type Property:** If the backend expects typed objects (registered C++ types), your mock must include a `__Type` property matching the registered type name. Without it, passing the mock object back to the engine (via `engine.trigger` or another `engine.call`) will fail because the backend cannot deserialize it correctly.
