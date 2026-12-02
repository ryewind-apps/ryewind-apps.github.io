# Ryewind website

The developer website for Ryewind's apps, served by GitHub Pages at
<https://ryewind-apps.github.io/>.

| Address | What it is | Who makes it |
|---|---|---|
| `/` (`index.html`, `home.css`, `ryewind.png`) | The neutral Ryewind home page | This project only |
| `/page100/` | PAGE100's pages, in its retro text TV look | The PAGE100 project (`workspace\CurioFax`) |
| `/curiovision/` | CurioVision's pages | The CurioVision project (`workspace\SamsungIPTV`) |
| `/curiocat/` | CurioCat's pages: a **separate repo** (`ryewind-apps/curiocat`) | The CurioCat project. Never copy its files in here |

## Rules

1. **App projects make their own folders and hand them over by message.** This project copies
   the folder in as it was handed over. Only this project edits the home page.
2. **`page100/supporters.json` belongs to this project.** The owner sometimes edits it straight on
   GitHub, so pull first, never take it from a handover, and compare before committing.
3. **Never rename or remove these addresses:** `/` (the Ryewind home page), `/page100/`,
   `/page100/privacy.html`, `/page100/contact.html` and `/page100/test.html` (testers' joining
   page), `/curiovision/licences.html` and `/curiovision/demo.m3u`. The apps, app stores and
   testers link to them.
4. **Run a link check before each commit.** Serve the folder locally and check that every page,
   and every stylesheet, script, font and image it uses, loads (status 200). For example:

   ```powershell
   npx --yes http-server . -p 8080 -s
   ```

   then open each page, or fetch each address and asset.
5. **Publish only when the owner says so.** Publishing is `git push`, and the site goes live a minute
   or two later. Do it only when the owner asks in this project's session.
6. **Commit as Ryewind \<ryewind.apps@gmail.com\>.** The workspace's git `includeIf` already sets
   this.
7. Keep `.nojekyll`, so GitHub Pages serves the files as they are.
