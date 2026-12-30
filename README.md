# hugolify-theme-render-hook

## Install

Edit `config/_default/module.yaml` to install the `hugolify-theme-render-hook` module:

```yml
imports:
  - path: github.com/hugolify/hugolify-theme-render-hook
  - path: github.com/hugolify/hugolify-theme-icons # optional for icons
  - path: github.com/hugolify/hugolify-theme/v2 # required
```

## Anchored headings (render-heading)

Adds a per-heading anchor link (#id) to Markdown headings, with an optional
Lucide icon via the `{icon="name"}` attribute.

Enable it in `config/_default/params.yaml`:

```yaml
headings:
  anchor: true
```

Usage in Markdown:

```markdown
## A heading with an icon {icon="rocket"}

## A heading with a custom id {#my-id}

## A heading that already holds a link [here](https://example.com) — left unwrapped
```

The `{icon="name"}` attribute needs `hugolify-theme-icons`; without it the icon
is silently skipped.

## External links (render-link)

Opens Markdown external http(s) links in a new tab with a translated title
(mirrors the `blank_link` shortcode), with optional Lucide icons appended to
`mailto:` and `tel:` links. Internal links keep Hugo's default resolution.

Enable it in `config/_default/params.yaml`:

```yaml
links:
  external:
    enable: true
    # domains: ['www.example.com']  # extra hostnames treated as internal
  mailto:
    icon: mail-plus # false to disable
  tel:
    icon: phone # false to disable
```

Usage in Markdown:

```markdown
[An external link](https://example.com)          # new tab, translated title
[An internal link](/posts/my-post/)              # unchanged — Hugo resolution
[Write to me](mailto:hello@example.com)          # optional mailto icon
[Call me](tel:+33123456789)                      # optional tel icon
[Kept title](https://example.com "Title")        # author title kept
```

Hostnames listed under `links.external.domains` are treated as internal, even
for absolute URLs.

## Documentation

https://www.hugolify.io/docs/

## Licensing

Hugolify is free for personal or commercial projects (MIT license)
