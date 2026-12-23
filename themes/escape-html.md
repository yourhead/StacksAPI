---
title: HTML Escaping
layout: page
api_section: theme
back:
  - top: /themes
links:
  - title: Templates
    url: /themes/templates
  - title: Exported Resource Commands
    url: /themes/resources
---

Use `@escapeHTML(value)` to insert plain text into HTML text or a quoted HTML attribute:

```html
<title>:(@escapeHTML(page.title)):</title>
<p>:(@escapeHTML(site.title)):</p>
<a title=":(@escapeHTML(page.title)):" href="/">Home</a>
```

The function returns escaped text, not an HTML tag. Ordinary template output does not automatically apply this function: call it explicitly where plain-text values enter HTML.

## Characters and quotes

The current implementation replaces exactly these five characters with decimal HTML character references:

| Input character | Generated HTML source |
| --- | --- |
| `&` | `&#38;` |
| `<` | `&#60;` |
| `>` | `&#62;` |
| Double quote `"` | `&#34;` |
| Apostrophe / single quote `'` | `&#39;` |

Both kinds of quotes are escaped regardless of whether the surrounding attribute uses single or double quotes. The browser displays the original punctuation; escaping changes the HTML source, not the intended visible text. Keep attribute values quoted: this is not an encoder for unquoted attributes.

For example, given this frontmatter:

```yaml
---
label: Sam's "Studio" & Co.
---
```

These templates:

```html
<p>:(@escapeHTML(label)):</p>
<input value=":(@escapeHTML(label)):">
```

produce:

```html
<p>Sam&#39;s &#34;Studio&#34; &#38; Co.</p>
<input value="Sam&#39;s &#34;Studio&#34; &#38; Co.">
```

Both show `Sam's "Studio" & Co.` to the visitor.

## Existing entities and Unicode

**Pass plain, unescaped text to this function.** It does not recognize, preserve or decode existing entities. An ampersand is escaped even when it starts an entity spelling:

| Input text | Generated HTML source | Browser displays |
| --- | --- | --- |
| `A&nbsp;B` | `A&#38;nbsp;B` | The literal text `A&nbsp;B`, not a non-breaking space |
| `&copy; 2026` | `&#38;copy; 2026` | The literal text `&copy; 2026` |
| `&#169; 2026` | `&#38;#169; 2026` | The literal text `&#169; 2026` |
| `© 2026` | `© 2026` | `© 2026` |
| `&amp;` | `&#38;amp;` | The literal text `&amp;` |

A literal copyright character **©** remains ©; it is not converted to `&copy;` or `&#169;`. A literal non-breaking-space character (Unicode U+00A0) also remains unchanged and retains its non-breaking behavior. Ordinary Unicode characters, including accented letters and emoji, remain unchanged.

For example:

```yaml
---
copyrightText: © 2026 Example & Partners
entityText: A&nbsp;B
---
```

```html
<small>:(@escapeHTML(copyrightText)):</small>
<p>:(@escapeHTML(entityText)):</p>
```

produces:

```html
<small>© 2026 Example &#38; Partners</small>
<p>A&#38;nbsp;B</p>
```

The copyright displays normally, while the second paragraph visibly spells out `A&nbsp;B`.

## Escape once, at the HTML boundary

Escaping twice is not equivalent to escaping once. For example, raw `&` becomes `&#38;` after one pass and `&#38;#38;` after two. Keep stored values as plain text and escape when writing HTML.

HTML markup is also escaped. An input of `<strong>Hello</strong>` becomes `&#60;strong&#62;Hello&#60;/strong&#62;` and displays as literal markup rather than bold text. Do not apply this function to already-rendered Markdown, trusted HTML fragments, or complete tags returned by `load` or `preload` when you intend the browser to interpret their markup.

`escapeHTML` is not a JavaScript, JSON, CSS or URL encoder, and it does not validate URL schemes or sanitize arbitrary HTML. Use the appropriate encoding for those contexts. For exported resource URLs, use `pathTo`; for complete resource-loading tags, use `load`, `preload` or `modulepreload`. See [exported resource commands]({% include docs-root.html %}/themes/resources).
