# Rudrashakti Arts — Visual editor upgrade

This upgrade adds a visual page builder for new custom pages, a database-backed header/footer menu manager, gallery collection management, editable/replacable media items, and global colour/home-cover settings.

## Important: keep your current connection

- The ZIP intentionally does **not** include `config.js`.
- Do not delete or replace the `config.js` already in your GitHub repository.
- Keep your existing Supabase project and current media/settings tables.

## One-time database setup

1. Open your Supabase project → SQL Editor → New query.
2. Open `PAGES-MENU-SETUP.sql` from this package and copy all its contents.
3. Paste it into SQL Editor and click Run.
4. This is additive: it creates `site_pages`, `site_navigation` and `site_collections`; it does not drop or overwrite your existing website tables or media.

## Publish the website files

Upload and replace the extracted package files in your existing GitHub repository. Preserve your existing root `config.js` exactly as it is. Then wait for GitHub Pages to finish deploying.

Admin URL: `https://henilbhardiya2-dev.github.io/rudrashakti-arts/admin/`

## What the added controls do

- Visual website editor: create, edit, publish/hide and delete custom pages; change cover image, cover position, heading, description and section content; move sections up/down; preview the saved page.
- Navigation manager: add, edit, hide/show, reorder and delete header/footer menu items.
- Gallery collections: add, rename, hide/show and delete collections. Deleting a collection does not delete media files.
- Media library: edit title/category, replace a file, hide/publish and delete media.
- Website settings: change accent, background and text colours; upload a homepage cover image; change logo and founder photo.

## Known boundaries

The visual builder currently creates and manages **custom pages** served through `page.html?slug=...`. The existing built-in pages (Home, About, Gallery, Films, Services, Contact, Journal and FAQs) retain their current layouts; their existing text/settings controls and media feeds continue to work. This build does not yet provide click-any-element visual editing of every element on those legacy page layouts. The preview displays the saved version after you save.

Media storage remains subject to your existing Supabase bucket limit (currently 50 MB per file on the configured free setup).
