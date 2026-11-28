# Zahraa Hafeez — Portfolio Website

A fast, static portfolio site (HTML + CSS + JavaScript, no build step).

## Files
- `index.html` — the whole site (content, styles and scripts)
- `yt/` — YouTube thumbnails and channel logos
- `img/` — coloring book covers and inside pages
- `robots.txt`

## Publish on Vercel (free)
1. Create a free account at https://github.com and a new **public** repository, e.g. `zahraa-portfolio`.
2. In the repository click **Add file → Upload files**, drag in `index.html`, `robots.txt`, `README.md` and the whole `img` folder, then click **Commit changes**.
3. Go to https://vercel.com, choose **Sign up → Continue with GitHub**.
4. Click **Add New… → Project**, pick the `zahraa-portfolio` repository and click **Import**.
5. Leave Framework Preset as **Other**, no build command. Click **Deploy**.
6. After about a minute Vercel shows your live link, e.g. `https://zahraa-portfolio.vercel.app`. Open it and check every section.

## How to update later
- **Edit text:** open `index.html` on GitHub, click the pencil icon, change the words, click **Commit changes**. Vercel redeploys automatically in about a minute.
- **Change a video:** replace the image in `yt/`, then in `index.html` change the `data-id` (the code after `v=` or `/shorts/` in the YouTube link) and the title next to it.
- **Change a coloring book:** upload the cover and one inside page into `img/` and change the two image names in the Coloring books section.
- **Add an app:** search for `const apps=[` and copy one line.
- **Edit skills:** search for `const skills=[`.
