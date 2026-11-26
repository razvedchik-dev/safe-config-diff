# safe-config-diff

A single-file, offline diff tool for comparing JSON, YAML, and `.env` configs.

I got tired of pasting `.env` files into random online diff checkers or watching regular line-by-line diffs break just because keys got reordered. Everything here runs locally in your browser with zero network requests.

**[Try it live](https://razvedchik-dev.github.io/safe-config-diff/)** or just download `index.html` and open it locally.

### Features
- **Semantic comparison:** Ignores key ordering and whitespace — shows only actual value changes.
- **Hide sensitive values:** Masks API keys and passwords (`sk-l••••••••4321`) before you take a screenshot.
- **Type normalization:** Optional toggle to treat `"8080"` and `8080` as equal when comparing `.env` with JSON/YAML.
- **Export:** Drag & drop files into the editors and copy the result as Markdown or JSON.
- **Zero dependencies:** No backend, no build step, no external scripts. Just one HTML file.
