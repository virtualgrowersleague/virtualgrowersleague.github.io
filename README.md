# Virtual Growers League — website companion

Static site served by GitHub Pages at https://virtualgrowersleague.com/ (custom domain; the github.io address forwards there): game info, leaderboards, gallery, grower profiles, badges,
League Pass (Stripe checkout) and the Android APK download.

- `index.html` — the whole site (hash routes: `#/league`, `#/badges`, `#/g/<handle>`, `#/me`, `#/pass`, `#/download`, `#/terms`, `#/privacy`)
- `assets/` — fonts, logo, screenshots, badge art (`badges.js` is copied from the app)
- Pre-launch: `CFG.prelaunch` in index.html keeps the APK download, sign-in, League Pass and the League private and shows the waitlist (server function `waitlist`). The APK is not hosted here until launch.

Data comes from the Supabase Edge Functions `league` (public League data) and `web` (sign-in codes,
grower pages, Stripe checkout/portal/webhook). There is no growing or workbench on the website.
