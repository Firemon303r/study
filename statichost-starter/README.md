# ProxyList statichost starter

A minimal GitHub repository for your one Statichost site. ProxyList Gen's
**Statichost** provider pushes every generated link into this repo as its own
folder (`studies1/index.html`, `studies2/index.html`, …, `edu1/index.html`),
then asks Statichost to rebuild, so each link is served at:

    https://<your-site>.statichost.page/<folder>/

## Setup (once)

1. Create a new repository on GitHub and upload these files to its root
   (`statichost.yml`, `index.html`, `.nojekyll`). Keep `statichost.yml` at the
   root — Statichost reads it from there.
2. In the Statichost dashboard choose **Add site** and connect that GitHub
   repository (branch `main`). Statichost builds it with no build step because
   `statichost.yml` only says `public: .`.
   - For a private repository, add the site's SSH URL and register the deploy
     key Statichost shows under the site settings, or make the repo public.
3. (Optional) Under the site's **Source & build** settings you can enable
   webhook authentication. ProxyList Gen sends your Statichost API token with
   the rebuild request, so it works either way.
4. In ProxyList open **Settings → API & Security** and fill in:
   - **GitHub** — the same `owner/repo`, branch `main`, and a GitHub token
     with **Contents: Read and write** permission.
   - **Statichost** — your site name (e.g. `my-proxylist`) and a Statichost
     API token from `builder.statichost.eu/account`.

## Folder names

Links are numbered education-style folders:

- `studies1` … `studies100`
- `edu1` … `edu100`
- `learn1` … `learn100`
- `study1` … `study100`, then `class`, `course`, `homework`, and so on
  (30 words, 100 numbers each)
- After 3,000 links the words repeat with an `x2` suffix (`studies1x2`, …)

The counter is stored in ProxyList's database, so it keeps counting across
batches. Deleting folders in GitHub does not reset the counter.
