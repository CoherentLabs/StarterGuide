# Writing Maintainable & High-Performance CSS

> Learn how to structure your stylesheets for maximum performance in Gameface using flat selectors, the BEM methodology, and preprocessors like SASS.

> Documentation index: https://guide.coherent-labs.com/llms.txt lists every page of this documentation as Markdown; the full text is in https://guide.coherent-labs.com/llms-full.txt.

Source: https://guide.coherent-labs.com/layout-assets-and-styling/styling--scalability/writing-maintainable-css/

Writing CSS for a game engine requires a different mindset than standard web development. Because UI rendering shares resources with the game loop, unoptimized styles can quickly lead to frame drops and performance bottlenecks.

This guide covers how to optimize your CSS architecture for Gameface. We will explore the performance costs of complex selectors, how to use the BEM methodology and SASS to keep styles flat, and the pros and cons of modern alternatives like `CSS Modules`.

## The Cost of Complex Selectors

In web rendering engines, CSS selectors are evaluated **from right to left**. When the engine encounters a deeply nested selector, it must first find the target element (the rightmost selector) and then traverse all the way up the DOM tree to verify its parent lineage.

Consider a hierarchical selector like this:

```css
/* The engine finds all elements with the 'offline' class, checks if they are inside 'status', then 'info', etc. */
.social-menu .player-list .player-card .info .status.offline {
    color: gray;
}
```

To apply this style, the engine finds every element with the `offline` class, checks if it also has the `status` class, checks if it is inside `.info`, checks if that is inside `.player-card`, and so on.

In a game engine environment, style recalculations happen frequently. Forcing the engine to constantly parse deep, complex selector chains for hundreds of UI elements will artificially inflate the “Style Solve” phase of your frame. To maximize performance and keep your CPU footprint minimal, CSS selectors should be as flat as possible.

### Enforcing Flat Selectors Per View

A selector counts as complex when Gameface must walk the DOM tree to resolve a match. The definition covers more than deep nesting:

- **Any combinator.** Descendant (`.a .b`), child (`.a > .b`), adjacent sibling (`.a + .b`), general sibling (`.a ~ .b`).
- **Tree-dependent pseudo-classes**, such as `:first-child`, `:last-child` and `:nth-child()`.

Consider a slot inside an inventory grid, where the icon needs styling and the first slot needs a modifier:

```html
<div class="inventory">
    <div class="slot slot--first">
        <img class="inventory__item-icon" src="sword.png" />
    </div>
</div>
```

The first pair of selectors below requires ancestor and sibling lookups. The second pair resolves against a single element:

```css
/* ❌ Complex: two combinators and a tree-dependent pseudo-class */
.inventory > .slot .item-icon { }
.slot:first-child { }

/* ✅ Simple: each element carries the class it is matched on */
.inventory__item-icon { }
.slot--first { }
```

**Guarding a Flat Stylesheet:** Gameface exposes a per-view setting, `EnableComplexCSSSelectorsStyling`, controlling whether complex selectors are evaluated at all. It is enabled by default, since most web CSS relies on them.

A UI that does not require complex selectors can have your engineering team disable it. That does not speed up a stylesheet which is already flat, since the cost belongs to the selectors themselves. What it does is prevent a complex selector from being introduced later without anyone noticing.

## The BEM Methodology

To solve the problem of complex selectors while maintaining a clean, readable codebase, we recommend using the **BEM (Block, Element, Modifier)** methodology.

BEM is a naming convention that keeps your selectors incredibly flat , usually just a single class deep, while naturally preventing CSS conflicts through strict scoping.

- **Block:** The standalone entity that is meaningful on its own (e.g., `player-card`, `inventory-slot`).
- **Element:** A part of a block that has no standalone meaning and is semantically tied to its block (e.g., `player-card__name`).
- **Modifier:** A flag on a block or element used to change appearance, state, or behavior (e.g., `player-card__status--offline`).

### Before vs. After BEM

Let’s look at a common game UI component - a player card in a social menu. First, here is the HTML structure we want to style:

**SolidJS:**

```tsx
import Block from '@components/Layout/Block/Block';
import Image from '@components/Media/Image/Image';
import TextBlock from '@components/Basic/TextBlock/TextBlock';

const PlayerCard = () => (
    <Block class="player-card">
        <Image class="player-card__avatar" src="avatar.png" />
        <Block class="player-card__info">
            <TextBlock class="player-card__name">xX_Sniper_Xx</TextBlock>
            <TextBlock class="player-card__status player-card__status--offline">Offline</TextBlock>
        </Block>
    </Block>
);
```

**HTML:**

```html
<div class="player-card">
    <img class="player-card__avatar" src="avatar.png" />
    <div class="player-card__info">
        <span class="player-card__name">xX_Sniper_Xx</span>
        <span class="player-card__status player-card__status--offline">Offline</span>
    </div>
</div>
```

Now, let’s see how a standard nested CSS structure compares to a flat BEM structure, and why the engine prefers the latter.

**Before (Deeply Nested & Expensive):**

```css
/* Requires multiple node traversals during style recalculation */
.player-card { background: #222; }
.player-card .info { display: flex; }
.player-card .info .name { font-size: 1.2rem; }
.player-card .info .status { color: green; }
.player-card .info .status.offline { color: gray; }
```

**After (BEM - Flat & Performant):**

```css
/* The engine immediately identifies the target node without traversing parents */
.player-card { background: #222; }
.player-card__info { display: flex; }
.player-card__name { font-size: 1.2rem; }
.player-card__status { color: green; }
.player-card__status--offline { color: gray; }
```

**The Performance Win:** By refactoring to BEM, the engine only needs to check for a single exact class match (like `.player-card__status--offline`) rather than traversing four levels of DOM nodes to confirm a match. This drastically reduces the time spent calculating styles during DOM updates.

## Leveraging CSS Preprocessors (SASS)

While BEM is fantastic for performance, writing out long class names manually can become tedious. This is where a CSS preprocessor like **SASS** becomes invaluable.

SASS allows you to use the parent selector (`&`) to generate BEM class names dynamically, keeping your stylesheets clean and organized. Furthermore, SASS provides variables to standardize your UI colors and typography, and mixins to reuse layout patterns across different views without bloating your final compiled CSS.

### Refactoring BEM with SASS

Let’s rewrite the BEM example using SASS to see how it improves the developer experience while still delivering ultra-fast CSS to the engine:

```scss
// 1. Define Variables for UI consistency
$bg-color: #222;
$text-color: white;
$color-online: green;
$color-offline: gray;

// 2. Use the parent selector (&) to dynamically compile flat BEM classes
.player-card {
    background: $bg-color;

    // Compiles to .player-card__info
    &__info {
        display: flex;
        flex-direction: column;
    }

    // Compiles to .player-card__name
    &__name {
        font-size: 1.2rem;
        color: $text-color;
    }

    // Compiles to .player-card__status
    &__status {
        color: $color-online;

        // Compiles to .player-card__status--offline
        &--offline {
            color: $color-offline;
        }
    }
}
```

**Pre-Compiled Efficiency:** Bundlers like `Vite` compile SASS/SCSS into highly optimized, flat CSS at build time. You get all the developer experience benefits of nested authoring without passing any runtime parsing overhead to the game engine.

**For Design Token Architecture:** The SCSS variables above are component-local. For a centralized design token system - global color palettes, semantic tokens (e.g. `--color-health-high`), Vite auto-injection, and the performance implications of CSS custom properties - see Managing Variables: CSS Custom Properties vs. SCSS.

### Reusing Layout Patterns with Mixins

One of the most powerful features of SASS for game UI development is the `@mixin`. Mixins allow you to define reusable chunks of CSS declarations and easily include them wherever needed across your project.

In standard web development, developers often create generic utility classes (like `.flex-center` or `.absolute-fill`) and apply multiple classes to a single HTML element to build a layout. While this works, it clutters your DOM and forces the engine to match multiple separate classes per element during the layout pass.

With SASS mixins, you can keep your HTML clean and your BEM selectors completely flat. You define the layout logic once, and inject it directly into your specific component classes at build time.

```html
<div class="death-screen">
    <h1 class="death-screen__text">YOU DIED</h1>
</div>
```

```scss
// Define a mixin for a common game UI pattern: a full-screen absolute anchor
@mixin absolute-fill {
    position: absolute;
    top: 0;
    left: 0;
    width: 100vw;
    height: 100vh;
}

// Define a mixin for perfectly centering flex content
@mixin flex-center {
    display: flex;
    justify-content: center;
    align-items: center;
}
```

```scss
// Use the mixins inside your BEM block
.death-screen {
    // Injects the absolute positioning logic
    @include absolute-fill;
    // Injects the flex centering logic
    @include flex-center;

    background-color: rgba(0, 0, 0, 0.8);

    &__text {
        color: red;
        font-size: 5rem;
    }
}
```

**The Performance Trade-off:** When this SASS compiles, the properties inside the mixin are physically duplicated into every CSS class that includes it. While this slightly increases the final `.css` file size, it guarantees that the Gameface engine only has to evaluate a single, flat selector. In game UI, trading a tiny bit of memory for faster CPU style-matching is exactly what we want!

### CSS in Shared SASS Files

Mixin duplication is a deliberate trade. The same duplication becomes unintentional when a shared file contains CSS rather than SASS constructs.

SASS compiles each entry point in isolation. Two components that `@use` the same partial compile that partial once per component , so anything in it emitting CSS is written into both outputs. Variables, mixins and functions emit nothing on their own. Style blocks, `@keyframes` and `@font-face` are duplicated into every file that reaches them.

The partial below holds a mixin and the keyframes that mixin references:

```scss
// Emits nothing by itself
@mixin fade-in() {
    animation: fade-in 200ms;
}

// Emits CSS, and will do so once per importing component
@keyframes fade-in {
    from { opacity: 0; }
}
```

Each component that `@use`s this file receives its own copy of `@keyframes fade-in` in the compiled output. Ten importing components produce ten copies of every rule in the file, all of which Gameface parses and holds in memory.

Split the file by what it emits rather than by subject:

```scss
@mixin fade-in() {
    animation: fade-in 200ms;
}
```

```scss
@keyframes fade-in {
    from { opacity: 0; }
}
```

Components import the mixins as before. The file emitting CSS is imported once, from the view’s global stylesheet:

```scss
@use "path/to/shared-styles";
```

```scss
@use "path/to/shared";

.main-menu {
    @include shared.fade-in;
}
```

**Cost Scales With Importer Count:** Nothing breaks when this happens. The UI renders correctly and the animation plays. The only evidence is a compiled stylesheet several times larger than its source.

Cost scales with the number of components importing the file, so a widely reused shared file produces the most duplication. Search a compiled stylesheet for a repeated `@keyframes` block when its size is unexpected.

## Alternative Approaches

If you prefer modern component-based styling over global BEM classes, there are two primary alternatives commonly used in frontend development. Here is how they stack up within the Gameface environment:

### CSS Modules

CSS Modules provide a way to write standard CSS that is locally scoped to a specific component. When you use CSS modules, the build tool automatically generates unique class names for your styles (e.g., `.card` becomes `_card_1x89f_1`).

This solves the problem of naming collisions without needing strict naming conventions like BEM.

- **Pros:** Excellent style isolation out of the box. Because the generated hashes are unique, the selectors remain completely flat, making them highly performant for Gameface’s style matching. This is fully supported by the `Vite` (just name your file `[name].module.css`).
- **Cons:** You lose some of the global pattern reusability that SASS mixins provide natively, requiring you to structure your React/Solid components carefully to share logic.

```tsx
// Importing the CSS Module maps the local class name to the hashed build name
import styles from './PlayerCard.module.css';

const PlayerCard = () => {
    // Renders as a flat selector: <div class="_card_8fz2_1">
    return <div class={styles.card}>
        <span class={styles.name}>Username</span>
    </div>;
};
```

**Our personal go-to:** In general, strict BEM can result in longer class names, which might affect code readability in your HTML. You can opt for a more relaxed version of BEM that allows for shorter class names and clean nesting.

For example, instead of writing `.dropdown__option--active`, you could write `.dropdown-option--active` or even `.dropdown-option-active`. You can leverage scoped CSS Modules and SCSS’s nesting capabilities to keep your styles scoped and organized while still compiling down to engine-friendly flat selectors.

```scss
.dropdown {
    &-option {
        /* Compiles to .dropdown-option */
        &--active {
            /* Compiles to .dropdown-option--active */
            color: red;
        }
    }
}
```

### Vite Gameface Style Transformer

If you are using utility-style inline classes (similar to Tailwind or UnoCSS), the [Vite Gameface Style Transformer ](https://frontend-tools.coherent-labs.com/vite-gameface-style-transformer/getting-started/)is the recommended approach for Gameface projects.

Standard Tailwind and UnoCSS classes use CSS characters (`:`, `[`) that Gameface’s CSS parser cannot handle directly. The plugin solves this by acting as a pre-compiler: it sanitizes your HTML/JSX templates, safely extracts inline styles into atomic classes, and warns you about Gameface-unsupported CSS constraints at build time.

```bash
npm install vite-plugin-gameface-styles unocss
```

The plugin is framework-agnostic and supports SolidJS, React, Vue, Svelte, and vanilla HTML.
