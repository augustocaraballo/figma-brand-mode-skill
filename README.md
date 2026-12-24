# Figma brand mode skill

A Claude skill that reads a bank's website and returns its brand as a new mode for a multi-brand design system in Figma.

The design system mirrors the MUI theme. Every bank shares the same 121 variables, and only the values change. The skill reads the site's HTML, CSS custom properties or a screenshot, finds the main call to action, and fills the variables that belong to the brand: primary colors, typography, radii and button height. Everything else keeps the product's default values. The output is a JSON file that Figma imports natively as a new mode of the `styles` collection.

This is a public rebuild made from scratch for my portfolio. The design system, the banks and every value here are fictional.

## What's inside

- `modo-de-marca-figma/SKILL.md`: the skill. Its instructions are in Spanish, the language of the team it was written for.
- `examples/styles-banco-norte.tokens.json`: an example output for Banco Norte, a fictional bank.

## What the output looks like

Each of the 121 variables comes out like this. This is `palette/primary/main` for Banco Norte:

```json
{
  "$type": "color",
  "$value": {
    "colorSpace": "srgb",
    "components": [
      0.0,
      0.5255,
      0.4078
    ],
    "alpha": 1,
    "hex": "#008668"
  },
  "$extensions": {
    "com.figma.scopes": [
      "FRAME_FILL",
      "SHAPE_FILL",
      "TEXT_FILL"
    ],
    "com.figma.codeSyntax": {
      "WEB": "var(--palette-primary-main)"
    }
  }
}
```

## How to use it

1. Add the `modo-de-marca-figma` folder as a skill in Claude.
2. Give Claude a bank's name, its country and its saved website HTML, a URL or a screenshot.
3. Import the JSON into the `styles` collection in Figma as a new mode.

## Design decisions

- **Brand versus product.** The brand enters through a few variables. Status colors, text colors, spacing and the type scale belong to the product and stay the same for every bank.
- **Greys with a hint of the brand.** Each grey keeps the lightness and chroma of the default grey in OKLCH and only takes the hue of the primary color.
- **No guessing.** Values the site doesn't define fall back to clear rules and are listed as inferred.
- **Checked by code.** Before delivering, the skill verifies the JSON has exactly the 121 keys, in order, with matching code syntax.

Made by [Augusto Caraballo](https://github.com/augustocaraballo). MIT License: use it, change it and share it.
