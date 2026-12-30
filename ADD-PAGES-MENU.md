RUDRASHAKTI ARTS — PAGES & MENU UPGRADE

This upgrade adds:
- Admin > Pages & menu: create/edit/publish/delete custom pages.
- Admin > Pages & menu: add/edit/hide/delete navigation links.
- Public custom page template: custom-page.html?slug=your-page-slug
- Dynamic public navigation from the nav_items table.

IMPORTANT — ONE-TIME SUPABASE STEP
1. Open Supabase Dashboard > SQL Editor.
2. Choose New query.
3. Open pages-menu-setup.sql from this package, copy all its contents, and paste into SQL Editor.
4. Click Run. This is additive: it creates only custom_pages and nav_items and does not drop or replace existing tables.
5. Then upload the package files to the existing GitHub repository, but DO NOT overwrite config.js. Keep the current config.js containing your project URL and publishable key.
6. Open the live /admin/ page, sign in, and use the new Pages & menu tab.

A custom page is public only after Publish is checked. Menu links appear on the public website after saving and refreshing it.
The editor currently supports page title, URL slug, subtitle, body text and an optional externally hosted cover image URL. It is not yet a drag-and-drop Canva-style layout editor.
