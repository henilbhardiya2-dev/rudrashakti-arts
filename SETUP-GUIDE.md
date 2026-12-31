# Rudrashakti Arts — Pastel Premium Website

## 1. Preview the website
Open `index.html` in a browser. The site includes Home, Gallery, Films, Services, About, Journal, FAQs and Contact pages. Your uploaded logo and a previously uploaded portrait are included in `assets/`.

## 2. Publish the website on Netlify
1. Extract this ZIP on your computer.
2. Create/sign in to a free account at https://www.netlify.com/
3. Open https://app.netlify.com/drop
4. Drag the extracted website folder (the folder containing `index.html`) onto Netlify Drop.
5. Netlify will give you a public website address.

## 3. Activate the private Admin page
The admin is at `your-site.netlify.app/admin/`.

1. Create a Supabase project at https://supabase.com/
2. In Supabase, open SQL Editor, paste all of `supabase-setup.sql`, and run it.
3. Open Project Settings → API. Copy the Project URL and anon/public key.
4. Open `config.js` and replace the two `PASTE_...` values:
   - `supabaseUrl`: your Project URL
   - `supabaseAnonKey`: your anon/public key
5. In Supabase → Authentication → Users, create your admin user with your chosen email and strong password. Keep public sign-ups disabled.
6. Redeploy the updated website folder to Netlify.
7. Open `/admin/` and sign in using that email/password.

Important: Never put the Supabase service-role key in `config.js`. Use only the anon/public key.

## 4. What the Admin page can manage
- Email/password login through Supabase Auth.
- Upload multiple photos and videos in one batch.
- Organize media by Wedding, Engagement, Pre-Wedding, Maternity, Events, Portraits, Wedding Film, Teaser, Highlight and Reel.
- Publish or hide media; delete media.
- Edit core page headings, descriptions, footer tagline and business/contact details.
- Add logo and founder photo to cloud storage (the upload is saved to settings; replace the local assets manually if you want them reflected in the initial static page until the dynamic image setting is wired in a later enhancement).
- Add journal and FAQ entries to the database.

## 5. Storage and file size
The website supports many uploads, but no provider offers literally unlimited storage for free. This starter sets a 50 MB per-file limit in Supabase. You can change the bucket limit and your Supabase plan as your portfolio grows. Large video files should be compressed for web playback and uploaded in batches.

## 6. Brand links prefilled
WhatsApp: +91 9016958388
Email: rudrashaktiarts@gmail.com
Instagram: https://www.instagram.com/rudrashakti_art.s/

## 7. Personalization note
Your logo is used in the header and admin page. A previously uploaded portrait is used in the About page and as a subtle hero background. The visual direction is warm ivory, sage, muted blush and soft champagne accents.

## Expanded editor upgrade (31 Dec 2026)
1. Keep your existing `config.js` unchanged. Do not upload a blank or replacement config file.
2. In Supabase Dashboard → SQL Editor, run `POWERFUL-ADMIN-UPGRADE.sql` once. It creates the page-style and custom-page tables and sets their public-read / signed-in-admin policies. It also refreshes the site-settings policies. It does not delete existing content.
3. Upload the files from this ZIP to the root of your existing GitHub repository, replacing matching files while keeping your existing `config.js`.
4. Open the admin page and sign in with your existing Supabase admin account.
5. In Visual website editor, select an existing page and click an element in the preview. You can now save text/link changes and basic style controls (text/background colour, font size/family, alignment, radius, padding and width). Style changes are stored in Supabase and applied on public pages.
6. Use Custom page library to create, edit, publish, hide or delete custom pages. A published page opens at `custom-page.html?slug=your-slug`.
7. Gallery and Films cover images have separate upload controls. Keep the founder photo in the separate Founder / About photo control.

Notes: this upgrade preserves the current design and adds the listed controls; it is not a freeform drag-and-drop builder. Existing page structure and available elements remain defined by the HTML/CSS. A code-level layout or new feature change still requires a GitHub Pages deployment. Supabase Storage upload limits still apply (the free tier's per-file limit may reject large videos). Keep a backup of the current repository before replacing files.
