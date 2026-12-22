---
title: Exported Resource Commands
layout: page
api_section: theme
back:
  - top: /themes
links:
  - title: Templates
    url: /themes/templates
  - title: HTML Escaping
    url: /themes/escape-html
---

All four inline commands use the same filename/location syntax:

```text
:(pathTo "assets/data.json" from "theme"):
:(load "stacks.css" from "site"):
:(load "stacks.js" from "layout"):
:(preload "stacks.css" from "page"):
:(preload "assets/font.woff2" from "theme"):
:(modulepreload "assets/app.mjs" from "theme"):
```

Arguments are quoted literals. Locations are exactly `"site"`, `"theme"`, `"layout"`, or `"page"`. Filenames can include nested relative folders, spaces and Unicode. Absolute paths, parent/current-directory components, empty path components, backslashes, external URLs, query strings, fragments and control characters are rejected. The commands need no closing `end` and work inside conditionals, loops and custom delimiters.

| Command | Result |
| --- | --- |
| `pathTo` | Encoded, unversioned exported path. Does not inspect existence, emptiness, contents or fingerprints; an empty or missing file still gets its calculated path. |
| `load` | Stylesheet link for CSS, classic script tag for JS, or module script tag for MJS. Other file types produce nothing. |
| `preload` | `link rel="preload"`, with the resource destination and known MIME type. Stylesheets use `as="style"`, scripts `as="script"`, fonts `as="font"`, images `as="image"`, and other data `as="fetch"`. Font/fetch preloads include anonymous `crossorigin`. |
| `modulepreload` | `link rel="modulepreload"` for JS/MJS. CSS, JSON and TXT modules specify `as="style"`, `as="json"` or `as="text"`; browser support for these non-JavaScript modules varies. Other types produce nothing. |

`load`, `preload` and `modulepreload` emit nothing for missing or empty resources. CSS/JS/MJS whitespace, an initial BOM, block comments and JavaScript line comments do not count as code. Generated non-code text containing only whitespace is also empty. Static non-code resources are checked for nonzero bytes; this does not validate their format.

These are resource references, not HTML component generators. No manifest, favicon, font-face, audio/video, object or image-element markup is generated. A preload schedules a fetch; it does not apply a stylesheet, execute a script, or consume data. Module preloading prepares a module without executing it. Matching CORS/credentials settings are required when subsequently consuming a preloaded resource.

## Locations

- `site`: `/site-assets`, including generated site resources and exported shared resource subfolders.
- `theme`: the current renderer theme's exported folder.
- `layout`: the current layout's exported folder, including its customized theme CSS/JS.
- `page`: the current page's exported files folder.

Page/layout origins are preserved separately from legacy `assetPath` aliases, which theme rendering can redirect. These commands reference exported files; they do not render an arbitrary HTML template partial into a new standalone file.

## Export timing, caching and versioning

The resource commands can reference prepared output before its export write finishes. Content checks use the output for the current export, rather than relying on an older file left on disk.

Publishing cache busting uses the same content-based URL for matching `load`, `preload` and `modulepreload` references to CSS/JS/MJS. Preview is unversioned. `pathTo` deliberately performs only path generation and does not add a fingerprint query.

Empty generated CSS/JS/MJS is omitted and stale copies removed. Other generated files retain their existing export behavior; only their references are conditional. Source contents are not rewritten. Repeated statements emit repeated tags.

Theme CSS/JS is generated before rendering the theme's HTML, so a conditional reference sees this render's output. Adopting these commands in bundled or third-party themes remains an authoring choice.

## Examples: pathTo

Link to a document exported beneath the site's assets folder:

```html
<a href=":(pathTo "downloads/Project Guide.pdf" from "site"):">Download the guide</a>
```

The generated path is `/site-assets/downloads/Project%20Guide.pdf`. `pathTo` returns the path alone, so the author supplies the surrounding HTML. It returns this same path even if the document is absent or empty; it neither exports the document nor guarantees that the link will resolve.

Reference a theme asset from CSS:

```html
<style>
.banner {
    background-image: url(":(pathTo "assets/pattern.webp" from "theme"):");
}
</style>
```

Reference generated page data from JavaScript:

```html
<script>
fetch(":(pathTo "data/settings.json" from "page"):")
    .then(response => response.json())
    .then(settings => console.log(settings));
</script>
```

The page file must already be configured for export. These examples use literal filenames; `pathTo` does not evaluate a filename variable.

## Examples: load

Place stylesheet loads in the page head, from general to specific:

```html
:(load "stacks.css" from "site"):
:(load "stacks.css" from "layout"):
:(load "stacks.css" from "page"):
```

For nonempty site CSS, the first statement produces this tag when cache busting is off:

```html
<link rel="stylesheet" type="text/css" media="all" href="/site-assets/stacks.css" />
```

Load a classic script or a module script where it should execute:

```html
:(load "stacks.js" from "page"):
:(load "assets/app.mjs" from "theme"):
```

`.js` produces a classic script tag; `.mjs` produces a module script tag. A `.js` file used as a module instead needs author-supplied `<script type="module">` markup with `pathTo`, or an import from another module. The `modulepreload` command alone does not change a later classic script into a module.

Loading a nonexistent file or a generated script containing only comments emits no tag:

```html
:(load "missing.js" from "page"):
:(load "comments-only.js" from "layout"):
```

`load` does not generate tags for JSON, fonts or images; use `pathTo` when supplying your own markup/code, or `preload` when requesting an early fetch. Do not wrap `load` output in another `<script>` or `<link>` tag, and do not escape its returned markup with `escapeHTML`.

## Examples: preload

Preload a stylesheet in the head, then apply it using `load`:

```html
<head>
    :(preload "stacks.css" from "layout"):
    :(load "stacks.css" from "layout"):
</head>
```

Preload a script in the head, then load it at the intended execution point:

```html
<head>
    :(preload "stacks.js" from "page"):
</head>
<body>
    <!-- The page's content goes here. -->
    :(load "stacks.js" from "page"):
</body>
```

These abbreviated examples show placement, not a complete replacement for a theme's page template or its required `content.*` injections. Matching `preload` and `load` statements use the same URL, including the content-hash query when publishing cache busting is enabled. A preload placed immediately beside an easily discovered load may offer little benefit; use it selectively for resources needed soon.

Fonts and application data can also be preloaded:

```html
:(preload "assets/fonts/body.woff2" from "theme"):
:(preload "data/settings.json" from "page"):
```

For a theme whose exported folder is `/site-assets/themes/example.theme`, the font statement produces:

```html
<link rel="preload" href="/site-assets/themes/example.theme/assets/fonts/body.woff2" as="font" type="font/woff2" crossorigin />
```

The data statement uses `as="fetch"`, `type="application/json"` and `crossorigin`. These statements initiate early fetching only. The page still needs the appropriate CSS or JavaScript to consume the resources, and its request mode/credentials must match the preload.

## Example: modulepreload

Prepare a module early, then execute it through its module-script load:

```html
<head>
    :(modulepreload "assets/app.mjs" from "theme"):
</head>
<body>
    :(load "assets/app.mjs" from "theme"):
</body>
```

The preload does not execute the module. Non-JavaScript module destinations have browser-dependent support, as described above.
