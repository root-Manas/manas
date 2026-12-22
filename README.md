# manas.

Personal portfolio hosted at [`manasraj.vercel.app`](https://manasraj.vercel.app/).

Built as a black-and-white brutalist site with `Special Elite` and `Courier Prime` typewriter fonts, light/dark mode toggle, project showcase, and browser-based network/hash tools.

## What is on the site

- **Projects**: **Outing** (featured), **WebDorks**, **CLIx**, **Macaron**, **Relaydeck**, **Gitium**, and **Narrative**.
- **CLIx (`/clix/`)**: Command reference served directly from the same Vercel deployment.
- **Small tools**:
  - Public IP lookup (`ipapi.co`, only on click)
  - DNS record resolver (`dns.google`, only on search)
  - Local SHA-256 text hashing (runs in the browser with no network calls)

## Updating assets

- Project previews live in `public/assets/`.
- To refresh the hosted CLIx copy, copy its static HTML, CSS, JS, and data files into `clix/` and push to `main`.
- To re-record the WebDorks preview video from a local clone at `D:/Projects/webdorks`, run `node tools/record-webdorks.js`.
