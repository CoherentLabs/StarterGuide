# Engine Communication: Setup & Events

> Learn how to initialize the Gameface engine bridge safely, subscribe and clean up events, and choose between trigger and call patterns with practical mock-driven workflows.

> Documentation index: https://guide.coherent-labs.com/llms.txt lists every page of this documentation as Markdown; the full text is in https://guide.coherent-labs.com/llms-full.txt.

Source: https://guide.coherent-labs.com/logic-and-interactions/engine-communication--data-mocking/engine-communication/

This article explores how the cohtml.js library bridges the connection between the UI and the game engine, how it behaves when Gameface is not attached, how to handle the asynchronous lifecycle of the engine, and how to utilize different communication patterns to synchronize your UI with the game state.

## The Layer of Communication

In a typical browser environment the data is usually fetched from a server. In Gameface however the case is a bit different. Since the UI is running in a game engine environment, that engine is the “server” that the UI needs to communicate with.

The `cohtml.js` library provides that connection and exposes a global `engine` object. Every native communication passes through it, from updating a player’s health bar to triggering a “Quit Game” sequence.

### Getting cohtml.js

Since Gameface 3.1.2 , the SDK loads `cohtml.js` into every page. No script tag or import is required, and the `engine` object is available directly. The rest of this article assumes it is present.

**SDK Versions Before 3.1.2:** Earlier versions required including `cohtml.js` by hand in every page communicating with the game. Copy `cohtml.js` out of your Gameface package, usually from `Player/Samples/uiresources/library`, and reference it ahead of any script that uses `engine`:

```html
<!DOCTYPE html>
<html>
    <head></head>
    <body>
        <div id="health-bar"></div>
        <script src="js/cohtml.js"></script>
        <script src="js/ui-logic.js"></script>
    </body>
</html>
```

A framework project without an HTML file of its own, such as a Gameface UI view, imports it at the top of the view component instead:

```tsx
import 'js/cohtml.js';
import styles from './Menu.module.scss';
```

### Previewing in a Browser

The SDK loads `cohtml.js`, and a browser has no SDK. Opening your UI in Chrome rather than in the Player leaves `cohtml.js` absent and the `engine` object undefined, so any call against it throws.

Including `cohtml.js` manually covers that case. On load it checks whether Gameface is attached. Finding nothing, it replaces its own communication methods with mock implementations, which resolve against registered mocks and otherwise do nothing.

Data-binding does not function in a browser. No Gameface instance exists to push models or receive calls, and nothing makes a browser understand them. What the mock implementations provide is a page that loads and runs instead of failing at the first `engine` call, which is enough to check whether a layout problem belongs to your markup or to Gameface.

`engine.isAttached` reports this state directly. It is `false` in a browser and `true` when the SDK is present, so UI code can branch on it.

**Building Against Mocks:** Mock mode allows the UI team to build screens before the game exposes any data. Mocking Data Models covers registering mocks so that a browser or Player session behaves like a game session.

### IDE Autocomplete & TypeScript Support

To get the most out of your development environment, you should use the `cohtml.d.ts` declaration file. This allows editors like VS Code to provide full IntelliSense for the engine API.

**JavaScript:** For JavaScript projects you have two options depending on your needs:

- For global autocomplete you can add a `jsconfig.json` file to your project root and add the following content:

  ```json
  {
      "compilerOptions": {
      "module": "esnext",
      "target": "esnext",
      "checkJs": true
  },
      "include": ["src/**/*"]
  }
  ```

  **File Location:**

  Using this example, you must ensure that the `cohtml.d.ts` file is in the `src` folder of your project.

- For file-specific autocomplete you can add a reference comment to the file you need to use the `engine` object in.

  ```javascript
  /// <reference path="correct/path/to/cohtml.d.ts" />
  ```

**TypeScript:** For TypeScript projects, copy `cohtml.d.ts` into your project and include it from your `tsconfig.json`:

```json
{
    "compilerOptions": { "target": "ES2015" },
    "include": ["src/**/*", "lib/cohtml.d.ts"]
}
```

The compiler picks the declarations up from there and provides autocomplete and documentation for the `engine` object in every file, without any reference comments.

Development Environment & Tools covers the rest of the Gameface typings, including the DOM definitions that stop your editor suggesting browser APIs Gameface does not implement.

## Initialization & Lifecycle

Availability of the `engine` object does not mean the game is ready to receive calls.

Your JavaScript may execute the moment the page loads, but the underlying game engine may still be initializing its own systems. Attempting to send or receive data before this handshake is complete will result in failed communication.

The engine provides a specific promise-based lifecycle method: engine.whenReady . You should treat this as the “Main” entry point for your UI logic.

```javascript
engine.whenReady.then(() => {
    console.log("Gameface bridge is active.");

    // Safe place to register listeners or request initial game data.
    initializeMenu();
});
```

**Project Initialization:** For any logic that runs immediately on page load, you must always make sure that `engine.whenReady` is wrapping that logic before executing it. This applies to event registrations, initial `engine.call` or `engine.trigger` invocations, and top-level initialization.

**Avoid engine.on('Ready'):** In some older documents you might find `engine.on('Ready')` calls. You should avoid this approach and always use the `engine.whenReady` promise instead.

## Engine Event Subscription

Gameface provides a way to subscribe to events that are triggered by the game engine. This is useful for when you need to react to something that happens in the game (for example, the player took damage, the score changed, or the match ended).

To subscribe to an event sent from the game engine you can use the engine.on(eventName, callback) method.

The `engine.on()` method takes two required arguments:

- The name of the event to subscribe to.
- A JavaScript function that will be executed when the event is triggered.

```javascript
function updateScore(newScore) {
    const scoreEl = document.getElementById("score-display");
    scoreEl.innerText = `Score: ${newScore}`;
}

// Listen for the 'PlayerScoreChanged' event from the game
engine.on("PlayerScoreChanged", updateScore);
```

**The context Parameter:**

`engine.on` accepts an optional third argument: a `context` object that sets the `this` binding inside your callback. By default, `this` refers to the `engine` object. If your callback is a method on a class instance, you can pass that instance as the context to avoid manual `.bind()` calls.

```js
class ScoreDisplay {
    constructor(elementId) {
        this.element = document.getElementById(elementId);
    }

    update(newScore) {
        // Without context, 'this' would point to the engine object
        // and this.element would be undefined.
        this.element.innerText = `Score: ${newScore}`;
    }
}

const scoreDisplay = new ScoreDisplay("score-display");

// Pass scoreDisplay as context so 'this' inside update() is correct
engine.on("PlayerScoreChanged", scoreDisplay.update, scoreDisplay);
```

### Unsubscribing and Cleanup

To prevent memory leaks or logic errors, you should unregister your handlers using engine.off(eventName, callback) .

To unregister successfully, you must pass the exact same function reference to `engine.off` that you used in `engine.on`.

```js
engine.off("PlayerScoreChanged", updateScore);
```

**Anonymous Functions:** If you use an anonymous arrow function inside `engine.on`, you will not be able to unregister it later because you have no reference to pass to `engine.off`.

❌ Avoid:

```js
engine.on("PlayerScoreChanged", () => {
    console.log("Score updated");
});
// ❌ There is no way to call engine.off for this handler.
```

## Communicating with the Engine: Triggers & Calls

Communication from the UI back to the game follows two distinct paths: Triggers and Calls . Choosing the right one depends on whether you expect a response from the game engine.

### engine.trigger (Fire-and-Forget)

Use engine.trigger(eventName, …args) when you want to signal the game but don’t need any data back. It is a one-way message, similar to a notification: “The player clicked the ‘Resume’ button.”

You can pass arguments alongside the trigger to provide context to the game side:

```js
function handleResumeClick() {
    // Send a signal to the game to unpause
    engine.trigger("UI_ResumeGame");
}

function selectDifficulty(level) {
    // Send a value alongside the event
    engine.trigger("UI_DifficultySelected", level);
}
```

An important characteristic of `engine.trigger` is that it supports multiple handlers on the game side. When the game registers several functions for the same event name, all of them execute when you trigger it.

```js
function handleQuitClick() {
    // One trigger, but the game side may have multiple systems
    // reacting to this: save system, audio, networking, analytics, etc.
    engine.trigger("UI_QuitGame");
}
```

This “one signal, many listeners” pattern makes `engine.trigger` the correct choice for broadcasting UI actions where you don’t need any data back from the game.

### engine.call (Request-Response)

Use engine.call(eventName, …args) when you need the game to give you a specific piece of information. This method returns a standard ES6 Promise . The game will perform its logic and then resolve the promise with the requested data.

```js
// Ask the game for the player's name and update the DOM
engine.call("getPlayerName").then((name) => {
    const playerName = document.getElementById("playerName");
    playerName.innerHTML = name;
});
```

Unlike `engine.trigger`, a call supports only one handler on the game side. This is by design: a single function processes the request and returns a value. If you need multiple systems to react, use `trigger` instead.

You can also use `async/await` syntax for cleaner sequential logic:

```js
async function loadPlayerProfile() {
    try {
        const name = await engine.call("getPlayerName");
        const level = await engine.call("getPlayerLevel");

        document.getElementById("playerName").innerHTML = name;
        document.getElementById("playerLevel").innerHTML = `Lvl ${level}`;
    } catch (err) {
        console.error("Failed to load player profile:", err);
    }
}
```

**Send Data and Await a Response:**

`engine.call` is not limited to read-only queries. The same optional `...args` you pass to `engine.trigger` work here too. You can send data to the game and wait for a response to show a confirmation message to the user.

```js
engine.call("SetMasterVolume", someValue).then((success) => {
    if (!success) {
        // Toggle error state on the UI - e.g., flash the slider red
        volumeSlider.classList.add('is-error');
    }
});
```

Use this when the UI must confirm that the game accepted an action (rename, purchase, equip). If you only need to notify the game and do not care about a return value, `engine.trigger` is the lighter choice.

### When to Use Which

Pattern | Response | Game-side Handlers | Use Case
`engine.trigger` | None (fire-and-forget) | Multiple | Broadcasting actions (button clicks, UI state changes)
`engine.call` | Promise with data | Single | Requesting specific data (player stats, inventory, settings)

**Rule of Thumb:**

- Need data from the game? Use `engine.call`.
- Need to signal the game that something happened in the UI? Use `engine.trigger`.
- Only the UI needs to be notified (game pushes data to the frontend)? Use `engine.on`.

## Reserved Event Names

Gameface uses a set of internal event names to manage its lifecycle and debugging systems. You must avoid using these names for your own events, as doing so will cause conflicts and unpredictable behavior:

Event Name | Purpose
`'Ready'` | Fired internally when the view is ready for bindings. Use `engine.whenReady` instead.
`'*'` | The wildcard event (see below).
`'_Unhandled'` | Fired when no handler exists for a triggered event.
`'_Result'` | Internal communication for call results.
`'_OnReady'` | Internal lifecycle event.
`'_OnError'` | Internal error propagation.

**Naming Collisions:** Never use any of the event names listed above for your own game events. Triggering or subscribing to these names outside of their intended use will interfere with the engine’s internal communication layer.

### The Wildcard Listener (*)

Sometimes, especially during early development or debugging, you need to see every signal passing through the bridge. Gameface allows you to subscribe to all events simultaneously using the `*` symbol.

```javascript
// A global logger for debugging engine traffic
engine.on("*", (...args) => {
    const eventName = args[0];
    console.log(`[Engine Event]: ${eventName}`, args.slice(1));
});
```

This wildcard listener acts as a catch-all. It receives every event fired from the game side, with the event name as the first element of the arguments array.

**Performance Overhead:** Subscribing to the `*` event creates additional performance overhead for every single event fired by the game, even if your handler does nothing meaningful with the data. Use this **exclusively during development and debugging**. For production builds, always subscribe to specific, named events.

### The Unhandled Event (_Unhandled)

If an event gets triggered but Gameface does not find any callback registered for it, an `_Unhandled` event will be emitted. This is a useful debugging tool that lets you catch events with no subscriber, helping you identify typos in event names or missing registrations early in development.

```javascript
engine.on("_Unhandled", (...args) => {
    const eventName = args[0];
    console.warn(`No handler registered for event: "${eventName}"`);
});
```

**Wildcard Does Not Count as “Handled”:** Subscribing to the `*` event does not prevent `_Unhandled` from firing. The engine only considers an event “handled” if it has a dedicated handler registered via `engine.on` with that specific event name.
