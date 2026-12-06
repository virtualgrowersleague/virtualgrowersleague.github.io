# Virtual Growers League — website companion

Static site served by GitHub Pages at https://virtualgrowersleague.github.io/: game info, leaderboards, gallery, grower profiles, badges,
League Pass (Stripe checkout) and the Android APK download.

- `index.html` — the whole site (hash routes: `#/league`, `#/badges`, `#/g/<handle>`, `#/me`, `#/pass`, `#/download`, `#/terms`, `#/privacy`)
- `assets/` — fonts, logo, screenshots, badge art (`badges.js` is copied from the app)
- `download/VirtualGrowersLeague.apk` — latest APK

Data comes from the Supabase Edge Functions `league` (public League data) and `web` (sign-in codes,
grower pages, Stripe checkout/portal/webhook). There is no growing or workbench on the website.
