# Sanvik Home Care website

Static website for Sanvik Home Care (Sanvik LLC), Berkeley Heights, NJ. Hosted on Netlify.

| File | What it is |
|---|---|
| `index.html` | Home page (services, who we help, how it works, areas, FAQ, consultation form) |
| `careers.html` | Careers page with the caregiver application form |
| `privacy.html` | Privacy Policy |
| `robots.txt`, `sitemap.xml` | Helpers for search engines and AI assistants |

No build step: Netlify publishes the files in this folder as they are. Forms are handled by Netlify Forms.

Google Analytics 4 Measurement ID `G-LKDNVKXWEF` is set on every page (added Nov 15, 2026). To change it, replace it in `index.html`, `careers.html`, `privacy.html` and `referral/index.html`.

Google Ads conversion tracking is set up in the same `<head>` script on every page (`window.SANVIK_ADS`). Put the Google Ads tag ID in `id` and each conversion action's label in `labels` (`care` = consultation form, `join` = caregiver application, `phone` = phone taps), in all four pages. Until the ID is real, nothing is sent to Google Ads. Each form also sends a GA4 event (`care_consultation_submit`, `caregiver_application_submit`, `client_referral_submit`) that can be imported into Google Ads instead.
