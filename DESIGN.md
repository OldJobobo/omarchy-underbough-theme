# Underbough — Design Notes

## Inspiration & Story

Underbough captures the hushed childhood wonder of sneaking downstairs on Christmas Eve at midnight, crawling beneath the low C9-lit boughs of the Douglas fir, and stepping through the wrapped-gift canyon into an enchanted handcrafted miniature village and classic Rankin/Bass stop-motion claymation realm—before returning at hushed early dawn to empty milk streaks, cookie crumbs, bulging stockings, and tiny keepsakes tucked beneath the tree.

## Surface & Contrast Architecture

The neutral ramp anchors on Midnight Velvet (`#121826`), pulled directly from the dark Christmas Eve living room walls and the draped stop-motion theatrical sky backdrop, stepped down through Deep Bough Navy (`#0D121E`) and Velvet Box Abyss (`#080B14`) and raised cleanly to Bay Window Slate (`#1A2235`) and Frosted Pane Blue (`#25314A`). Primary foreground copy uses warm Clay Snow Cream (`#EDE5D6`, `14.17:1` over `#121826`) paired with Snowdrift Slate (`#A8B3C7`) for secondary labels and Tinsel Mist (`#63728F`) for subdued comments and structural seams.

## Base24 Incandescent C9 & Stop-Motion Accents

Every semantic role maps directly to vintage incandescent glass bulbs and tactile miniature craft with strict bright-slot luminance monotonicity (`base12`–`base17` brighter than `base08`–`base0E`):

- **Filament Amber (`#F0BE59`) & Starlight Filament (`#FAD682`)** — primary accent, warm bulb focus borders, bar highlights, and warnings.
- **C9 Ruby (`#E6645F`) & Candy-Cane Glow (`#F58580`)** — toy-sled crimson, knit stocking red, errors, and destructive states.
- **Bottle-Brush Pine (`#56A876`) & Lit Spruce Needle (`#7AC896`)** — fir evergreens, strings, and healthy states.
- **Frozen Resin Creek (`#60B6C6`) & Windowpane Frost (`#86D4E0`)** — icy pond reflections, frosted glass, and telemetry.
- **C9 Sapphire Bulb (`#6A9CE0`) & Starlit Velvet Blue (`#90B9F2`)** — cool midnight bulb highlights, info links, and secondary border gradients.
- **Shiny-Brite Plum (`#BA88DA`) & Sugarplum Shimmer (`#D3A9EE`)** — vintage glass ornament syntax highlights.
- **Hearth Ember (`#E89252`) & Balsa Toyshop Wood (`#B5825E`)** — warm ember glow, constants, and handcrafted miniature timber.

## Motion & Shell Ergonomics

Hyprland windows settle on a gentle `boughDrift` cubic-bezier curve with `8px` rounding, Filament-Amber-to-Sapphire active borders (`rgb(F0BE59)` to `rgb(6A9CE0)`), soft two-pass frosted glass blur (`size = 7`, `passes = 2`), and deep Velvet Box shadows (`#080B14`).
