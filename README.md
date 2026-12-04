<p align="center">
  <a href="https://vapor.town">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://vapor.town/brand/vapor-mark-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://vapor.town/brand/vapor-mark-light.svg" />
      <img alt="Vapor" src="https://vapor.town/brand/vapor-mark-dark.svg" width="80" height="80" />
    </picture>
  </a>
</p>

<h1 align="center">vapor-diagrams</h1>

<p align="center">
  Zero-dependency inline SVG diagram engine and CLI for the Vapor suite.
  <br />
  Deterministic light and dark architecture diagrams built on <code>OpenMono Nerd</code> metrics.
  <br />
  <a href="#about">About</a>
  ·
  <a href="#cli-usage">CLI</a>
  ·
  <a href="#library-usage">Library</a>
  ·
  <a href="#built-in-catalog">Catalog</a>
  ·
  <a href="https://vapor.town">vapor.town</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/vapor-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./docs/vapor-light.svg" />
  <img alt="Vapor architecture diagram" src="./docs/vapor-dark.svg" width="100%" />
</picture>

## About

`vapor-diagrams` is a zero-runtime-dependency TypeScript/ESM SVG diagram engine and CLI used across [vapor.town](https://vapor.town) and every Vapor GitHub README. Identical inputs always produce byte-identical, strictly XML-escaped SVGs—with dual-mode icons (`nerd-font` for inline web pages, `vector` for standalone GitHub READMEs).

## Highlights

- **Zero external runtime dependencies** — runs identically in browsers, Cloudflare Workers, Vite/React SSR, and Node 24+.
- **Exact [vapor.town](https://vapor.town) design system** — built-in `dark` and `light` themes with `'OpenMono Nerd'` monospace typography and Swiss-grid layout.
- **Dual-mode icon system** — 21 canonical icons with both exact verified `OpenMono Nerd` v1.001 Unicode codepoints (`iconMode: "nerd-font"` for inline web usage) and crisp 16×16 stroke-based inline SVG paths (`iconMode: "vector"` for standalone GitHub README `<img src="...svg">` with zero tofu boxes).
- **Deterministic & strictly XML-escaped** — identical inputs always produce byte-identical, well-formed SVG output.

## CLI Usage

Requires Node 24+:

```bash
# List built-in canonical Vapor ecosystem diagrams
npx vapor-diagrams list

# Render a built-in diagram to <name>-dark.svg and <name>-light.svg
npx vapor-diagrams render vapor --out docs --name architecture

# Render a custom JSON spec with Nerd Font glyphs
npx vapor-diagrams render ./my-diagram.json --out docs --icon-mode nerd-font

# Render all built-in catalog diagrams
npx vapor-diagrams render-all --out docs
```

## Library Usage

```ts
import { DIAGRAM_CATALOG, renderDiagram } from "vapor-diagrams";

// Standalone vector SVG for GitHub READMEs
const darkSvg = renderDiagram(DIAGRAM_CATALOG["vapor-browser"], {
  theme: "dark",
  iconMode: "vector",
});

// Inline SVG with OpenMono Nerd Font glyphs for vapor.town
const inlineSvg = renderDiagram(DIAGRAM_CATALOG.vapor, {
  theme: "light",
  iconMode: "nerd-font",
});
```

## Built-in Catalog

| ID | Description |
| --- | --- |
| `vapor` | Vapor subscription & task router (`Terminal / Rex / Vapor.app` → `vapord` → `Pooled Accounts` & `Lifecycle Plugins`) |
| `vapor-browser` | `vapor-browser` native `WKWebView` MCP daemon (stdio & Streamable HTTP → `WKWebsiteDataStore` profiles) |
| `vapor-mac` | `Vapor.app` v0.2 (`⌘⇧V` Quick Dispatch, live Tasks/Pool, Sparkle 2 → `vapord` Router + Account Pool → `Rex Session / Tab / Pane` & standalone terminal path) |
| `claude-reset` | `vapor-plugin-claude-reset` 3-step `ResetClaim.tla`-verified reset claim flow |
| `vaportown-auth` | `vapor.town` WebAuthn / Magic Link auth & TLA+ / Lean 4 / PBT / DST verification layers |

## Development

```bash
node --test test/diagrams.test.ts
node src/cli.ts list
node src/cli.ts render-all --out docs
```

## License

MIT © 2026 Hraness · [vapor.town](https://vapor.town)
