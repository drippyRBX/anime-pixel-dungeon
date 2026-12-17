# Anime Pixel Dungeon — public link

This is the **exact in-app version** of Anime Pixel Dungeon, put on
the public link: same screens, same 8 tabs (Story / Summon / Quests /
Events / Arena / Trade / Team / Account), same characters and sprites,
same Joe Bart limited banner with serial numbers, shiny rolls,
banked shards and the pixelated summon cutscene, same battle system
(unit types, passives, stage menu, raid bosses), evolution, gear,
traits, speed shop, trading, profile picture/banner uploads, and
Owner/Admin panels.

The only difference from the in-app version is underneath: instead of
the app's server, accounts and progress live in Firebase
(Auth + Firestore, project `anime-pixel-dungeon-b5a49`), so anyone
with the link can register and play, and trades/leaderboard/arena
work between real players.

## Files

- `index.html` — page shell; loads Firebase compat SDK + the bundle.
- `assets/app.js`, `assets/app.css` — the bundled in-app client
  (cache-busted by content hash in `index.html`).
- `assets/joebart-cutscene.mp4` — Rizz's Joe Bart summon cutscene
  (also copied as `assets/joe-bart-cutscene.mp4`, the old filename).
- `firestore.rules` — the existing security rules, unchanged. This
  build needs **no** rules change and no Firebase console changes.

Source and rebuild instructions live in the sibling
`anime-pixel-dungeon-site-src/` folder (not part of the upload):
the client files there are copied verbatim from the in-app artifact,
and `src/api.ts` is the Firebase adapter replacing the server
actions. `bun build.mjs` in that folder regenerates this site.

## Accounts & existing players

- Log in with the same username + password as before. Existing
  accounts keep everything: Owner stays Owner, currencies, stage
  progress, speed unlocks, gear, and heroes — JOE BART keeps his
  serial number and shiny, and his old shards convert so 5 old
  shards = 60 new shards (evolve-ready). A few old-roster heroes
  with no in-app namesake convert to the closest in-app hero at the
  same level/stars (table in the site-src README).
- New accounts start with 60K coins, 12K gems, 130 tickets and
  Ren/Mika/Toma, exactly like in-app. Passwords need 6+ characters
  (Firebase minimum).
- Switching between saved accounts asks for that account's password
  (Firebase holds one login at a time; passwords are never stored).

## Notes / limits

- Admins can ban/unban regular players; gives, titles and
  force-evolve on other players are Owner-only on the public link
  (Firestore rules). The Owner can never be banned.
- Custom cutscene uploads cap at ~650KB and profile GIFs at ~330KB
  (Firestore document limit); big photos auto-shrink, GIFs under the
  cap stay animated.
- Gameplay runs in the browser (no game server), so progress is
  client-trusted like the previous public build. Joe Bart serials
  are enforced by the rules (+1 only, never reused).
