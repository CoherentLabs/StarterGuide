# Section Overview: Prototyping an Inventory

> Learn the core principles of Gameface UI by translating a structural wireframe into an interactive prototype.

> Documentation index: https://guide.coherent-labs.com/llms.txt lists every page of this documentation as Markdown; the full text is in https://guide.coherent-labs.com/llms-full.txt.

Source: https://guide.coherent-labs.com/planning-and-setup/the-prototyping-workflow/section-overview/

In this section, we will walk through the process of building a simple inventory screen for an RPG game using Gameface UI.

This walkthrough covers the core layout and component principles of Gameface UI, showing you how to leverage the boilerplate to move fast without manually writing complex CSS and HTML for every box on the screen.

We believe the true power of Gameface UI lies in its ability to facilitate rapid prototyping and quickly test design layouts. For that reason, we are diving into a hands-on build rather than providing a dry explanation of the features.

**Prerequisites:** Before continuing, ensure you have the Gameface UI boilerplate installed and a new `inventory` view running in your Player.

If you need to set up your environment, return to the Prototyping and Developing article.

## What We Will Build

For this walkthrough, we will build a simple inventory screen for an RPG game . The screen will consist of three main panels:

1. A left navigation panel with tabs for different menu categories.
2. A center panel displaying a grid of item slots.
3. A right panel showing detailed information about the selected item, including its name, description, and stats.

We will prototype the wireframe below:

## Core Concepts We Will Cover

Instead of manually writing complex CSS and HTML for every box on the screen, this walkthrough will show you how to leverage the boilerplate to move quickly from design to implementation.

Throughout this process, you will learn how to:

- **Structure Scalable Layouts:** Use Gameface UI’s Layout components to quickly structure the prototype.
- **Generate Grids:** Use the `<Grid>` component to automatically generate the item slots in the center panel.
- **Use & Customize Pre-built Components:** Utilize our component library to simplify adding fully functional components like the dropdown and checkbox, and adjust their default styles to fit the look.
- **Add Frontend State:** Wire up basic active states for some elements.
- **Write Reusable Styles:** Use the built-in SASS CSS library to customize the look of our prototype and reuse styles.
- **Reuse Logic:** Take repeatable logic and make a reusable custom component .
- **Manage Assets:** Properly load custom fonts and UI SVG icons using Vite’s asset pipeline.

### Project assets

To follow along with this walkthrough, download the provided starter assets, which include the necessary font and SVG icons. Extract the contents into your project’s `src/assets/` directory.

**📥 Download the Starter Assets (inventory-assets.zip)**

**Asset Credits:** The “Cinzel” font is provided by Google Fonts under the SIL Open Font License. The UI icons are provided by [game-icons.net](https://game-icons.net) under the CC BY 3.0 license.
