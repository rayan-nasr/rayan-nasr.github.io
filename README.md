# rayan-nasr.github.io

My personal site, live at **https://rayan-nasr.github.io**

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site: text, layout and styling |
| `photo.jpg` | Headshot (add it yourself; until then the site shows "RN") |
| `Rayan_Nasr_CV.pdf` | CV the "Download CV" buttons link to (add it yourself) |
| `project1.jpg`, ... | Project images (optional, add as you go) |

## Put it online (one time, ~10 minutes)

1. On GitHub, click **+** (top right), then **New repository**.
2. Name it exactly **`rayan-nasr.github.io`**. It has to match your username exactly, or the address won't work. Set it to **Public**. Don't add a README (you already have this one).
3. On the new repo page, click **uploading an existing file**. Drag in `index.html`, `README.md`, and your `photo.jpg` and `Rayan_Nasr_CV.pdf` if you have them. Click **Commit changes**.
4. Go to **Settings → Pages**. Under "Build and deployment", check that Source is **Deploy from a branch**, Branch is **main**, and folder is **/ (root)**. Click Save if you changed anything.
5. Wait 1–2 minutes, then open **https://rayan-nasr.github.io**. The **Actions** tab shows the deploy; a green check means it's live.

## Edit it

- **Quick edit in the browser:** open `index.html` in the repo, click the pencil icon, change text, then **Commit changes**. The site updates in about a minute.
- **Find what to fill in:** search the file for `EDIT` (Ctrl+F). Every placeholder is marked.
- **Add a project or role:** copy a whole `<article class="card">...</article>` (project) or `<div class="role">...</div>` (role) block and paste it below the last one.
- **Add an image to a project:** upload the image to the repo, then replace `<div class="img-placeholder">project image</div>` with `<img src="project1.jpg" alt="Short description">`.
- **Change the color scheme:** change `--accent` near the top of the `<style>` section.
- **Update your CV:** upload a new file with the same name, `Rayan_Nasr_CV.pdf`. GitHub replaces the old one and the links keep working. Then update the "Last updated" date.

## Better workflow (once you're comfortable)

Clone the repo, edit in VS Code with the Live Server extension to preview changes instantly, then commit and push:

```
git clone https://github.com/rayan-nasr/rayan-nasr.github.io.git
cd rayan-nasr.github.io
# edit files...
git add .
git commit -m "Add digital systems project"
git push
```
