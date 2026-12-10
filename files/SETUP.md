# Andrew Meehan site: setup

## 1. Put the site on GitHub Pages (free, one time)
1. On github.com click **New repository**. Name it anything (e.g. `site`). Set it to **Public**.
2. Click **uploading an existing file**, drag in everything from this folder (index.html, admin.html, content.json, SETUP.md), and commit.
3. Also upload your files: `reel.mp4`, `resume.pdf` (you can also add these later from admin.html).
4. Repo **Settings → Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch **main**, folder **/ (root)**, Save.
5. Wait about a minute. Your site is live at `https://USERNAME.github.io/REPO/` . Check it there before touching your domain.

## 2. Point andrewmeehan.net at it (GoDaddy)
1. In the repo: **Settings → Pages → Custom domain**, enter `andrewmeehan.net`, Save.
2. GoDaddy: **My Products → your domain → DNS**. Delete any existing "A" records named `@` and the "CNAME" named `www` that point to your old host.
3. Add four **A** records, name `@`, values: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153.
4. Add one **CNAME** record, name `www`, value `USERNAME.github.io` (no repo name).
5. Wait up to a few hours, then in Pages settings tick **Enforce HTTPS**.

## 3. Add videos and photos (admin.html)
1. Create a token: github.com → profile picture → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**. Repository access: **Only select repositories** → your site repo. Permissions → **Contents: Read and write**. Copy the token.
2. Open `yourdomain.com/admin.html`. Enter `USERNAME/REPO`, branch `main`, paste the token, Connect.
3. Add a video by pasting a YouTube link and a title. Drag-free reordering with the arrow buttons. Upload stills, headshot, resume and reel from the same page.
4. Every change saves to GitHub and the live site updates in about a minute. The token stays in your browser only. Don't share it; if you lose a laptop, delete the token on GitHub.
