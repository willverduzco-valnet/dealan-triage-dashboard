# Dealan Triage Dashboard

Editorial triage tool for Dealan. Loads deals from the Dealan Logs Google Sheet, lets editors multi-select deals, and exports CSVs ready to drop into the Showcase Widget Builder or the Newsletter / Forum / Deal Block Builder.

After export, the dashboard stamps the deal's `Used In` column (AB) on the sheet so the same deal isn't unintentionally reused on the same brand.

## Architecture

- `index.html` + `lib/` — public, served from GitHub Pages. OAuth shell that fetches the real app from Drive.
- `triage.js` — private, hosted on Google Drive. The actual app logic. Editors who shouldn't have access just don't get the file shared with them.
- Data source: Google Sheet `1wGKc4P83yzHCiwx789QC06NTbY2uBivU7FD6-YMCZ7g`, sheet name `Dealan Logs`, range `A:AC`.
- State tracking: column AB (`Used In`), comma-separated `BRAND-PURPOSE` tags, e.g. `HTG-NEWSLETTER, XDA-TCP`.

## One-time deployment checklist

1. **Sheet schema** — add column headers if not already present:
   - `AB1` → `Used In`
   - `AC1` → `Image URL`
2. **Drive setup**
   - Upload `triage.js` to Drive (somewhere in a Tech-team folder).
   - Share with the editors who should have access (Viewer is enough — they need read).
   - Copy the file ID from the share link.
3. **Loader wiring**
   - Open `index.html`, replace `REPLACE_WITH_TRIAGE_JS_DRIVE_FILE_ID` with the Drive file ID.
4. **OAuth client**
   - In Google Cloud Console, open the existing OAuth client `1026548183269-jebk6532n8767q35il7ruft9fb4rmar6...`.
   - Add the GitHub Pages origin (e.g. `https://willverduzco-valnet.github.io`) to **Authorized JavaScript origins**.
5. **Push to GitHub**
   - Public repo (e.g. `willverduzco-valnet/dealan-triage-dashboard`).
   - **Do not commit `triage.js`** — `.gitignore` excludes it. Edit it locally and re-upload to Drive when changed.
6. **GitHub Pages** — enable Pages on the repo, source = main branch.

## Updating `triage.js`

Editors load whatever is currently on Drive. To ship a change:

1. Edit `triage.js` locally.
2. Upload the new version to Drive, replacing the existing file (use "Manage versions" so the file ID stays stable).
3. Editors will get the new version next time they hit the page (or click **Refresh**).

## Usage flow (for editors)

1. Sign in with your Valnet Google account.
2. Pick **Mode** — Showcase (4 deals max) or Newsletter / Forum / Deal Block (8 max).
3. Pick **Brand** and **Purpose**.
4. Filter the deal list (status, category, hide deals already used on this brand).
5. Click deals to select them in the order you want them to appear.
6. Reorder or override slot titles in the **Selected deals** panel.
7. For showcase: write a sentence-case section title that's specific to the deal set.
8. Click **Export CSV**. The CSV downloads, and the sheet's `Used In` column updates automatically.
9. Open the downloaded CSV in the Showcase or Newsletter Builder.

## Caveats

- The CSV format mirrors the current Showcase and Newsletter Builders. If you change the builder format, update `buildShowcaseCsv` / `buildNewsletterCsv` in `triage.js` to match.
- `Used In` writes are best-effort. If the API write fails after the CSV download, the dashboard reports the error and tells you which rows to update by hand.
- The `Image URL` column is populated by Dealan when each deal is logged. If a deal has no image URL, the CSV's `img` field is blank and the editor will need to fill it in the builder.
