# Moribund Institute Blogger Theme Wiki

Welcome to the wiki for the **Moribund Institute Blogger Theme**.

This project is a terminal-styled Blogger theme kit for the Moribund Institute. It contains the live Blogger XML export, reusable theme fragments, Blogger page HTML, CSS modules, page templates, documentation, and screenshots. The theme is built around a dark terminal/workspace interface with collapsible side panels, command-line search, Blogger labels, Blogger archive navigation, and generated table of contents support.

## Quick Start

New here? Start with these pages:

- [[Repository Map]]
- [[Install the Blogger Theme]]
- [[Editing the Live XML]]
- [[Theme Parts]]
- [[CSS Modules]]
- [[Blogger Pages]]
- [[Labels and Categories]]
- [[Catalog vs Categories vs Archive]]
- [[MorLMS Manifest]]
- [[Wandering Wikis Integration]]
- [[Troubleshooting Blogger XML]]

## What this repository is

This repository is both:

1. the source archive for the live Moribund Institute Blogger theme
2. a reusable Blogger theme kit for people who want to copy specific parts

The main live Blogger XML lives in:

```text
xml/live/moribund-institute-live.xml
```

Reusable and extracted pieces live in folders like:

```text
theme-parts/
css/
pages/
docs/
```

## Main features

- Terminal-style Blogger layout
- Collapsible left Browse panel
- Collapsible right Contents panel
- Command-line search bar
- Blogger-native labels and archive widgets
- Generated table of contents support
- Custom post styling
- Footer link directories
- Reusable page templates
- Extracted header, footer, and JavaScript parts
- CSS modules for people who want only selected pieces

## How the project is organized

The theme is split into readable parts so the full Blogger XML does not become the only source of truth.

```text
xml/live/
```

The live Blogger XML export.

```text
xml/templates/
```

Reusable Blogger XML templates.

```text
theme-parts/live/
```

Extracted live header, footer, and script files.

```text
theme-parts/templates/
```

Reusable versions of the theme parts.

```text
css/sections/
```

Small CSS modules.

```text
css/bundles/
```

Copy-friendly CSS bundles for people who want only a header, footer, sidebar, catalog dropdown, or reading layout.

```text
pages/live/
```

HTML for actual Blogger pages.

```text
pages/templates/
```

Reusable page skeletons.

## Human pages vs app-readable pages

The Moribund Institute Blogger has several kinds of pages:

```text
Catalog
```

The curated human-facing table of contents.

```text
Categories
```

The Blogger label/tag directory.

```text
Archive
```

The chronological site archive.

```text
MorLMS Manifest
```

A machine-readable root index for future offline LMS tools.

## Important design idea

The theme should feel like a self-directed learning terminal, not a generic magazine blog.

It uses:

- dark panels
- light monospace text
- subtle glow
- dashed and dotted borders
- terminal-style labels
- system-panel navigation
- Blogger widgets adapted into a learning interface

## Related project: Wandering Wikis

Wandering Wikis is one of the Moribund Institute projects connected to this theme.

Relevant pieces may live in:

```text
pages/live/projects/
css/page-styles/wandering-wikis-page.css
docs/wandering-wikis-link-map.md
```

## Main repository

```text
https://github.com/MoribundInstitute/blogger-theme-moribund-institute
```

## Suggested next pages to read

- [[Install the Blogger Theme]] if you want to use the XML in Blogger.
- [[Theme Parts]] if you want to edit the header, footer, or scripts.
- [[CSS Modules]] if you want to reuse only pieces of the design.
- [[Blogger Pages]] if you are editing Catalog, Categories, Archive, or project pages.
- [[Troubleshooting Blogger XML]] if Blogger throws XML errors.
