# Anime Pixel Dungeon

A mobile-first, Cookie Run Kingdom–style auto-battler / idle dungeon RPG that
runs entirely in the browser. Summon anime heroes (×1 / ×10 / ×100, standard,
event and custom banners), build a team, clear story chapters, equip gear with
random perks and set bonuses, reroll traits, evolve heroes, fight in the arena,
team up on the co-op Void Dragon raid, trade heroes/gear/currency with other
players, and climb the leaderboard.

It is a **public multiplayer game with real accounts**: username + password
login, switch-account for alts, per-account profile picture and banner uploads
from the phone gallery (GIFs stay animated), an Owner admin panel, and a
limited event unit — **Joe Bart** — whose every copy carries a global serial
number (#1, #2, #3, …) with a summon cutscene and a shiny variant.

There is no server to run and nothing to build. The game is one static page on
**GitHub Pages**, and all accounts/progress/trades live in **Firebase**
(Authentication + Cloud Firestore) on the free Spark plan.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game (HTML/CSS/JS in one file). Contains a clearly-marked `CONFIG` placeholder near the top of its script where the Firebase config goes. |
| `assets/joe-bart-cutscene.mp4` | The Joe Bart summon cutscene video. |
| `firestore.rules` | Firestore security rules. Paste these into the Firebase console (step 3) — they are what protect the Owner account, bans, trades and serial numbers. |
| `README.md` | This file. |

## Setup

Do these steps in order. Steps 1–3 are Firebase, step 4 is GitHub, step 5 is
the one that must not be skipped.

### 1. Create the Firebase project and web app

1. Go to the [Firebase console](https://console.firebase.google.com/) and
   **Add project** (any name, e.g. `anime-pixel-dungeon`). Google Analytics is
   optional — you can turn it off.
2. In the project, click the **Web** icon (`</>`) to add a web app. Give it a
   nickname (e.g. `anime-pixel-dungeon-web`). You do **not** need Firebase
   Hosting — the game is hosted on GitHub Pages.
3. Firebase shows a `firebaseConfig` object. Copy it into the clearly-marked
   **CONFIG placeholder at the top of the script in `index.html`**, replacing
   the placeholder values. It looks like:

   ```js
   const FIREBASE_CONFIG = {
     apiKey: "AIza…",
     authDomain: "your-project.firebaseapp.com",
     projectId: "your-project",
     storageBucket: "your-project.firebasestorage.app",
     messagingSenderId: "…",
     appId: "…"
   };
   ```

   Until real values are pasted in, the game shows its setup screen instead of
   the login screen — that is expected.

### 2. Enable Authentication

1. In the Firebase console: **Build → Authentication → Get started**.
2. **Sign-in method → Email/Password → Enable → Save.** (The game maps each
   username to a synthetic email behind the scenes; players only ever see
   username + password.)
3. **Authentication → Settings → Authorized domains → Add domain:**
   `drippyrbx.github.io`
   Also add `localhost` if you want to test the game locally. (`localhost` is
   usually already there.)

### 3. Create Firestore and publish the rules

1. **Build → Firestore Database → Create database.**
2. Choose **Start in production mode** (locked down — the rules in the next
   step open exactly what the game needs, nothing more). Pick a region close
   to you; it can't be changed later.
3. Open the **Rules** tab, delete what's there, paste the entire contents of
   `firestore.rules`, and click **Publish**.

Do not skip publishing the rules: production mode without them blocks the
game entirely, and test mode would let anyone rewrite anyone's account.

### 4. Publish on GitHub Pages

1. Create a **public** GitHub repository named `anime-pixel-dungeon` under the
   `drippyRBX` account.
2. Upload `index.html` and `assets/joe-bart-cutscene.mp4` (keep the `assets/`
   folder structure). Uploading `README.md` and `firestore.rules` too is
   optional but recommended, so the rules are versioned with the game.
3. In the repo: **Settings → Pages → Build and deployment → Deploy from a
   branch**, branch `main`, folder `/ (root)`. Save.
4. After a minute or two the game is live at:
   **https://drippyRBX.github.io/anime-pixel-dungeon/**

### 5. ⚠️ Register FIRST, before sharing the link

**The first person to register becomes the Owner, permanently.** The rules
make the Owner claim (`meta/owner`) create-once and immutable, and admins can
never ban the Owner — so if someone else registers first, they own the game.

So, before sending the link to anyone:

1. Open https://drippyRBX.github.io/anime-pixel-dungeon/ yourself.
2. Register with username **Rizz**. The game creates your account, claims the
   username, sees that no Owner exists yet, claims `meta/owner` for you, and
   promotes your account to Owner.
3. Confirm the Owner/admin panel is visible in-game. (Optionally double-check
   in the Firebase console: `users/<your-uid>` should have `role: "owner"`,
   and `meta/owner` should exist with your uid.)
4. *Then* share the link.

If someone somehow claims Owner first anyway, the only recovery is manual:
in the Firebase console (which bypasses the rules), delete `meta/owner`, set
the squatter's `role` back to `"player"`, and set Rizz's `role` to `"owner"`.

## How the data is laid out

| Collection / doc | Contents |
|---|---|
| `users/{uid}` | One doc per account: `username`, `usernameLower`, `title`, `role` (`player`/`admin`/`owner`), `banned`, `pfp`, `banner`, `customBanner`, `coins`, `gems`, `tickets`, `rerolls`, `speedUnlock` (max battle-speed tier owned), `heroes` (unit instances: id, charId, level, stars, trait, evolved, shiny, serial), `gear`, `team` (hero instance ids), `inventory` (evolution items etc.), `quests`, `story` (progress/stars), `stats`, `power`, `bestStage`, `pendingTradeId`, `createdAt`. The client saves its own progress fields here. |
| `usernames/{usernameLower}` | `{ uid, username }` claim doc created at registration. The doc id *is* the lowercase username, so claiming it is what makes names unique. Immutable after creation. |
| `trades/{tradeId}` | `fromUid`, `fromUsername`, `toUid`, `toUsername`, `offerFrom`/`offerTo` (`heroIds`, `gearIds`, `items`, `coins`, `gems`, `tickets`), `status` (`pending`/`countered`/`accepted-confirm`/`completed`/`declined`/`cancelled`), `confirmFrom`, `confirmTo`, `createdAt`, `updatedAt`, history note. Only the two participants can read a trade; terminal trades are kept as history, never deleted. |
| `meta/owner` | `{ ownerUid, username, claimedAt }` — the first-registrant Owner claim. |
| `meta/serials` | Limited-unit serial counters, e.g. `{ joe_bart: 137 }`. |
| `meta/raid` | Co-op Void Dragon shared boss: `{ hp, maxHp, level, updatedAt }`. |
| `meta/settings`, `meta/events` | Custom events/settings and the admin cutscene-replacement reference, written by Owner/admins, read by all signed-in players. |

Registration flow the client follows: create the Auth account → claim
`usernames/{usernameLower}` and create `users/{uid}` (role `player`) → if
`meta/owner` doesn't exist, claim it → promote own role to `owner`. The rules
allow the username claim and user doc in either order, but the client does
them together so a name is never half-claimed.

## Security model

The rules in `firestore.rules` enforce these hard rules no matter what a
modified client tries:

- **Nobody can ban the Owner** — not an admin, not the Owner themselves. A doc
  with `role: "owner"` can never have `banned: true`, the Owner can't remove
  their own owner role, and nobody can create a second owner.
- **Admins can only flip `banned` on regular players.** They can never ban the
  Owner or another admin, and cannot change any other field on someone else's
  account. Only the Owner promotes/demotes admins and sets titles.
- **Players can't touch their own `role`, `banned`, `title`, or username.**
  The single exception: a plain player may set their own role to `owner`
  *only* if `meta/owner` already names their uid — that's the first-registrant
  promotion, and it can only ever apply to one account.
- **`meta/owner` is create-once and immutable.** It can only be created by a
  signed-in user claiming it for themselves, and `ownerUid` can never change
  or be removed afterwards.
- **Username claims are immutable** and can only be created for yourself.
- **Profiles are readable by any signed-in player** — the leaderboard, arena,
  raid roster and trade search need it, and pfp/banner/progress being visible
  inside the game is intended. Arena/raid/leaderboard only ever *read* other
  players' docs.
- **Banned players** can't create or update trades, deal raid damage, or move
  serial counters. (The client should also refuse them at login; the rules are
  the backstop for the social systems.)
- **Everything else is denied** by default.

### Trading and the `pendingTradeId` window

Completing a trade means updating **both** players' docs (swapping the offered
heroes/gear/currency) plus the trade doc, atomically, in one Firestore
transaction. Normally a player may never write another player's doc, so the
rules open one narrow, opt-in window:

1. Both sides set their own confirm flag on the trade (each side controls
   only its own flag; offers lock once the trade reaches `accepted-confirm`,
   and changing an offer resets both confirmations).
2. Each player sets `pendingTradeId` on **their own** user doc to the trade
   id. This must be its own write, **before** the execution transaction —
   the rules check the pre-transaction state.
3. Either participant then runs the execution transaction: both user docs
   (gameplay fields only — `heroes`, `gear`, `coins`, `gems`, `tickets`,
   `rerolls`, `inventory`, `power`, `team` — and clearing `pendingTradeId`) plus the
   trade doc marked `completed`.

The rules allow that cross-player write only if the target's `pendingTradeId`
names a trade where caller and target are the two participants, the trade is
`accepted-confirm` with both confirm flags already true, the caller's own
`pendingTradeId` matches the same trade, and the write touches gameplay fields
only — never `role`, `banned`, `title`, or username. Clearing `pendingTradeId`
in the transaction closes the window.

**Residual risk:** during that window, a malicious participant running a
modified client could write *arbitrary* gameplay values into the other
player's doc (e.g. take more than the agreed offer), because the rules can't
verify that the new `heroes`/`coins` exactly match the trade offer. The window
is short and both sides opted in by confirming, but it is real. If a trade
execution fails or is abandoned, clear `pendingTradeId` (decline/cancel the
trade) to close the window. This is the accepted trade-off for serverless
trading; eliminating it would require a trusted server (e.g. Cloud Functions),
which needs a paid Firebase plan.

### Serial numbers (`meta/serials`)

Every limited unit (Joe Bart) gets the next global serial. The counter doc
may only ever move by **exactly +1 per write** — never down, never set to an
arbitrary value, no other field changed in that write — inside the same
transaction that grants the unit. Owner/admin grants use the same +1 path, so
granted copies take the next real serial too. The doc may be created by a
signed-in player with a starting value of 0 or 1.

Adding another limited unit later: add its counter key to `firestore.rules`
(the `hasOnly(['joe_bart'])` list plus an increment clause like `joe_bart`'s)
and re-publish the rules *before* that unit goes live, or its summons will be
rejected.

### Raid boss (`meta/raid`)

One shared Void Dragon HP pool for the whole game. Signed-in players may
create it if absent (full HP, sane values), then only **decrease** `hp`
(damage, never below 0, `maxHp`/`level` untouched). Once `hp` reaches 0,
anyone may reset it: exactly one level up, full HP, and `maxHp` larger than
before but at most 10×. Nobody can heal the boss or skip levels.

### Settings, events and the cutscene

`meta/settings` and `meta/events` are readable by all signed-in players and
writable only by the Owner/admins. The admin panel's cutscene replacement
stores a media *reference* (URL) there — the default cutscene ships as
`assets/joe-bart-cutscene.mp4`, and a replacement video itself is never stored
inside a Firestore doc (1 MiB limit); host it somewhere and point the setting
at it.

## Known limitations

This is a free, serverless fan game, so gameplay state is **client-trusted**:

- A player with a modified client can give *themselves* coins, gems, heroes,
  gear, speed unlocks, etc. The rules protect accounts, roles, bans, titles,
  usernames, other players' docs (outside the trade window above), and the
  serial counter — not a player's own progress. There is no way around this
  without a server validating every action.
- Hero serials on the `heroes` array are likewise client-written. The counter
  in `meta/serials` guarantees the *sequence* is real (serials are handed out
  +1 at a time and never reused), but the rules can't stop someone from
  editing their own hero to *claim* a serial they didn't draw. The Owner can
  spot-check suspicious low serials against `meta/serials` and ban abusers.
- A signed-in player could repeatedly increment `meta/serials` to inflate the
  counter (skipping future serial numbers), or deal a huge single hit to the
  raid boss. Both are griefing, not account compromise; ban the account.
- Profile pictures and banners are stored as **data URLs inside the user
  doc**, with client-side resizing and a size cap in the rules (each field
  ≤ 750 KB; Firestore docs max out at 1 MiB total). Very detailed GIFs may be
  shrunk or rejected — that's the trade-off for not using paid storage.
- Banned players can still read profiles and save their own solo progress if
  they bypass the client's login block; the rules cut them off from trades,
  raid and serials, which are the parts that affect other people.
- Free-tier quotas apply (Firestore Spark plan: ~50k reads / 20k writes a
  day). Fine for a friend group; a viral moment would need the Blaze plan.

## Is the Firebase API key secret?

No. The `apiKey` in the web config identifies the Firebase project; it is not
a password and is meant to ship in client code. What actually protects the
game is Firebase Authentication plus `firestore.rules`. Optionally, you can
restrict the key in the
[Google Cloud console](https://console.cloud.google.com/apis/credentials)
(API key → Application restrictions → HTTP referrers) to
`drippyrbx.github.io/*` (and `localhost` while testing) so other sites can't
use your project's quota. If you do this, make sure the referrer list includes
every domain the game is actually served from, or login will break.

## Troubleshooting

- **The game shows a setup screen instead of login.** The CONFIG placeholder
  in `index.html` hasn't been replaced with the real `firebaseConfig` yet
  (step 1), or the edited file wasn't uploaded. Check the top of the script
  in the deployed `index.html`.
- **`auth/unauthorized-domain` error when logging in.** The domain serving the
  game isn't in **Authentication → Settings → Authorized domains**. Add
  `drippyrbx.github.io` (step 2). If you renamed the repo or use a custom
  domain, add that domain too.
- **`Missing or insufficient permissions` errors.** The Firestore rules
  weren't published (step 3), or an old version is live. Re-paste
  `firestore.rules` into **Firestore → Rules** and click **Publish**; changes
  take effect within about a minute. Also make sure you're signed in — almost
  everything requires an account.
- **Login works but registration fails on the username.** That username is
  already claimed (`usernames/{name}` exists) — pick another. Claims are
  permanent, including for deleted/abandoned accounts.
- **The page looks stale after an update.** GitHub Pages and phone browsers
  cache aggressively. Hard-refresh, or add a cache-buster to the URL, e.g.
  `https://drippyRBX.github.io/anime-pixel-dungeon/?v=2` (bump the number each
  update). Removing and re-adding a home-screen shortcut also forces a fresh
  copy.
- **Cutscene doesn't play.** Confirm `assets/joe-bart-cutscene.mp4` was
  uploaded with that exact path/casing, or check the replacement reference in
  the admin panel (`meta/settings`) points at a reachable video URL.
- **Owner panel missing after registering.** Someone else registered first and
  claimed Owner, or `meta/owner` was created during testing. See the manual
  recovery in step 5.

## Patch notes — Dec 17, 2026

- **UI matches the in-app version**: Press Start 2P headings + Nunito body,
  flat `#16122e` background / `#241d4d` panels, chunky 3px black borders with
  hard offset shadows, 8-tab bottom nav (Story, Summon, Quests, Events,
  Arena, Trade, Team, Account) with SVG icons, round profile picture +
  currency pills up top, login screen with 5-sprite row, LOG IN / CREATE
  ACCOUNT toggle and a big PLAY! button, story screen with chapter chips,
  team sprite row and Auto toggles, rarity-tinted hero cards with bobbing
  sprites. Character models stay the slimmer anime style.
- **Evolution item sources**: tap any evolution item (Team tab inventory or a
  hero's Evolution section) to see exactly where it drops, with chances.
  Sources are generated from the real drop tables, so they always match.
  Dragon Heart / Void Crystal / Star Core / Jupiter Core now actually drop
  (chapter bosses 3-5/4-5/5-5/6-5, event boss stages, raids).
- **4 new raid bosses** (Arena tab → Raid Bosses), each with a custom
  mechanic: Crimson Golem (Blood Shield — shatter with 8 Bleed stacks),
  Ember Titan (reflects Physical + burn aura), Frost Lich Queen (healing
  totems guard her — kill them first), Tempest Wyrm (summons adds, enrage
  timer at 45s). Void Dragon remains the shared co-op boss; the new raids
  are per-player fights with win/loss rewards including specific evo items
  (Firestore rules only allow shared HP writes on `meta/raid`, so no rules
  change was needed).
- **Unit damage types**: Physical, Bleed, Magic, Fire, Ice, Lightning, Holy,
  Dark, Poison, Cosmic (Joe Bart). Weakness = 1.5x, resistance = 0.5x,
  Cosmic ignores resistance. Bleed/Poison/Fire stack real damage-over-time
  (up to 8 stacks, ignores DEF).
- **Stage mechanics + in-stage menu**: every chapter/event/raid has a
  mechanic (ember aura, freeze slow, regeneration, sky evasion, void ATK
  buff, Jupiter gravity, boss enrage). Tap 📋 MENU in battle (pauses) or a
  stage before entering to see mechanics, enemies, weak/resist types,
  recommended unit types (with ✅/❌ vs your current team) and drops.
- **Passives**: every hero has one — shields, revive-once, lifesteal, crit,
  team ATK/heal auras, DoT amplification, faster ability charge, boss
  damage, reflect, attack speed. Shown on the hero detail screen.
