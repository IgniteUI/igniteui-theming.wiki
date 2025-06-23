# Using Custom Tailwind Utility Classes

The **Ignite UI Theming** package provides Tailwind-compatible utility classes for colors, typography, and shadows—built on top of the Ignite UI design token system. These classes can be used in **any frontend framework** that supports Tailwind CSS.

This guide walks you through installing Tailwind and integrating Ignite UI’s utility classes into your project.

---

## Tailwind Setup

Start by installing Tailwind CSS for your framework by following the [official Tailwind installation guide](https://tailwindcss.com/docs/installation).

Once Tailwind is set up, import both Tailwind and the Ignite UI theming configuration in your global stylesheet.

```css
@import 'tailwindcss';
@import 'node_modules/igniteui-theming/tailwind/theme.css';
```

If your project uses `sass` for styling, you should import the `theme.scss` from the sass folder.

```scss
@import "tailwindcss";
@import "node_modules/igniteui-theming/sass/tailwind/theme.scss";
```

>Ensure these paths resolve correctly from node_modules.

## Including a Theme Preset
If you haven’t already included a theme in your project—or if you'd like to apply a specific set of theme variables—you can use one of the available [predefined themes](https://www.infragistics.com/products/ignite-ui-angular/angular/components/themes/sass/global-themes#available-themes) by adding it to your global styles configuration (e.g., angular.json, vite.config.js, or webpack.config.js).
Example:
```json
"styles": [
    "src/styles.css",
    "node_modules/igniteui-theming/tailwind/presets/material-light.css"
],
```
>You can replace `material-light.css` with any other preset available in the `igniteui-theming/tailwind/presets/` directory.

## Available Ignite UI Utility Classes

These classes extend Tailwind with Ignite UI tokens:

### Color Classes

* `bg-primary-500`, `text-secondary-800`, `border-error-300`, etc.
* Each color includes its contrast variant:
`text-primary-500-contrast`, `bg-surface-300-contrast`, etc.

Based on [Ignite UI Color Palettes](https://www.infragistics.com/products/ignite-ui-angular/angular/components/themes/palettes)


### Shadow / Elevation Classes

* `shadow-elevation-0` to `shadow-elevation-24`

Based on [Igniteui UI Elevations](https://www.infragistics.com/products/ignite-ui-angular/angular/components/themes/elevations)


### Typography Utility Classes

* `type-style-h1`, `type-style-h2`, ..., `type-style-body-2`, etc.

Applies all font properties (size, weight, spacing, line-height) according to the [Ignite UI type scale](https://www.infragistics.com/products/ignite-ui-angular/angular/components/themes/typography)

**NOTE: The typography utility classes work only when not nested inside an `ig-typography` block.**

***

All class names follow standard Tailwind naming conventions, so they can be combined with other Tailwind classes.