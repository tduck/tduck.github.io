# Personal site

A single static HTML page. No build step, no dependencies to install.
Edit `index.html`, commit, push — GitHub Pages redeploys in about a minute.

## Deploy to GitHub Pages

### 1. Create the repository

Create a new **public** repo on GitHub. Public matters: Pages on private
repos requires a paid plan.

Name it either:

- **`tduck.github.io`** — site lives at `https://tduck.github.io`
- **anything else**, e.g. `personal-site` — site lives at `https://tduck.github.io/personal-site/`

The first is the cleaner URL. Pick that unless you want the name free for something else.

### 2. Push this folder

From `C:\Users\tduck\personal-site`:

```powershell
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/tduck/tduck.github.io.git
git push -u origin main
```

### 3. Turn on Pages

In the repo: **Settings → Pages**. Under "Build and deployment":

- Source: **Deploy from a branch**
- Branch: **main**, folder: **/ (root)**
- Save

First build takes 1–2 minutes. The URL appears at the top of that same page.

## Custom domain (optional, ~$10/year)

1. Buy the domain. Cloudflare Registrar sells at wholesale with no renewal markup.
2. At your registrar, add these DNS records:

   | Type  | Name  | Value |
   |-------|-------|-------|
   | A     | `@`   | `185.199.108.153` |
   | A     | `@`   | `185.199.109.153` |
   | A     | `@`   | `185.199.110.153` |
   | A     | `@`   | `185.199.111.153` |
   | CNAME | `www` | `tduck.github.io` |

3. In **Settings → Pages → Custom domain**, enter the domain and save.
   GitHub writes a `CNAME` file into the repo.
4. Wait for the DNS check to pass, then tick **Enforce HTTPS**. The certificate
   is free and automatic; it can take up to 24 hours to issue.

If you use Cloudflare for DNS, set those records to **DNS only** (grey cloud),
not proxied, until HTTPS is working.

## Editing

Everything to change is marked `[EDIT]` in `index.html`. The checklist is in
the comment at the top of the file.

Colors, fonts and spacing are CSS custom properties in the `:root` block at the
top of `<style>` — change a value there and it updates everywhere. Dark mode
follows the visitor's system setting and uses the same token names, so if you
change `--accent` remember there are two of them (light and dark).

## Preview locally

```powershell
python -m http.server 8000
```

Then open `http://localhost:8000`. Or just double-click `index.html` — it works
as a plain file too.
