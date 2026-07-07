# Apple-style Design System

> `test` 폴더에서 HTML / 슬라이드를 만들 때 쓰는 공용 디자인 언어.
> 토큰·컴포넌트 구현은 [`apple-theme.css`](apple-theme.css)에 있고, 이 문서는 원칙 원문입니다.
> 시작하려면: [`template.html`](template.html) (페이지) · [`slides.html`](slides.html) (발표) 를 복사해서 쓰세요.

## Overview

Apple's web presence is a masterclass in **reverent product photography framed by near-invisible UI**. Every page is a stack of edge-to-edge product "tiles" — alternating light and dark canvases, each centered on a hero headline, a one-line tagline, two tiny blue pill CTAs, and an impossibly crisp product render. Nothing competes with the product. Typography is confident but quiet; color is either pure white, an off-white parchment, or a near-black tile; interactive elements are a single, quiet blue.

Density is unusually low even by contemporary SaaS standards. Each tile occupies roughly one viewport, and there is no decorative chrome — no borders, no gradients, no decorative frames, no shadows on headlines. Elevation appears only when a product image rests on a surface (a single soft `rgba(0, 0, 0, 0.22) 3px 5px 30px` drop for visual weight). The result is a catalog that feels more like a museum gallery: the wall disappears and the artifact takes over.

Store and shop surfaces retain the same chassis but switch modes. The product configurator (iPhone 17 Pro, accessories grid) introduces a tight grid of white utility cards at `{rounded.lg}` (18px) radius with a thin border, paired with a persistent thin sub-nav strip. The environment page leans darker and more editorial. Across all five surfaces the typographic system, spacing rhythm, and the single blue accent are consistent — this is one design language expressed at different volumes.

**Key Characteristics:**
- Photography-first presentation; UI recedes so the product can speak.
- Alternating full-bleed tile sections: white/parchment ↔ near-black, with the color change itself acting as the section divider.
- Single blue accent (`{colors.primary}` — #0066cc) carries every interactive element. No second brand color exists.
- Two button grammars: tiny blue pill CTAs (`{rounded.pill}`) and compact utility rects (`{rounded.sm}`).
- SF Pro Display + SF Pro Text — negative letter-spacing at display sizes for the signature "Apple tight" headline feel.
- Whisper-soft elevation used only when a product image needs to breathe — exactly one drop-shadow in the entire system.
- Tight two-row nav: slim `{component.global-nav}` + product-specific `{component.sub-nav-frosted}` with persistent right-aligned primary CTA.
- Section rhythm across multiple pages: light hero → dark product tile → light utility tile → dark tile → parchment footer — a predictable pulse.

## Colors

### Brand & Accent
- **Action Blue** (`--primary` — #0066cc): The single brand-level interactive color. All text links, all blue pill CTAs ("Learn more", "Buy"), and the focus ring root. Press state shifts darker via the active scale transform rather than a hex change.
- **Focus Blue** (`--primary-focus` — #0071e3): A marginally brighter sibling, reserved for the keyboard focus ring (`outline: 2px solid`).
- **Sky Link Blue** (`--primary-on-dark` — #2997ff): A brighter blue used on dark surfaces for in-copy links, where Action Blue would disappear against the tile.

### Surface
- **Pure White** (`--canvas` — #ffffff) · **Parchment** (`--parchment` — #f5f5f7) · **Pearl Button** (`--pearl` — #fafafc)
- **Near-Black Tiles** — `--tile-1` #272729 (primary), `--tile-2` #2a2a2c (micro-step lighter), `--tile-3` #252527 (micro-step darker)
- **Pure Black** (`--black` — #000000): true void — video backgrounds, the global nav bar.
- **Translucent Chip Gray** (`--chip-translucent` — rgba(210,210,215,0.64)): circular control buttons over photography.

### Text
- **Near-Black Ink** (`--ink` — #1d1d1f): every headline and body paragraph on light surfaces (not pure black — keeps it photographic).
- **Body On Dark** (#ffffff) · **Body Muted** (`--body-muted` — #cccccc, secondary on dark) · **Ink Muted 80** (`--ink-80` — #333333) · **Ink Muted 48** (`--ink-48` — #7a7a7a, disabled / legal).

### Hairlines
- **Divider Soft** (`--divider-soft` — #f0f0f0) · **Hairline** (`--hairline` — #e0e0e0).

### Brand Gradient
**No decorative gradients.** Atmosphere comes from photography, never from a CSS gradient. Apple ships zero gradient design tokens.

## Typography

### Font Family
- **Display**: `SF Pro Display, system-ui, -apple-system, sans-serif` (sizes ≥ 19px)
- **Body / UI**: `SF Pro Text, system-ui, -apple-system, sans-serif` (< 20px)

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| hero-display | 56px | 600 | 1.07 | -0.28px | Hero headline — "Apple tight" |
| display-lg | 40px | 600 | 1.10 | 0 | Tile headlines |
| display-md | 34px | 600 | 1.47 | -0.374px | Section heads |
| lead | 28px | 400 | 1.14 | 0.196px | Product tile subcopy |
| lead-airy | 24px | 300 | 1.5 | 0 | Environment leads (rare weight 300) |
| tagline | 21px | 600 | 1.19 | 0.231px | Sub-tile tagline; sub-nav category |
| body-strong | 17px | 600 | 1.24 | -0.374px | Inline strong |
| body | 17px | 400 | 1.47 | -0.374px | Default paragraph |
| dense-link | 17px | 400 | 2.41 | 0 | Footer link lists |
| caption | 14px | 400 | 1.43 | -0.224px | Captions, button text |
| caption-strong | 14px | 600 | 1.29 | -0.224px | Emphasized captions |
| button-large | 18px | 300 | 1.0 | 0 | Store hero CTAs (rare weight 300) |
| fine-print | 12px | 400 | 1.0 | -0.12px | Fine print |
| micro-legal | 10px | 400 | 1.3 | -0.08px | Micro legal |

### Principles
- **Negative letter-spacing at display sizes** (17px+): -0.12 → -0.374px. The "Apple tight" cadence. Never at ≤ 12px.
- **Body copy at 17px, not 16px** — the extra pixel is the reading pace.
- **Weights 300 / 400 / 600 / 700 only.** Weight 500 is deliberately absent. Headlines are 600 (not 700).
- **Line-height is context-specific**: display 1.07–1.19 (tight), body 1.47, footer link stacks 2.41.

### Font Substitutes (off-system)
- Lead the stack with `system-ui, -apple-system, BlinkMacSystemFont` — resolves to real SF Pro on Apple devices.
- **Inter** (Google Fonts) is the closest open substitute; enable `font-feature-settings: "ss03"` for the rounded 'a'.
- Nudge display `letter-spacing` down ~-0.01em; tighten body line-height by 0.03 (1.47 → 1.44) when using Inter.

## Layout
- **Base unit 8px.** Tokens: xxs 4 · xs 8 · sm 12 · md 17 · lg 24 · xl 32 · xxl 48 · section 80.
- **Section vertical padding** 80px inside a tile; tiles stack edge-to-edge with 0 gap (color change = the break).
- **Card padding** 24px. **Button padding** 8–11px × 15–22px.
- **Max width** ~980px text sections · ~1440px product grids · full-bleed hero tiles.
- **Whitespace is the product's pedestal** — ≥ 64px air above a headline, 48–64px below; product renders never crowded. Only the footer goes deliberately dense.

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| Flat | No shadow, no border | Full-bleed tiles, nav, footer, body |
| Soft hairline | 1px `rgba(0,0,0,0.08)` | Utility cards, sub-nav separator |
| Backdrop blur | `backdrop-filter: blur(20px)` on parchment 80% | Sub-nav, floating sticky bar |
| Product shadow | `rgba(0,0,0,0.22) 3px 5px 30px` | Product renders on a surface — the ONLY shadow |

**Exactly one drop-shadow**, applied to product imagery only — never cards, buttons, or text. UI elevation comes from surface-color change and backdrop-blur.

## Shapes

| Token | Value | Use |
|---|---|---|
| none | 0px | Full-bleed tiles (never rounded) |
| xs | 5px | Inline chip links (rare) |
| sm | 8px | Dark utility buttons, inline card imagery |
| md | 11px | Pearl Button capsules |
| lg | 18px | Store / accessories cards |
| pill | 9999px | Blue CTAs, sub-nav buy, chips, search — the signature pill |
| full | 50% | Circular control chips over photography |

## Components (see `apple-theme.css` for classes)
- **global-nav** — 44px black bar, 12px links, right-aligned Search/Bag. → `.global-nav`
- **sub-nav-frosted** — 52px parchment-80% + blur; category name (21/600) left, links + primary CTA right. → `.sub-nav`
- **button-primary** — Action Blue pill, 17/400, padding 11×22, `scale(0.95)` active, 2px focus outline. → `.btn.btn-primary`
- **button-secondary-pill** — ghost pill (transparent, blue text + border). → `.btn.btn-secondary`
- **button-dark-utility** — #1d1d1f rect, 14/400, radius 8. → `.btn.btn-dark`
- **button-pearl-capsule** — #fafafc, 3px soft ring, radius 11. → `.btn.btn-pearl`
- **button-store-hero** — Action Blue, 18/300, padding 14×28. → `.btn.btn-lg`
- **button-icon-circular** — 44×44 translucent chip. → `.btn.btn-circle`
- **product-tile-light / -parchment / -dark / -dark-2 / -dark-3** — full-bleed, 80px vertical, centered stack. → `.tile.tile--light|parchment|dark|dark-2|dark-3`
- **store-utility-card** — white, 1px hairline, radius 18, 24px pad. → `.store-card`
- **configurator-option-chip (+ selected)** — pill, hairline → 2px focus-blue when selected. → `.chip` / `.chip.selected`
- **search-input** — pill, 44px, 17px, 1px `rgba(0,0,0,0.08)`. → `.search-input`
- **footer** — parchment, dense-link 17/2.41 columns, 14/600 headings, 12px legal, 64px pad. → `.footer`

## Do's and Don'ts

### Do
- Use Action Blue (#0066cc) for **every** interactive element — and nothing else.
- Headlines in hero-display / display-lg with negative letter-spacing.
- Body at 17px / 400 / 1.47 / -0.374px — not 16px.
- Alternate light (or parchment) ↔ dark tiles; the color change IS the divider.
- Reserve the pill radius for actions (CTA, chips, search, sticky bar).
- Apply the single product-shadow only to product renders resting on a surface.
- `transform: scale(0.95)` as the active/press state on every button.
- Keep the global nav pure black.

### Don't
- Don't add a second accent color.
- Don't put shadows on cards, buttons, or text.
- Don't use gradients as decorative backgrounds.
- Don't set body copy at weight 500 (ladder is 300/400/600/700).
- Don't round full-bleed tiles.
- Don't tighten body line-height below 1.47.
- Don't mix radii grammars (sm / lg / pill; md Pearl Button is the rare exception).
- Don't use Sky Link Blue on light surfaces — it's dark-tile-only.

## Responsive Breakpoints
- **1440px** content lock · **1068px** small-desktop · **833px** tablet-landscape switch (nav → hamburger, grids halve, tiles 80→48px) · **734px** tablet-portrait · **640px** phone (hero 40→34px) · **480px/419px** small phone (hero → 28px).
- Touch targets ≥ 44×44px. Primary button lands ~44×100px.
- Utility grids: 5-col → 4 (1440) → 3 (1068) → 2 (834) → 1 (640).
