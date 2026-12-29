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
    icon: mail-plus                 # false to disable
  tel:
    icon: phone                     # false to disable

## Documentation

https://www.hugolify.io/docs/

## Licensing

Hugolify is free for personal or commercial projects (MIT license)
