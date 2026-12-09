# Securing Your UI

> Harden a Gameface UI against injected content, abused engine handlers, malicious mods and hostile player data. Covers what the UI code must do, what the game host must enforce, and a checklist for reviewing changes.

> Documentation index: https://guide.coherent-labs.com/llms.txt lists every page of this documentation as Markdown; the full text is in https://guide.coherent-labs.com/llms-full.txt.

Source: https://guide.coherent-labs.com/polishing/security/securing-your-ui/

This article walks through the security problems that matter for a Gameface UI, starting with the release-build settings every shipped game needs, then injected content, the engine bridge, navigation and outbound requests, data exposure, mods and hostile player content.

Most fixes are a few lines in the UI. Some can only be enforced by the game host in C++, and those are marked so you know what to raise with your engine team. The article closes with a checklist for code review. To run that review with an agent, see The Security Reviewer Agent.

## Two Facts That Shape Everything

**Security is owned by your UI and the game host.** Browsers ship features such as Content Security Policy, Trusted Types, Subresource Integrity, sandboxed iframes, `Event.isTrusted` and Web Crypto because they load arbitrary sites from strangers. Gameface is an embedded UI runtime: the game decides what loads, so these protections are applied by the host and the UI code rather than by the engine. This article covers both sides.

**Everything in the client can be changed.** UI files ship as plain text and players can edit them, along with memory and network traffic. The UI displays decisions, it never makes them. Any rule that matters, such as a price, a permission or an entitlement, is enforced in C++ or on the server.

## Ship a Locked-Down Build

The Gameface debugger is a powerful development tool, but requires careful protection in release builds. The Gameface debugger listens on network interfaces by design, which is essential for remote development but requires explicit disabling in shipped builds. In release builds, set `SystemSettings::EnableDebugger = false` and `DebuggerPort` to `0` or lower, and remove live-reload hooks and dev servers.

For dependencies, every npm package in the UI bundle runs with full bridge access, so dependency management is critical:

- Commit the lockfile and install with `npm ci` in CI.
- Run `npm audit` in CI and review every new dependency, including analytics SDKs.
- Use `npm ci --ignore-scripts` where possible, and keep signing keys off general build agents.
- Keep the Gameface SDK up to date. It ships its own V8 inside the game process.

## Render Player Content as Text

Player names, chat, clan tags, mod text, news feeds and server messages are all untrusted. Because Gameface is embedded within the game process rather than isolated like a browser sandbox, a `<script>` tag inserted through `innerHTML` executes with access to the `engine` bridge. This design is intentional: it allows the game to maintain control over UI functionality and permissions.

To preserve this design safely, render anything a player or server can influence as text: a JSX expression in SolidJS, `textContent` in vanilla JavaScript and `data-bind-value` in data binding.

**SolidJS:**

```tsx
// Safe: JSX expressions always render as plain text
<span class="name">{player.name}</span>

// Unsafe: the innerHTML prop parses markup and scripts run
<span class="name" innerHTML={player.name} />
```

**Vanilla JS:**

```js
// Unsafe: markup in the name is parsed and scripts run
row.innerHTML = `<span class="name">${player.name}</span>`;

// Safe: the name is always plain text
const name = document.createElement('span');
name.className = 'name';
name.textContent = player.name;
row.appendChild(name);
```

**Other Markup-Parsing APIs:** The same applies to every API that parses markup: `outerHTML`, `insertAdjacentHTML`, `data-bind-html` and `document.write`. Ban them for player data with a lint rule such as `eslint-plugin-no-unsanitized`.

**Frameworks:** Framework bindings render values as plain text by default. Only their raw-HTML escape hatches are unsafe: Solid’s `innerHTML` prop, React’s `dangerouslySetInnerHTML` and Vue’s `v-html`.

### Why Sanitizers Cannot Be Used

DOMPurify and similar libraries rely on `DOMParser` and `document.implementation`, which are not available in Gameface by design. When called in Gameface, `sanitize()` returns the input unchanged without raising an error. Additionally, regex-based sanitizers have a broader limitation: they cannot reliably handle all bypass techniques.

For rich text such as bold or italic chat, parse a small allow-list of tags yourself and render each piece as text. Anything outside the allow-list, including `<script>`, stays literal text.

```js
export const TAGS = { b: 'strong', i: 'em' };

// "Hi <b>all</b>" -> [{ text: 'Hi ', tag: null }, { text: 'all', tag: 'b' }]
export function parseRichText(input) {
    const tokens = [];
    let tag = null;
    for (const part of input.split(/(<\/?[bi]>)/)) {
        const match = part.match(/^<(\/?)([bi])>$/);
        if (match) {
            tag = match[1] ? null : match[2];
            continue;
        }
        if (part) tokens.push({ text: part, tag });
    }
    return tokens;
}
```

Render the tokens as elements whose content is always text:

**SolidJS:**

```tsx
import { For } from 'solid-js';
import { Dynamic } from 'solid-js/web';
import { parseRichText, TAGS } from './parseRichText';

const RichText = (props: { text: string }) => (
    <For each={parseRichText(props.text)}>
        {(token) => (
            <Dynamic component={token.tag ? TAGS[token.tag] : 'span'}>{token.text}</Dynamic>
        )}
    </For>
);
```

**Vanilla JS:**

```js
for (const { text, tag } of parseRichText(message)) {
    const el = document.createElement(tag ? TAGS[tag] : 'span');
    el.textContent = text;
    line.appendChild(el);
}
```

### Other Places Player Data Becomes Code

- **Binding expressions.** `data-bind-*` attributes are JavaScript expressions. Keep player data in model values, never in a binding attribute or in markup that is bound later.
- **Strings evaluated as code.** `eval` and `new Function` are powerful tools but should be avoided entirely. Never construct code from data.
- **Translations.** `data-l10n-id` inserts the translated string as HTML. Treat community translation packs as untrusted and reject markup when loading them.
- **Untrusted JSON.** Merging a server or `engine.on` payload into settings or a model requires careful handling to avoid polluting `Object.prototype` or writing state the UI never expected. Copy only the keys you expect.

In SolidJS the wholesale merge usually happens through the store setter: `setStore(payload)` or `setStore(reconcile(payload))` writes every key the payload carries. Pick the expected keys before they reach the store.

**SolidJS:**

```tsx
import { createStore } from 'solid-js/store';

const ALLOWED = ['volume', 'subtitles', 'language'] as const;
const [settings, setSettings] = createStore({ volume: 80, subtitles: true, language: 'en' });

engine.on('SettingsChanged', (payload) => {
    // Unsafe: setSettings(payload) writes every key in the payload
    for (const key of ALLOWED) {
        if (key in payload) setSettings(key, payload[key]);
    }
});
```

**Vanilla JS:**

```js
const ALLOWED = ['volume', 'subtitles', 'language'];

function applySettings(payload) {
    for (const key of ALLOWED) {
        if (key in payload) settings[key] = payload[key];
    }
}
```

## Treat Every Engine Handler as a Public API

Every handler bound with `BindCall`, `RegisterForEvent` or `ExposeAsGlobal` is accessible from any script in the View with any arguments. Gameface is designed this way to give the game full control over the bridge, but it means handlers cannot rely on traditional browser security features like per-script permissions or `isTrusted` events to verify the caller’s intent.

Design handlers on the assumption that any handler can be called with any arguments at any time:

1. **Send IDs, not values.** Send `engine.call('Store.Purchase', itemId)`, never a price, a quantity or a flag the C++ side then trusts. The host looks up the real values.
2. **Validate every argument in C++.** Check ranges, lengths, enum values and formats. Unchecked arguments can cause unexpected behavior.
3. **Confirm sensitive actions outside the UI.** Purchases, trades and save deletion need a native confirmation, a fresh input event seen by the host, or a server round trip.
4. **Make actions idempotent.** Double clicks, gamepad repeat and scripted loops must not claim a reward twice. A cooldown in the UI is easy to bypass.
5. **Compile debug handlers out.** Handler names ship in plain-text UI files, so any handler can be called by name. Remove debug-only handlers with `#ifdef`, not by hiding the button.

By design, the game host controls what code runs in the View. Prices, totals, entitlements, form validation and multi-step flows such as trades all belong on the server or in native code, where the game’s security model can enforce them consistently.

**Host-Side:** If the View loads any script you do not control, freeze the bridge before page scripts run by injecting `Object.freeze(engine)` through `View::AddInitialScript`. Otherwise a script that loads first can replace `engine.call` and read or alter every call.

## Lock Down Navigation and Outbound Requests

By design, a View can navigate anywhere and request any URL, and the new page retains access to the full `engine` bridge. Because of this architecture, the game host is the only place where network restrictions can be reliably enforced. Coordinate these controls with your engine team:

- **Navigation.** Return `false` from `IViewListener::OnNavigateTo` for anything outside your UI, for example anything not on `coui://`.
- **Resource requests.** Enable `ViewSettings::InterceptResourceRequests` and allow-list schemes and hosts in `OnResourceRequestIntercepted`. `@font-face` skips that callback and WebSockets use `OnCreateWebSocket`, so allow-list in those places too.
- **Resource URLs only return files.** Any `<img src>` or CSS `url()` is a GET request. Carefully map resource URLs in your host to prevent unintended actions.
- **Transport.** Enforce `https` and `wss` with certificate validation. Send tokens in headers or from C++, never in URLs, because URLs end up in logs and crash reports.

On the UI side, check URLs by parsing them rather than by matching prefixes. `startsWith('https://store')` accepts `https://store.evil.com`.

```js
const ALLOWED_HOSTS = new Set(['store.example.com', 'support.example.com']);

function isAllowedLink(href) {
    const url = new URL(href);
    return url.protocol === 'https:' && ALLOWED_HOSTS.has(url.hostname);
}
```

Apply the same idea to routing. Map route names to a fixed table instead of building a `location`, hash or dynamic `import()` path from game data. Avoid `javascript:` URLs entirely: they do not run in Gameface, and the View goes blank trying to load them.

**Routing in SolidJS:** The official SolidJS router is not compatible with Gameface; SolidJS projects use the routing provided by the Gameface UI library instead (see Known SolidJS Limitations). The same rule applies there: navigate only to routes declared in your code, never to a path built from game or player data.

An “open in system browser” handler deserves particular care. Test this handler against the allow-list carefully. The C++ side must allow only exact `https` origins and show the full URL to the player before opening it.

Content you load from your own servers, such as news or store banners, is only as safe as the server and CDN serving it. Load it as JSON and render it as text.

## Keep Secrets and Hidden Data Out of the UI

Every UI file reaches the player’s disk in plain text, and `localStorage` is a plain-text file shared by every page on the same host.

- **No secrets in UI code.** API keys and `VITE_*` environment values are embedded in the bundle. Keep secrets on servers and platform keys in native code.
- **No tokens or personal data in `localStorage`.** Store only harmless preferences, and have the host clear storage on logout.
- **Send only what the player may see.** If the HUD shows one visible enemy but the data-binding model holds every position, any script can read them all. Filter on the server and in C++.
- **No source maps or console output in release.** Source maps ship your original code and comments, and `console` output reaches host logs that get attached to bug reports.

```js
export default defineConfig(({ mode }) => ({
    build: {
        sourcemap: mode !== 'production',
    },
    esbuild: {
        drop: mode === 'production' ? ['console', 'debugger'] : [],
    },
}));
```

Gameface has no `crypto.getRandomValues`, and `Math.random()` is not secure. Generate tokens, nonces and PKCE values in C++ and pass them in through the bridge. Show generic error messages rather than raw backend errors, which leak details on screen and on stream.

## Isolate Mods and Low-Trust Content

When a mod loads into the game’s main View, it shares the entire runtime environment: the full bridge, the DOM and `localStorage`. This openness by design enables mods to integrate deeply, but it also means mods operate with significant privilege. Isolation through separate Views is the recommended approach to limit what mods can access:

1. **Give mods their own View** with a small, purpose-built set of handlers and no purchase, save or account handlers.
2. **Serve mods from their own host**, for example `coui://mods/` rather than `coui://content/`, so they get separate storage. Never serve a user-writable folder as HTML or script from your UI host.
3. **Never ask for payment or credentials in HTML.** Use the platform’s native purchase and login overlays.
4. **Keep confirm buttons where mods cannot draw.** An invisible layer with `pointer-events: none` or `opacity: 0` can sit over interactive elements. Put confirmations in a trusted View or native UI, and add a hold-to-confirm.
5. **Validate messages relayed between Views.** If C++ forwards an event from a news or mod View to the HUD, check its type and shape on both sides, and never relay markup.

## Cap Player Content

Gameface runs inside the game process, so the View’s performance and stability directly impact the game. To maintain responsiveness and prevent hangs that would affect gameplay, cap player-supplied content:

Input | Effect measured in Gameface | Limit to apply
SVG with an internal DTD (`<!DOCTYPE svg [ … ]>`) | Can cause processing issues in the XML parser | Reject such SVGs in the resource handler, or rasterize player and mod SVGs
Deeply nested elements | Excessive nesting depth degrades layout performance | Cap nesting depth and markup size for anything built from player or mod data
One long unbreakable word | Extremely long strings significantly increase layout time | Cap name and chat length on the server and in the UI
Small PNG with huge dimensions | Large decoded image dimensions consume substantial memory | Check image dimensions in the resource handler; resize avatars on the server
Player-controlled styles | Complex filters and shadows compound rendering cost | Never let player content set arbitrary styles; cap list sizes
Catastrophic regex or infinite loop | Unbounded computation freezes the View | Cap input length; avoid nested regex quantifiers

For the last row, the host can run a watchdog that calls `View::TerminateScriptExecution` from another thread when a frame overruns.

Names deserve one more check. With a font that covers Cyrillic, “аdmin” with a Cyrillic “а” renders identically to “admin”, and so does a name with a zero-width space. Normalize names on the server, strip zero-width and direction characters, and mark staff accounts with a badge players cannot type.

## Security Review Checklist

Each item is visible from a diff.

- No `innerHTML`, `insertAdjacentHTML`, `data-bind-html` or framework raw-HTML prop receives player, server, mod or translation data.
- No player data inside a `data-bind-*` expression, `eval` or `new Function`.
- Untrusted JSON is copied key by key, never merged wholesale, including through store setters such as `setStore(payload)`.
- `engine.call` sends IDs, not prices, amounts or permission flags.
- New C++ handlers validate every argument and are not debug-only handlers left in release.
- URLs and routes are checked by parsing against an exact allow-list.
- No secrets, tokens or personal data in UI files or `localStorage`.
- Player text has a length cap, and player images and SVGs go through the resource handler checks.
- Release config disables the debugger, source maps and `console` output.

To run this review with an agent, see The Security Reviewer Agent.
