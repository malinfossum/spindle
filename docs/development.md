# Development

How to run, test and build Spindle. What it does is in the [README](../README.md), and the architecture and the decisions behind it are in the [project note](project-note.md).

## Run locally

```bash
npm install
npm run dev
```

Spindle needs a secure context for encryption. The dev server on `localhost` counts as one. Opening `index.html` directly via `file://` will fail, because the Web Crypto API is unavailable there.

| Command | What it does |
|---------|--------------|
| `npm run dev` | Starts the dev server |
| `npm test` | Runs the tests on Node's built-in runner |
| `npm run build` | Writes a production bundle to `dist/` |
| `npm run preview` | Serves the production bundle |
| `npm run lint` | Lint and format check with Biome, as in CI |
| `npm run format` | Formats the files in place |
| `npm run icons` | Renders the icons, link preview and README banner from the SVG masters |

The preview registers the service worker, so after a rebuild the first reload still shows the previous build. Close every preview tab and open it again to get the new one.

## Folder layout

- `Model/`: the data, encryption, backups, the MusicBrainz client and the language tables. It never touches the DOM.
- `View/`: one folder per page, plus `Universal/` for the shared parts.
- `Controller/`: events and routing.
- `test/`: the Node tests.
- `docs/`: the [brand guide](brand.md), the project note and a plan for every version.

Cloudflare Pages deploys every push to `main`. [Ward](https://github.com/malinfossum/ward) runs the checks on every pull request.
