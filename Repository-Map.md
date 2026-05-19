This page explains how the `blogger-theme-moribund-institute` repository is organized.

The goal of this repo is to keep the Blogger theme maintainable. Blogger normally stores everything inside one large XML file, but this repository splits the theme into readable parts: live XML, reusable XML templates, extracted theme fragments, CSS modules, page HTML, docs, and screenshots.

## Top-level structure

```text
.
├── css/
├── docs/
├── pages/
├── screenshots/
├── theme-parts/
├── xml/
├── LICENSE
└── README.md
```

## `xml/`

The `xml/` directory stores full Blogger XML files.

```text
xml/
├── live/
│   └── moribund-institute-live.xml
└── templates/
    └── moribund-institute-template.xml
```

### `xml/live/`

This contains the current exported Blogger theme.

```text
xml/live/moribund-institute-live.xml
```

Use this file when backing up, restoring, or importing the live Moribund Institute Blogger theme.

### `xml/templates/`

This is for cleaned reusable Blogger XML templates.

The template XML should eventually remove or replace Moribund Institute-specific details, such as exact links, project names, images, and account-specific Blogger settings.

## `theme-parts/`

The `theme-parts/` directory contains extracted pieces of the Blogger XML.

```text
theme-parts/
├── live/
│   ├── footer.html
│   ├── header.html
│   └── scripts.js
└── templates/
    ├── footer-template.html
    ├── header-template.html
    └── scripts-template.html
```

### `theme-parts/live/`

These are fragments from the actual live theme.

Use this folder when editing the current Moribund Institute header, footer, or scripts without digging through the full Blogger XML.

Important files:

```text
theme-parts/live/header.html
theme-parts/live/footer.html
theme-parts/live/scripts.js
```

### `theme-parts/templates/`

These are reusable versions of the theme parts.

Use placeholders here instead of live Moribund Institute URLs.

Example placeholder style:

```html
<a href='YOUR_PROJECT_URL_HERE'>Project Link</a>
```

## `css/`

The `css/` directory contains the readable CSS source.

```text
css/
├── bundles/
├── page-styles/
├── sections/
└── full-theme.css
```

### `css/full-theme.css`

This is the assembled full CSS for the Blogger theme.

Use this when copying a complete CSS update back into Blogger’s:

```xml
<b:skin><![CDATA[
  ...
]]></b:skin>
```

### `css/sections/`

This folder breaks the theme CSS into smaller pieces.

```text
css/sections/
├── 00-tokens.css
├── 01-reset-base.css
├── 02-typography-links.css
├── 03-buttons.css
├── 04-header.css
├── 05-branding.css
├── 06-navigation.css
├── 07-catalog-mega-dropdown.css
├── 08-terminal-search.css
├── 09-workspace-layout.css
├── 10-side-panels.css
├── 11-main-canvas.css
├── 12-posts.css
├── 13-pagination.css
├── 14-widgets-labels.css
├── 15-archive-widget.css
├── 16-table-of-contents.css
├── 17-scrollbars.css
├── 18-footer.css
├── 19-responsive-mobile-tablet.css
├── 20-responsive-small-screens.css
└── 21-responsive-desktop.css
```

Each file should contain one logical chunk of the theme.

For example:

```text
00-tokens.css
```

stores theme variables.

```text
07-catalog-mega-dropdown.css
```

stores the Khan Academy-style catalog dropdown.

```text
18-footer.css
```

stores the terminal footer styles.

### Duplicate cleanup note

There may be older duplicate section files such as:

```text
03-header.css
04-catalog-dropdown.css
09-footer.css
```

The preferred long-term numbered set is:

```text
04-header.css
07-catalog-mega-dropdown.css
18-footer.css
```

Those duplicates can be cleaned up later after confirming which files contain the current CSS.

### `css/bundles/`

Bundles are for people who want to copy only part of the design.

```text
css/bundles/
├── catalog-dropdown-kit.css
├── footer-kit.css
├── header-kit.css
├── post-reading-kit.css
└── sidebar-kit.css
```

Examples:

```text
header-kit.css
```

should gather the CSS needed for the header.

```text
catalog-dropdown-kit.css
```

should gather the CSS needed for the catalog mega dropdown.

```text
sidebar-kit.css
```

should gather the CSS needed for the Browse and Contents panels.

### `css/page-styles/`

This folder stores CSS for specific Blogger pages.

```text
css/page-styles/
├── archive-page.css
├── catalog-page.css
└── wandering-wikis-page.css
```

Use this when a Blogger page needs special styling that should not be part of the entire theme.

## `pages/`

The `pages/` directory stores Blogger page HTML.

```text
pages/
├── live/
│   ├── projects/
│   ├── subjects/
│   └── system/
└── templates/
```

## `pages/live/`

These are real pages used on the Moribund Institute Blogger.

### `pages/live/subjects/`

Subject hub pages.

```text
pages/live/subjects/
├── 000-general-works.html
├── 100-philosophy.html
├── 200-religion.html
├── 300-social-science.html
├── 400-language.html
├── 500-pure-science.html
├── 600-applied-sciences.html
├── 700-arts-and-recreation.html
├── 800-literature.html
└── 900-history-and-geography.html
```

These correspond to the broad Dewey-style subject map used by the Moribund Institute.

### `pages/live/system/`

System-level pages for site navigation and app-readable structure.

```text
pages/live/system/
├── archive.html
├── catalog.html
├── categories.html
└── morlms-manifest.html
```

Recommended meaning:

```text
catalog.html
```

The curated human-facing table of contents.

```text
categories.html
```

The Blogger label/tag directory.

```text
archive.html
```

The chronological site archive.

```text
morlms-manifest.html
```

The root manifest for future offline LMS tools.

### `pages/live/projects/`

Project hub pages belong here.

Examples that may eventually live here:

```text
wandering-wikis.html
mordictionary.html
audiobook-gaming.html
wearyourdictionary.html
```

## `pages/templates/`

Reusable Blogger page skeletons.

```text
pages/templates/
├── archive-template.html
├── categories-template.html
├── project-page-template.html
└── subject-page-template.html
```

Use these when creating new Blogger pages without starting from scratch.

## `docs/`

The `docs/` folder contains written documentation.

```text
docs/
├── css-modules.md
├── install-blogger-theme.md
├── labels-and-categories.md
├── repository-map.md
└── wandering-wikis-link-map.md
```

These docs can also be copied or adapted into the GitHub Wiki.

Suggested relationship:

```text
docs/
```

is version-controlled documentation inside the repo.

```text
GitHub Wiki
```

is the public reader-friendly documentation area.

## `screenshots/`

Screenshots used in the README and documentation.

```text
screenshots/
└── home-page-moribund-institute.png
```

Keep screenshot filenames lowercase and descriptive.

Good:

```text
home-page-moribund-institute.png
catalog-dropdown.png
mobile-layout.png
```

Avoid spaces in new screenshot filenames.

## Recommended editing flow

For normal theme work:

```text
1. Edit a readable source file.
2. Test the change in Blogger.
3. Export the updated Blogger XML.
4. Save the export into xml/live/moribund-institute-live.xml.
5. Commit the updated source file and XML together.
```

Example:

```bash
git status
git add theme-parts/live/header.html xml/live/moribund-institute-live.xml
git commit -m "Update live Blogger header"
git push
```

## What belongs where?

### I changed the Blogger header

Put it in:

```text
theme-parts/live/header.html
```

If the CSS changed too, also update:

```text
css/sections/04-header.css
css/full-theme.css
xml/live/moribund-institute-live.xml
```

### I changed the footer

Put it in:

```text
theme-parts/live/footer.html
```

If the CSS changed too, also update:

```text
css/sections/18-footer.css
css/full-theme.css
xml/live/moribund-institute-live.xml
```

### I changed JavaScript

Put it in:

```text
theme-parts/live/scripts.js
```

Then copy the Blogger-safe version into the live XML if needed.

### I made a new Blogger page

Put the live page HTML in:

```text
pages/live/
```

Use:

```text
pages/live/system/
```

for site pages like Catalog, Categories, Archive, and MorLMS Manifest.

Use:

```text
pages/live/subjects/
```

for school subject pages.

Use:

```text
pages/live/projects/
```

for project hub pages.

### I made a reusable page skeleton

Put it in:

```text
pages/templates/
```

### I made page-specific CSS

Put it in:

```text
css/page-styles/
```

### I made reusable CSS chunks

Put them in:

```text
css/sections/
```

or:

```text
css/bundles/
```

## Important Blogger XML notes

Blogger XML is strict.

Use:

```html
&amp;
```

instead of:

```html
&
```

Use CDATA for larger scripts:

```html
<script type='text/javascript'>
//<![CDATA[
console.log('Blogger-safe script');
//]]>
</script>
```

When in doubt, keep the readable source in this repository and only paste the final Blogger-safe version into the XML.

## Related Wiki Pages

- [[Install the Blogger Theme]]
- [[Editing the Live XML]]
- [[Theme Parts]]
- [[CSS Modules]]
- [[Blogger Pages]]
- [[Labels and Categories]]
- [[Catalog vs Categories vs Archive]]
- [[MorLMS Manifest]]
- [[Troubleshooting Blogger XML]]
