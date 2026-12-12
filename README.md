# The Astorian Principality Stellar Cartography

**The Black Ship Universe (TBSU) / Juliuspedia**  
GitHub Pages publishing kit, December 2026

This kit is prepared specifically for publishing the interactive atlas using GitHub Pages and linking it from https://tbsu.fandom.com/wiki/.

## File contents

- `index.html` — complete interactive 3D atlas, including embedded map data and offline fallback. This MUST be at the repository root.
- `Astorian_Stellar_Cartography_3D_preview.png` — screenshot for your Fandom article.
- `spatial_atlas_data.json` — separate reference copy of the traced territories and illustrative Z bounds. It is not needed for the website to render; the HTML embeds its own copy.
- `Juliuspedia_Fandom_wikitext.txt` — Fandom article content you can paste into source editing mode.
- `.nojekyll` — tells GitHub Pages not to process the static HTML through Jekyll.
- `README.md` — these instructions.

## Phase 1 — Put the interactive map on GitHub

1. Create/sign in to an account at https://github.com/.
2. Go to https://github.com/new.
3. Set the repository name to `tbsu-stellar-cartography`.
4. Choose **Public** (needed for GitHub Pages on GitHub Free).
5. You can leave **Add a README file** unchecked because this kit includes a README.
6. Select **Create repository**.
7. Extract the ZIP archive on your computer or in the iPhone Files app. **Do not upload the ZIP itself as the website.**
8. On your new repository page, click **uploading an existing file** (empty repository) or **Add file > Upload files**.
9. Select and upload the *files inside* the extracted folder, not the containing folder. Make sure `index.html` is in the repository root next to `README.md`.
10. Select **Commit changes** (or the upload page's equivalent Commit/Propose changes button).

## Phase 2 — Turn the repository into a live website

1. Open the repository's **Settings** tab.
2. In the left sidebar, select **Pages** (often under Code and automation).
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**.
5. Select **Save**.
6. Under the GitHub Pages settings, use **Visit site** when deployment finishes. GitHub notes that initial publication may take up to 10 minutes.
7. Your URL should have the form:

   `https://YOUR-USERNAME.github.io/tbsu-stellar-cartography/`

   Replace `YOUR-USERNAME` with the account owner shown on GitHub. If you choose a different repository name, the URL path changes too.
8. On the live site, check that you can orbit with a drag, select a territory, choose 3D/Top/Edge-on camera presets, and adjust a Z control.

## Phase 3 — Add the cartography to Juliuspedia/Fandom

1. Sign in to https://tbsu.fandom.com/wiki/ with an account that can edit and upload images.
2. Upload `Astorian_Stellar_Cartography_3D_preview.png` to the Fandom wiki. The usual options are **Special:Upload** at https://tbsu.fandom.com/wiki/Special:Upload or **Edit > Media > Upload** in the article's visual editor.
3. Create (or edit) an article titled **The Astorian Principality Stellar Cartography**. Fandom's **Add new page** action is available from the logged-in interface, or open https://tbsu.fandom.com/wiki/The_Astorian_Principality_Stellar_Cartography and use **Create** if the page does not yet exist.
4. Switch to **Edit source** / source editing mode.
5. Open `Juliuspedia_Fandom_wikitext.txt`, copy its content and paste it into the article.
6. **IMPORTANT: Replace `YOUR-USERNAME` in the external map link** with the GitHub account owner used in Phase 1.
7. Preview the article. Confirm the uploaded image appears, and the external link opens your fully interactive GitHub Pages website.
8. Publish/save the article. Optionally add an internal link to this new article from your cartography index or the Juliuspedia home page if you have editing rights there.

### Visual editor alternative

You can skip source mode: start a new article, insert the uploaded preview via **Media**, type **Open the interactive 3D atlas**, highlight the text, use the link/chain button, select **External**, and paste your full GitHub Pages URL. Save and test.

## Updating the atlas later

1. Save a changed copy of `index.html`.
2. Open your GitHub repository and upload the replacement `index.html` (or edit that file in GitHub) and commit.
3. GitHub Pages will republish it. The Fandom link **does not need to change** as long as you keep the same repository name and URL.
4. If you edit the Z-axis values in the browser, use the map's **Export Z** button to save your changes. Import those values into your next editing session as needed; browser edits do not automatically write to GitHub.

## Important canon notice

The atlas is part of **The Black Ship Universe** and Juliuspedia, **not only Through Other Eyes**. The 43 2D region outlines are traced approximations. The current Z-axis data is illustrative/noncanon and the numerical units are not physically calibrated. Do not treat those depths as established stellar geography until you provide canonical values.

## Browser notes and troubleshooting

- Opening an HTML attachment inside ChatGPT or the iOS Files preview may show only its static fallback because JavaScript is blocked; use the actual `github.io` URL in Safari or another full browser.
- A `404` on the live site usually means there is no `index.html` at the published folder root, GitHub Pages has not deployed yet, or the URL contains the wrong username/repository name.
- If the site shows a README instead of the map, check the exact lowercase filename `index.html` and the selected publishing folder.
- If the preview appears but rotation does not work, check JavaScript in the browser and open the GitHub Pages URL rather than the raw repository file view.
- If the Fandom preview is a red filename, upload the PNG to **your TBSU wiki** and make sure its uploaded name exactly matches the `File:` name in the wikitext, including spelling and case.

## Official documentation

- GitHub repository setup: https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository
- GitHub upload files: https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository
- GitHub Pages: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- GitHub Pages publishing source: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- Fandom create articles: https://community.fandom.com/wiki/Help:New_page
- Fandom images: https://community.fandom.com/wiki/Help:Adding_images
- Fandom external links: https://community.fandom.com/wiki/Help:Links/Wikitext
