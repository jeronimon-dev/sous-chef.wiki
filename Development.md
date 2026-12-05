# Development

Sous Chef is plain JavaScript with no dependencies. The source is `src/sous-chef.js`; `npm run build` checks its syntax and copies it to `main.js`, the file Obsidian loads. `main.js` isn't committed: the release workflow builds it. `styles.css` is loaded as is.

## Getting started

```bash
git clone https://github.com/jeronimon-dev/sous-chef.git
cd sous-chef
npm test
```

Node 18 or later is needed for the tests.

## Trying changes in a vault

```bash
npm run build
sh scripts/install.sh "/path/to/your/vault"
```

This copies `main.js`, `manifest.json` and `styles.css` to `.obsidian/plugins/sous-chef/` in that vault. Restart Obsidian, or disable and re-enable the plugin, to load the new version.

## Project layout

| Path | Contents |
|---|---|
| `src/sous-chef.js` | The plugin: recipe parser, timers, keep-awake, cooking view, format check and commands. |
| `styles.css` | Styles for the cooking view and the format check. |
| `tests/` | Tests for the parser, timers and format check (`node:test`). |
| `docs/` | The project page, served by GitHub Pages. |
| `docs/build.js` | Rebuilds `docs/index.html` (Spanish) and `docs/en/index.html` (English) from `page.es.html` / `page.en.html`, the shared `page.css` and `demo.js`, embedding the real `main.js` and `styles.css` to run the live demo. |
| `scripts/install.sh` | Copies the plugin into a vault. |

## Project page

After changing `src/sous-chef.js`, `styles.css` or the page template, rebuild the page:

```bash
npm run docs
```

## Releasing

1. Update `version` in `manifest.json` and `package.json`, and add the version to `versions.json` with the minimum Obsidian version.
2. Commit and push.
3. Push an annotated tag named exactly as the version (for example `0.2.2`, without a `v`), with the release notes as its message: `git tag -a 0.2.2 && git push origin 0.2.2`.
4. The *Release* workflow runs the tests, builds `main.js`, attests `main.js`, `manifest.json` and `styles.css`, and publishes the release with them.

## Contributing

See [CONTRIBUTING.md](https://github.com/jeronimon-dev/sous-chef/blob/main/CONTRIBUTING.md).

## Guidelines

The code follows the [Obsidian plugin guidelines](https://docs.obsidian.md/Plugins/Releasing/Plugin+guidelines): no inline styles or `innerHTML`, events registered through the plugin so they're cleaned up on unload, and no network access.
