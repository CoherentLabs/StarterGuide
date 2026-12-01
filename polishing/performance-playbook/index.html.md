# The Performance Playbook

> Diagnose Gameface UI performance by symptom: slow loading, sluggish screen toggling, DOM cost, garbage collection stalls and expensive motion. Includes the browser habits that measurably do not apply here.

> Documentation index: https://guide.coherent-labs.com/llms.txt lists every page of this documentation as Markdown; the full text is in https://guide.coherent-labs.com/llms-full.txt.

Source: https://guide.coherent-labs.com/polishing/performance-playbook/

This article maps common UI performance symptoms to their usual causes in Gameface, in the order those causes are normally responsible.

It covers loading cost, asset and resource cost, DOM update cost, screen toggling, garbage collection stalls and animation cost. The final sections list the measured results behind these recommendations, including the browser optimizations that produce no measurable difference in Gameface, and a checklist for reviewing UI code.

## Measurement Prerequisites

Two conditions apply to every investigation on this page.

Profile in the Player, not in Chrome. Gameface uses a different renderer and a different layout implementation, so browser timings do not transfer. Performance & Memory Profiling covers recording and reading a trace.

Read frame spikes rather than averages. A median frame time does not show a stall that occurs once per encounter, and that stall is what players perceive. Inspect the worst frames in a recording, not the typical ones.

## Slow Loading

Startup cost scales with the amount of DOM that exists, not with the amount the player can see. The causes, in the order they are usually responsible:

1. **View count.** Each view is a document Gameface constructs. One view per screen is the most expensive form of this problem. See Performance Defaults.
2. **Whole screens built at load.** A settings panel with six tabs does not require all six tabs in the DOM at startup. Build the tab the player opens.
3. **Offscreen nodes left mounted.** A hundred inventory slots below the fold cost the same per-frame traversal as the slots on screen.
4. **Deep wrapper chains.** Depth costs more than breadth in Gameface, and the cost compounds across every item in a list.
5. **Assets loaded during first paint.** Asset Preloading covers pulling fonts and textures in beforehand.

## Asset and Resource Cost

Texture count and texture dimensions produce no measurable difference to draw cost in Gameface. A packed atlas draws the same as individual textures, and a 352x256 texture scaled down to 88x64 measures the same as a native 88x64 texture. Where an atlas does help is creating textures: a preloaded sheet removes that work from the moment a screen opens. See Texture Atlases.

Three things do carry measurable cost:

- **Stacked translucent full-screen layers.** The GPU composites each one across the full screen. A scrim, a vignette, a blur and a tint are four such layers, and they accumulate faster than the markup suggests.
- **Live effects in place of baked textures.** A gradient combined with a clip path is recalculated by Gameface every frame it is dirty. The same result exported once as a texture costs a single draw.
- **Expensive effects on permanently visible elements.** See Performance Defaults.

## Slow DOM Updates

Two habits account for most DOM update cost.

**Unconditional writes.** Engine data arrives on a synchronization schedule rather than on change, so a handler that writes every value it receives writes on every synchronization. Comparing against the last written value and returning early removes that work in three lines.

**Layout reads inside loops.** `getBoundingClientRect()` and `getComputedStyle()` called once per element per frame is the dominant script-time cost. Cache values in JavaScript rather than reading them back from Gameface.

Two further patterns carry disproportionate cost:

- **`innerHTML +=` in a loop.** Each iteration re-parses the element’s existing content, so cost grows with the square of the item count. Create the nodes directly, or build one string and assign it once.
- **Full list rebuilds.** Rebuilding a list to change one row costs across every phase at once. Update the row.

See DOM Management and Dynamic Styling in JavaScript.

## Slow Screen Toggling

The delay appears in one of two places, and its position identifies the cause.

A delay **on open** means the screen is constructed at open time, either built from scratch on each open or unmounted on close and remounted on open. Keep it mounted and toggle visibility instead.

Degradation **over the length of a session** means the opposite: screens are staying mounted that should not, and the accumulated tree costs per-frame traversal.

Frequency of reuse decides which applies. A screen the player reopens within seconds stays mounted. One reopened after minutes is removed. DOM Management covers each hiding technique and its resting cost.

## In-Game Overlays

An inventory or minimap opened during play combines the toggling cost above with the cost of offscreen nodes. The pattern that resolves both is deferred construction with persistent reuse .

Do not build the inventory when the HUD loads. Build it when the player first opens it, then keep it mounted and toggle visibility for the remainder of the session. Startup cost stays low and every subsequent open is immediate.

Deferring construction while still unmounting on close produces the worst result of the three, because every open pays full construction cost.

## Irregular Frame Hitches

Irregular hitches come from garbage collection or from work arriving in a single burst.

- **Element churn.** Damage numbers, kill feed rows, hit markers and waypoint pins created and destroyed continuously accumulate collector work. Pool them: allocate a fixed set and reuse it.
- **Per-frame allocation.** Objects, arrays and strings built inside a per-frame handler allocate at frame rate. Allocate once outside the loop and mutate in place.
- **Unchunked work.** Populating a large list in a single pass stalls the frame it runs on, independent of total duration. Spread the work across frames.

All three are absent from median frame times and visible in worst-frame times, which distinguishes them from a steady per-frame cost.

## Expensive Animation

Four causes, in the order they are usually responsible.

1. **Animated layout properties.** `left`, `top`, `width` and `height` each force a layout pass per frame. `transform` does not. Animated `background-position` performs no layout work but re-resolves styles every frame, and is cheaper as a `transform` on an inner element holding the image.
2. **Large animated elements.** Gameface repaints the region a moving element covers, so cost scales with area rather than distance. A full-width element travelling a short distance costs more than a small element travelling the same distance.
3. **Node movement in place of transforms.** Reordering a list by removing and re-inserting elements performs structural work. Reordering by transforming rows in place does not.
4. **Animated filters and clip paths.** Changing the value each frame forces continuous style re-resolution, which costs more than the static effect.

See UI Animations.

## Measured Results: No Difference

The following comparisons were run in the Player as controlled A/B cases, changing one variable at a time. None produced a difference outside measurement noise.

Optimization | Comparison
Batching inserts with `DocumentFragment` | Fragment batch insert against per-node `appendChild`
`classList` over `className` | `classList` mutation against class string rewrite
Avoiding inline styles | Identical inline declarations against a shared class
Small stylesheets | 200 rules against 5000, identical DOM
Sprite atlasing | One atlas texture against one texture per sprite
Downsized textures | 352x256 scaled to 88x64 against a native 88x64 texture
Naming the transitioned property | `transition: all` against naming the changed property
Avoiding `:nth-child` on reordering lists | `:nth-child` selectors against per-element classes
`requestAnimationFrame` over timers | `setInterval(16ms)` against rAF as update driver
Fixed sizing over percentages | Percentage against fixed `px` down a five-level chain
Avoiding `position: relative` on high-level wrappers | A full-size wrapper near the root, static against relative
Batching reads to avoid layout thrashing | Interleaved style-write and layout-read against fully batched

Two rows need explanation.

Layout thrashing does not occur in Gameface. Layout runs on its own thread rather than synchronously ahead of the next read, so interleaving reads and writes carries no penalty. Layout reads remain expensive, as covered above, but their ordering relative to writes does not affect cost.

`position: relative` on a wrapper carries no cost and does not widen the repainted region. Animating a wrapper that is full-width does carry cost, and is one of the largest effects measured, but that cost belongs to the area of the moving element rather than to its `position` value. The two are frequently conflated.

**Applying These Results:** None of the entries above are bad practice, and several are worth writing for reasons unrelated to speed. `DocumentFragment` and `classList` are both reasonable code.

The results establish priority rather than prohibition. None of these optimizations recovers meaningful frame time in Gameface, so effort spent on them displaces effort on the causes listed in the next section.

## Measured Results: Confirmed Cost

The same method produced a clear and repeatable cost for each of the following:

- Writing to the DOM without checking whether the value changed
- `innerHTML +=` in a loop
- Rebuilding a list instead of updating the changed row
- Creating and destroying elements instead of pooling them
- Leaving offscreen nodes mounted
- Deep wrapper chains
- Reading layout inside a per-element loop
- `backdrop-filter`, `mix-blend-mode` and blurred `box-shadow`
- Filters and clip paths whose values change every frame
- Animating layout properties instead of `transform`
- The screen area covered by a moving element
- Executing a frame’s work in a single burst

**Ratios Rather Than Absolute Timings:** These results come from A/B comparisons on one machine and one Gameface build. Ratios between two variants transfer between hardware. Absolute milliseconds do not.

Treat both lists as a priority order rather than a budget. Your own trace supplies the timings that apply to your project.

## Code Review Checklist

The preceding sections diagnose UI that already runs. This section covers reviewing a change before it ships. Each item is visible by reading a diff and requires no profiler.

### Closures and Objects in Hot Paths

An arrow function written inline allocates a new object every time the surrounding code runs. Inside a per-frame update or a continuously firing handler, that allocates at frame rate. Hoisting the callback so it is created once removes the allocation. Object and array literals built inside per-frame code carry the same cost.

See Allocations in Per-Frame Code.

### String Construction in Binding Expressions

Concatenation inside a `data-bind` expression runs on every synchronization, not only when the value changes. Helper functions hide this cost behind a call. Values that are fixed per item, such as icon paths, belong in the model and should be constructed once on the game side.

See Expressions and the Fast Path.

### Logic in Binding Expressions

Composed booleans and nested conditions in the view re-evaluate on every synchronization and fall off Gameface’s native evaluation path. A single model property resolves as one native read and places the rule where it can be tested.

See Composed Conditions and Single Model Fields.

### Tree-Walking Selectors

Any combinator (`.a .b`, `.a > .b`, `.a + .b`) or tree-dependent pseudo-class (`:first-child`, `:nth-child()`) requires Gameface to walk the DOM to resolve a match. One such selector anywhere in a view keeps complex selector matching enabled for that entire view.

See Enforcing Flat Selectors Per View.

### CSS in Shared SASS Files

Variables, mixins and functions emit nothing on their own. Style blocks, `@keyframes` and `@font-face` in a shared partial are duplicated into every component that imports it. Split files by what they emit and import the emitting file once, from the view’s global stylesheet.

See CSS in Shared SASS Files.
