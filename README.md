# Outbound Exchange Programs — Faculty of Arts, Chulalongkorn University

An interactive discovery tool for outbound student exchange programs offered by the Faculty of Arts at Chulalongkorn University. The page shows ten partner institutions across Asia and Europe on a map, with filters and a sortable table to help students and advisors find programs that match a discipline, language level, and academic standing.

Academic year 2026 / 2027.

## What's in this repo

The site is a single self-contained HTML page. It uses Leaflet for the map and has no build step.

```
.
├── index.html      The entire site (HTML, CSS, JS, data)
├── README.md       This file
├── LICENSE         MIT License for the code
└── .gitignore
```

Partner information is embedded in `index.html` as a JSON array (search for `const PARTNERS`). To update a partner's details, edit that block directly.

## Publishing to GitHub Pages

These steps assume a personal GitHub account and no prior Git experience. You will not need to install anything beyond a browser.

### 1. Create a new repository

1. Sign in at https://github.com.
2. Click the plus icon in the top right, then **New repository**.
3. Set the repository name to something short and descriptive, for example `faculty-of-arts-exchange` or `arts-exchange-2026`.
4. Set the visibility to **Public**.
5. Check **Add a README file** (you will replace it in a moment).
6. Click **Create repository**.

### 2. Upload the files

1. On your new repository page, click **Add file → Upload files**.
2. Drag `index.html`, `README.md`, `LICENSE`, and `.gitignore` from this folder into the upload area. When prompted, confirm that the uploaded `README.md` replaces the existing one.
3. Scroll down and click **Commit changes**.

### 3. Enable GitHub Pages

1. In the repository, go to **Settings** in the top navigation.
2. In the left sidebar, click **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Under **Branch**, choose `main` and `/ (root)`, then click **Save**.
5. Wait about one minute. Reload the Pages settings screen. Your site URL will appear at the top, formatted as:

   ```
   https://YOUR-USERNAME.github.io/REPOSITORY-NAME/
   ```

Copy that URL. Opening it loads the live page.

### 4. Share the link

Once the URL resolves, share it with students and colleagues as needed. Any later changes can be made by editing `index.html` directly in GitHub (click the file, then the pencil icon), committing the change, and waiting roughly a minute for Pages to redeploy.

## Maintenance notes

**Updating partner data.** Open `index.html` in the GitHub web editor and locate the `const PARTNERS = [...]` block near the bottom of the `<script>` section. Each partner is an object with fields for name, coordinates, deadlines, language requirements, and more. Edit the values and commit.

**Adding a new partner.** Copy an existing partner object, update every field, add latitude and longitude from Google Maps, and append to the array. The map pin and table row will appear automatically.

**Removing a partner.** Delete the partner object from the array and commit.

**Changing the visual style.** All styles live in the `<style>` block at the top of `index.html`, using CSS variables defined in `:root`. The main brand color is `--chula-pink`.

## Source document handling

This public page **does not link to partner fact sheet files**. The original PDFs and DOCX documents provided by partner institutions remain with the Faculty of Arts Office of International Affairs and are shared according to each partner's terms. The "Partner" links in the table point only to each institution's public exchange webpage.

If you want to make fact sheets available to currently enrolled Chula students, consider hosting them on a Chula-authenticated location (for example a Moodle page or a Chula Google Drive folder) and adding those links manually for internal distribution rather than to this public site.

## Data caveats

Three partners — Aoyama Gakuin, National University of Singapore, and Universidade Católica Portuguesa — provided only a link to their incoming-student webpage rather than a full fact sheet. For those partners, several detail fields currently read "See partner website" and the **Has full fact sheet** filter will exclude them. Details should be confirmed directly with the partner before nomination.

GPA, language, and year-of-study thresholds are taken from each fact sheet and reflect the requirements as stated for AY 2026 / 2027. Always verify current requirements on the partner's own site before a nomination or application deadline.

## License

The code for this site is released under the MIT License; see `LICENSE`. Partner information is compiled from documents shared by each institution for use in coordinating outbound student exchange and is reproduced here in summary form for planning purposes.

## Credits

Built as a discovery aid for outbound exchange advising in the Faculty of Arts. Map tiles are served by CARTO over OpenStreetMap data. Map functionality is provided by Leaflet.
