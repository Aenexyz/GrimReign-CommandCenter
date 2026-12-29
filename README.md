# GrimReign Command Center

The admin page of GrimReign: Shadows of Valroth, at https://command.grimreign.download.

Plain HTML, CSS and JavaScript, nothing to build. `app.js` holds the pages, `style.css` the look, `supabase.js` is the Supabase library (MIT).

This repository is public and holds no secrets. The key in `app.js` is the public one that the game itself uses. The server checks every request: only an account on the admin list that also passed the authenticator app can read or change anything.

Fonts: Grenze Gotisch and Alegreya Sans, SIL Open Font License.
