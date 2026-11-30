# Dreams Career Site

## Project notes

### Live Craft cPanel CLI

- Live Craft path: `/home/careersdreamsco/public_html/backend`
- cPanel PHP 8.3 binary: `/usr/local/bin/ea-php83`

Example:

```bash
cd /home/careersdreamsco/public_html/backend
/usr/local/bin/ea-php83 craft utils/hash 'your-password-here'
```

### `nuxt-craft-app/backend-live/` (downloaded copy of the live server)

- A raw download of the live `backend` folder, kept **only for comparison/forensics**. It is git-ignored (`backend-live/`, `backend-live.zip`, `backend/web/error-live`) and must never be committed, deployed or run as-is: it may contain secrets and compromised files.
- Live runs Craft 5.12.4 (Solo) and Feed Me 6.19.0. The repo lockfile is older (Craft 5.8.18, Feed Me 6.10.1), so update/pin Composer versions locally.
- Live and repo config have drifted (e.g. Jobs section UID `74d83e10-…` on live vs `fbbb92d3-…` in the repo). Run `craft project-config/diff` and compare before applying any config.
- The cleaned local sandbox lives outside the repo at `/Users/charlie/Downloads/web-dev/live-sandbox` (DDEV project `dreams-live-local`, `https://dreams-live-local.com`). **Full write-up: `live-sandbox/PROJECT-NOTES.md`** (findings, local changes, result, deploy plan, open risks). `ddev start` needs hosts entries added with sudo (`sudo ddev-hostname dreams-live-local.ddev.site 127.0.0.1`, `sudo ddev-hostname dreams-live-local.com 127.0.0.1`). Never import the original dump: it still holds the payloads.

### Ciphr job feed import (Feed Me)

- `nuxt-craft-app/backend/web/icipher_feed.php` fetches the CIPHR RSS feed, cleans it for Feed Me and writes `icipher-feed.xml`. It renames the three `textDescription` nodes (`jobDescription`, `thePerson`, `aboutDreams`), adds `postcode`, splits `EmploymentType` into `contractType`/`contractHours`, converts `pubDate`/`expDate` to timestamps, drops empty `Reference` nodes, and adds `<slug>` (title + reference, e.g. `sales-assistant-inverness-0201`).
- Feed Me (feed id 3): map **Slug to `<slug>`** (not "Don't import"); unique identifier is Job ID (`<Reference>`). Without a slug, entries get no URI: `Node #n - {"uri":["URI is not a valid URI"]}`.
- Root cause of the live import errors (`URI is not a valid URI`, `Could not generate a unique URI based on the URI format`): the **Job List** section (`jobList`, uid `fc96a5a4-…`) had a Twig payload in its Entry URI Format instead of `jobs/{slug}`. Locally it is reset to `jobs/{slug}`, entries resaved, and the feed imports with 0 failed jobs (`ddev craft feed-me/feeds/queue 3` then `ddev craft queue/run`). Also check on live that the Jobs section is a Channel with `jobs/{slug}` (the downloaded copy showed a Single with `jobs`).

### Security incident on live (production is NOT yet fixed)

- Attack: Twig injection via section Entry URI Format (`map('passthru')`). Payloads were in `jobList` (`fc96a5a4-…`, wrote webshell `cgi-bin/cache-helper.php`) and a hidden soft-deleted section `zzprobe` (`611df812-…`, trims logs and strips the attacker IP). Also ~150 probe/SSRF assets, probe `.txt` files in `web/uploads/img/`, and payload output left in entry URIs.
- Cleaned locally; deliverables in `~/Downloads/web-dev/`: `backend2.zip` (clean code) and `backend2-db-clean.sql.gz` (clean DB). Plan: deploy as `backend2` with its own `.env`/new secrets and a separate database, test, then swap with `backend` (keep `backend_old`).
- Still to do on live: remove backdoors (`cgi-bin/cache-helper.php`, `backend/web/cpresources/*/css/logrotate.css.php`, unknown `.php` in `cpresources`/`uploads`/`cgi-bin`, cron jobs); rotate DB password, `CRAFT_SECURITY_KEY`, all admin/cPanel/FTP/SSH credentials and the licence; update Craft/plugins; find the entry point. Don't fully trust live logs.

### New starter social graphic generator

- Nuxt route: `/new-starter`
- Page implementation: `nuxt-craft-app/frontend/pages/new-starter.vue`
- Page-only styles: `nuxt-craft-app/frontend/assets/css/social-graphic-generator.css`
- Craft query: `nuxt-craft-app/frontend/queries/socialGraphicGenerator.mjs`
- Secure image endpoint: `nuxt-craft-app/frontend/server/api/social-graphic-image.get.js`

The page is based on `frontend-design/build/new-starter.html`, but only its generator-specific CSS and JavaScript behaviour were carried into Nuxt. The shared Nuxt header and footer are supplied by the `application` layout.

Craft CMS supplies the branded graphics from the `socialGraphicGenerator` section. Each nested `images_Entry` must return its `id`, `title`, and first `image` asset so every option has a unique single-selection value.

User flow:

1. Upload a local headshot or photo. The image remains in the browser and can be removed or replaced.
2. Select one branded graphic. Selecting another graphic replaces the previous selection.
3. The selected graphic and uploaded photo are composed into a 590×590 canvas preview.
4. Once both are present, the combined image can be downloaded as a JPEG.

Craft assets are loaded into the canvas through the same-origin `/api/social-graphic-image` endpoint. This avoids browser canvas/CORS failures while restricting requests to the origin configured by `CRAFT_URL`, accepting image responses only, and rejecting declared files larger than 20 MB.

The page and server endpoint pass the Nuxt production build. The repository still reports unrelated pre-existing asset/CSS build warnings.

### Homepage scroll video iOS fallback

- Homepage route: `/`
- Homepage markup: `nuxt-craft-app/frontend/pages/index.vue`
- Source JS: `frontend-design/src/js/main.js`
- Built static JS: `frontend-design/build/js/main.js`
- Nuxt-served JS: `nuxt-craft-app/frontend/public/js/main.js`
- Cache-busting config: `nuxt-craft-app/frontend/nuxt.config.js`

The homepage scroll experience injects muted `<video>` elements into each `.pin-section` and scrubs `currentTime` with GSAP/ScrollTrigger. For iPhone/Safari versions before iOS 17, the setup now adds iOS-safe inline playback attributes (`muted`, `playsinline`, `webkit-playsinline`), primes the first video with a guarded muted play/pause, waits on metadata as well as loaded data, and catches transient seek errors while Safari prepares the media.

The page markup references mobile MP4 paths, but this checkout currently only includes tablet and desktop MP4 files in `nuxt-craft-app/frontend/public/video`. The loader now falls back from mobile to tablet/desktop sources so missing mobile files do not leave a blank scroll section. After changing the source JS, run `npx gulp js` from `frontend-design`, then copy `frontend-design/build/js/main.js` to `nuxt-craft-app/frontend/public/js/main.js`.

Script query strings were bumped to `1.0.10698` in `nuxt.config.js` so mobile browsers fetch the updated bundle. Verification used `npx gulp js`, `npm run build` from `nuxt-craft-app/frontend`, `node --check nuxt-craft-app/frontend/public/js/main.js`, and `git diff --check`.
