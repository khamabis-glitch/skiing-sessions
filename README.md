# Skiing sessions

A family ski poll. Post a day and a place, then everyone ticks the times they can do, or says "Unavailable" or "Thinking about it". Includes a live Alpe d'Huez forecast.

Designed by James Faulkner.

## Put it live

1. **Settings > General > Danger Zone > Change visibility**: make the repository public (free GitHub Pages needs this).
2. **Settings > Pages**: under Branch choose `main` and `/ (root)`, then Save.
3. After a minute or two it's at https://khamabis-glitch.github.io/skiing-sessions/

## Keep the database working after 18 January 2027

The page shares the gift list's Firebase project (`christmas-lists-d01f4`), whose test rules expire on 18 January 2027. In the Firebase console open **Firestore Database > Rules**, paste in everything from `firestore.rules`, and press **Publish**. There are no logins, so anyone with the link can read and change sessions.

## Change things

Places, times and quotes are lists near the start of the script in `index.html`.

| Image | Used for |
| --- | --- |
| `images/hero.svg` | Skier at the top of the page |
| `images/background.svg` | Doodle background |
| `images/icon.svg`, `icon-180.png`, `icon-192.png`, `icon-512.png` | Browser tab and Home Screen icon |
| `images/share-preview.png` | Picture shown when the link is shared |

Fonts: Knewave and Barlow Semi Condensed (SIL Open Font License). Weather: [Open-Meteo](https://open-meteo.com/).
