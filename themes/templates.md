---
title: Theme Templates
layout: page
api_section: theme
back:
  - top: /themes
links:
  - title: HTML Escaping
    url: /themes/escape-html
  - title: Exported Resource Commands
    url: /themes/resources
  - title: Runtime Properties
    url: /themes/runtime
  - title: Inheritance
    url: /themes/inheritance
  - title: Reference Themes
    url: /themes/reference-themes
---

Theme templates use `:( ... ):` expressions and YAML frontmatter. This is distinct from the `%...%` template replacement syntax used by normal stack templates.

## Frontmatter

A template begins with YAML between `---` markers:

```yaml
---
id: navitem
title: Navigation Item
description: Renders one page in the navigation tree.
---
```

### id

`id` names the template. Includes and parent-theme overrides resolve templates using this value.

The default top-level page unit has the ID `page`.

### Other properties

Frontmatter may contain strings, numbers, booleans, objects and arrays:

```yaml
---
id: footer
copyright: 2026
footerLinks:
  - title: Privacy
    link: /privacy.html
  - title: Contact
    link: /contact.html
---
```

Properties defined in a template are available to that template. The Sample theme demonstrates that they are also available to templates included by it.

## Property output

```text
:(site.title):
:(page.title):
:(copyright):
```

Whitespace inside an expression is optional in the bundled examples.

Ordinary property output is not automatically HTML-escaped. Use `@escapeHTML` when inserting plain text into HTML text or a quoted attribute:

```html
<title>:(@escapeHTML(page.title)):</title>
```

See [HTML Escaping]({% include docs-root.html %}/themes/escape-html) for quotes, existing entities such as `&nbsp;`, Unicode and complete examples.

## Includes

```text
:(include "head"):
:(include nav):
:( include "foot" ):
```

The bundled themes demonstrate quoted and unquoted template IDs. Quoted IDs are clearer and are recommended for authored documentation and examples.

## Conditions

```text
:( if site.copyright.length ):
    :( site.copyright ):
:( else ):
    :( copyright ):
:( end ):
```

## Loops

```text
:( for navpage in site.pages.children ):
    :( include "navitem" ):
:( end ):
```

The loop variable is visible to templates included from inside the loop. The Sample theme uses this to let `navitem` read `navpage`.

`__index` is demonstrated as the zero-based or sequence index for the current loop iteration; the exact indexing contract should be tested before depending on its first value.

## Functions and operators

The Sample theme demonstrates:

```text
:(if @count(navpage.children) < 1 ):
```

This confirms the `@count` function and ordinary comparison operators in an expression. The complete function and operator set is not described by the schema.

## Standard templates

The bundled Base theme establishes these conventional units:

- `page` — doctype and top-level `<html>` structure.
- `head` — metadata, title and generated stylesheet content.
- `body` — navigation, page body and footer placement.
- `foot` — bottom-of-body content and JavaScript.
- `css` — theme CSS exported as `stacks.css`.
- `js` — theme JavaScript exported as `stacks.js`.

It also includes runtime-provided templates such as `head_meta`, `head_css`, `theme_foot` and `foot_js`. These are demonstrated by Base but are not fully enumerated in the schema.

## Generated CSS and JavaScript

Use `load` to reference nonempty exported stylesheets and scripts. For example, put stylesheet loads in the head and script loads at their intended execution point:

```html
:(load "stacks.css" from "site"):
:(load "stacks.css" from "layout"):
:(load "stacks.css" from "page"):

:(load "stacks.js" from "site"):
:(load "stacks.js" from "layout"):
:(load "stacks.js" from "page"):
```

Layout output includes its customized theme CSS and JavaScript. These commands omit missing or empty files, including CSS/JS files containing only whitespace and comments. Publishing cache-busting values are included when enabled.

Use `pathTo` for a path alone, `preload` for an early fetch, and `modulepreload` for module preparation. See [Exported Resource Commands]({% include docs-root.html %}/themes/resources) for source locations, supported resource types and examples. Existing generated-file URL properties remain documented under [Runtime Properties]({% include docs-root.html %}/themes/runtime).

When inheriting Base, retain its content insertion points and template structure unless you intend to replace them. Resource-loading commands do not insert page content.
