# Theme Parts

Theme parts are extracted pieces of the Blogger XML that are easier to edit, review, and reuse outside the full theme file.

Blogger themes often become one large XML document where the header, footer, scripts, widgets, styles, and page structure all live together. This repository keeps extracted theme fragments in `theme-parts/` so the important pieces can be edited like normal HTML and JavaScript.

## Theme parts folder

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

## Live theme parts

The `theme-parts/live/` folder stores fragments copied from the current Moribund Institute Blogger theme.

```text
theme-parts/live/header.html
theme-parts/live/footer.html
theme-parts/live/scripts.js
```

These files are for maintaining the actual live site.

### `header.html`

The live header file should contain the Blogger header markup.

This may include:

- top header row
- Browse button
- site branding
- logo
- Contents button
- bottom navigation row
- Catalog dropdown
- Blogger search form

The header is one of the most frequently edited parts of the theme, so keeping it outside the full XML makes changes easier to track.

### `footer.html`

The live footer file should contain the Blogger footer markup.

This may include:

- footer link directories
- project links
- social links
- wiki resource links
- source repository link
- copyright/license message
- back-to-top button

The footer is a good place for links that matter but do not need to live in the main navigation.

### `scripts.js`

The live scripts file should contain the JavaScript used by the theme.

This may include:

- Browse panel toggle behavior
- Contents panel toggle behavior
- mobile panel behavior
- back-to-top behavior
- Catalog dropdown behavior
- keyboard shortcuts
- resize handling

When this JavaScript is copied into Blogger XML, it may need to be wrapped in CDATA.

Example Blogger-safe wrapper:

```html
<script type='text/javascript'>
//<![CDATA[
  // JavaScript goes here.
//]]>
</script>
```

## Template theme parts

The `theme-parts/templates/` folder stores reusable versions of the live parts.

```text
theme-parts/templates/header-template.html
theme-parts/templates/footer-template.html
theme-parts/templates/scripts-template.html
```

These should be safer for other people to copy.

Use placeholders instead of live Moribund Institute-specific URLs.

Example:

```html
<a href='YOUR_PROJECT_URL_HERE'>Project Link</a>
```

Instead of:

```html
<a href='https://example-specific-live-site.com'>Project Link</a>
```

## Live vs template

Use this rule:

```text
theme-parts/live/
```

is for the real Moribund Institute Blogger.

```text
theme-parts/templates/
```

is for reusable public theme parts.

## How to edit a theme part

Recommended workflow:

```text
1. Edit the theme part file.
2. Test the updated fragment in Blogger.
3. Copy the working version into the full Blogger XML.
4. Export the updated Blogger XML.
5. Save the export to xml/live/moribund-institute-live.xml.
6. Commit both the readable part and the XML export.
```

Example:

```bash
git status
git add theme-parts/live/header.html xml/live/moribund-institute-live.xml
git commit -m "Update live Blogger header"
git push
```

## What belongs in theme parts?

Theme parts are for structural pieces of the theme.

Good candidates:

```text
header.html
footer.html
scripts.js
sidebar-left.html
sidebar-right.html
catalog-dropdown.html
```

Not ideal candidates:

```text
entire Blogger XML
entire CSS theme
individual blog posts
page-specific content
```

CSS should usually live in:

```text
css/
```

Page HTML should usually live in:

```text
pages/
```

## Where CSS belongs

Header, footer, and dropdown CSS should not be hidden inside `header.html` or `footer.html` unless you are making a fully self-contained snippet.

Preferred structure:

```text
css/sections/04-header.css
css/sections/07-catalog-mega-dropdown.css
css/sections/18-footer.css
```

The live HTML stays in:

```text
theme-parts/live/header.html
theme-parts/live/footer.html
```

The CSS stays in:

```text
css/sections/
```

The assembled full theme CSS can be generated manually or with MorStyleBinder, then saved as:

```text
css/full-theme.css
```

## Blogger XML safety notes

Blogger XML is strict.

Use:

```html
&amp;
```

instead of:

```html
&
```

For example:

```html
Science &amp; Mathematics
```

not:

```html
Science & Mathematics
```

For JavaScript, use a CDATA wrapper when pasting into Blogger XML:

```html
<script type='text/javascript'>
//<![CDATA[
document.addEventListener('DOMContentLoaded', () => {
  console.log('Blogger-safe script');
});
//]]>
</script>
```

## Catalog dropdown as a theme part

The Catalog dropdown can be treated as a sub-part of the header.

Possible future structure:

```text
theme-parts/live/header.html
theme-parts/live/catalog-dropdown.html
css/sections/07-catalog-mega-dropdown.css
```

This would let people reuse only the dropdown without copying the entire header.

## Related tools

Theme parts can be edited, previewed, exported, or generated with helper tools.

### MorBlocks Workbench

MorBlocks Workbench is a standalone desktop workbench for building, previewing, testing, and exporting modular web UI blocks.

It is especially relevant for this Blogger theme because it supports:

- Blogger widgets
- CMS embed targets
- HTML fragments
- Web Components
- small reusable UI blocks
- responsive previewing
- export-to-Blogger workflows

MorBlocks can help create portable blocks that may later be pasted into Blogger posts, Blogger pages, or theme fragments.

Repository:

```text
https://github.com/MoribundMurdoch/morblocks
```

### MorStyleBinder

[MorStyleBinder](https://github.com/MoribundInstitute/mor-style-binder) is a desktop workbench for managing Blogger theme CSS as smaller, safer files instead of one giant style block.

It is useful for this Blogger theme because it can:

- bind modular CSS files from `src_css/` into one generated bundle
- export a normal `bundle.css`
- export a Blogger-safe `<b:skin><![CDATA[ ... ]]></b:skin>` wrapper as `blogger-theme.xml`
- copy the generated bundle to the clipboard
- open the export folder so the generated files are easy to find
- inspect a monolithic theme file placed in `import.css`
- split a monolithic theme back into separate CSS files using markers like:

```css
/* --- filename.css --- */
```

Example import format:

```css
/* --- 01_base.css --- */
body {
  margin: 0;
}

/* --- 02_links.css --- */
a {
  text-decoration: underline;
}
```

MorStyleBinder is especially helpful when moving between these two workflows:

```text
many readable CSS files → one Blogger-ready theme export
```

and:

```text
one large Blogger/theme CSS file → many readable CSS files
```

The app also includes overwrite safety features. When imported sections would replace existing files, it previews the files first, shows the exact names that will be overwritten, and backs up overwritten sheets into `src_css_backup/`.

For this repository, MorStyleBinder can help maintain:

```text
css/sections/
css/full-theme.css
blogger-theme.xml
```

Repository:

```text
https://github.com/MoribundInstitute/mor-style-binder
```


## Suggested future theme parts

The current live parts are:

```text
header.html
footer.html
scripts.js
```

Useful future additions could be:

```text
theme-parts/live/catalog-dropdown.html
theme-parts/live/sidebar-left.html
theme-parts/live/sidebar-right.html
theme-parts/live/search-form.html
theme-parts/live/table-of-contents-widget.html
```

Template versions could mirror them:

```text
theme-parts/templates/catalog-dropdown-template.html
theme-parts/templates/sidebar-left-template.html
theme-parts/templates/sidebar-right-template.html
theme-parts/templates/search-form-template.html
theme-parts/templates/table-of-contents-widget-template.html
```

## Relationship to the full Blogger XML

Theme parts are easier to edit, but Blogger still needs a complete XML file.

The complete live XML is stored at:

```text
xml/live/moribund-institute-live.xml
```

Think of the files this way:

```text
theme-parts/
```

Readable fragments for humans.

```text
css/
```

Readable style modules and bundles.

```text
pages/
```

Readable Blogger page HTML.

```text
xml/live/
```

The full Blogger import/export file.

## Related wiki pages

- [[Repository Map]]
- [[Editing the Live XML]]
- [[CSS Modules]]
- [[Blogger Pages]]
- [[Troubleshooting Blogger XML]]