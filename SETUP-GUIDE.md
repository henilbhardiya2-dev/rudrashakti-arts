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
