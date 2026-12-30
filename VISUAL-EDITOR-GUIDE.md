# Rudrashakti Arts — Existing-page visual editor upgrade

This update adds an editor for the eight existing HTML pages without replacing their original layouts:
Home (`index.html`), About, Gallery, Films, Services, Contact, Journal and FAQs.

## What the existing-page editor supports

1. Open Admin → Visual website editor → Edit existing website pages.
2. Choose a page from the dropdown.
3. Click **Enable element selection**.
4. Click a heading, paragraph, image, link, button, FAQ summary or similar text element in the preview.
5. Edit its text, or enter a replacement image/link URL, then click **Save selected element**.
6. Refresh the public page to verify the change.

The existing HTML layout and CSS remain in place. This editor changes selected text, image URLs and link URLs. It is not a freeform layout designer: it does not yet move sections, change CSS/layout, or add/remove blocks on the eight original pages. Custom pages remain managed separately in the page builder.

## One-time Supabase setup for this feature

Run `EXISTING-PAGE-EDITOR-SETUP.sql` once in the Supabase SQL Editor. This creates only the `site_page_edits` table and its access policies. It does not delete or replace existing website data.

## Publish

Upload and replace the extracted website files in the existing GitHub repository. Keep your current root `config.js` unchanged; it is intentionally not included in this ZIP. Do not delete your existing assets or other files. Admin URL:
`https://henilbhardiya2-dev.github.io/rudrashakti-arts/admin/`

After GitHub Pages finishes deploying, hard-refresh the Admin page with Cmd + Shift + R.
