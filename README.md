## POLISH MARATHON BATCH 1 (v39, Dec 20, 2026)

Deep audit (battle/UI/save) + fixes. Save safety: apdRev/mirrorRev
revision tracking — minimal saves no longer roll back heroes/gear/
team/evo/family on reload; trade cross-write bumps mirrorRev
(**firestore.rules changed: mirrorRev added to tradeExecutionAllowed
— parent must publish rules**). Welcome mail one-time
(welcomeMailClaimed, was infinitely re-claimable), unclaimed mail
never cap-dropped, lastClaims 10->100, claimId format validated.
finiteInt guards: buyEvoItem qty, battle stageId/stars/damage/kills,
event stage 1-5, infinite floor/rewards capped finite; normalizeState
clamps core currencies/heroes/stats and drops unknown heroes.
Auth: per-token requireUid in-flight/fail maps (wrong-account load
fix), waitAuthUser 8s timeout, login tries all email versions,
cancel != prompt failure, recovery flag cleared on switch.
Battle: staff auto-ability 0.8s throttle (manual unlimited), perf
scene cap slice(-0) bug fixed, finish/FX timers cleared on unmount,
dummy never auto-wins, interp alpha cap 1.6->1.15, placement
deselects hero, inspect clears on leak, shield partial absorption,
wave-call queue cap, important events evict dmg/fx at cap.
UI/models: IconModel maps catalog emoji icons to decor models
(loot panel + Play thumbs/headers now models), perf mode no longer
deletes HUD, chat 44px targets + break-words + dvh, preset row
wraps, HUD pfp 44px + pills shrink-0, inputs/selects/range 44px,
large-text reaches 9/10px, decor flex:none, mode list padding.
Sprite/countdown tickers resume after tab hide.
Tests: new test/polish1.test.mjs 14/14; all non-browser suites pass
(browser skipped, known VM fixture). tsc clean. Local only,
parent deploys ?v=45 + publishes firestore.rules.

## ACTUAL MODELS + SMOOTH ENEMIES (v38, Dec 20, 2026)

Rizz: "Don't use emojis I want u do use actually models for stuff
like the base and spawn" + menu screenshot "use actual models for
this" + "enemies feel a little laggy they move laggy fix please".
Generated 4 green-screen Style C sheets (structures / nature+props /
menu icons A / menu icons B), flood-fill chroma-keyed (green foliage
survives), sliced, contact-sheet eyeballed, packed into ONE decor
atlas `assets/decor-atlas.webp + REPLACED assets/sprites-atlas.webp (q75 rows 0-35) + NEW assets/sprites-atlas-2.webp (q75 rows 36-70)` (1536x960, 36 models, ~394KB):
torii, portal, barn, tent, castle, volcano, cabin, arena, tree,
pine, snowpine, cactus, cherry, rock, target, snowman, gravestone,
lantern, bones, chest, ticket, dice, star, cart, crystalball,
scroll, book, chat, swords, gear, hero, trade, heart, coin, gem,
moon. Individual models kept locally in `assets/decor/` (not loaded).
Battle: base=torii model, spawn=portal model, all theme decorations
are models with shadows; HUD/upgrade/victory/ability scenes/
projectiles/stun/death/tower markers use models or pixel shapes.
Main menu: every button + currency + PLAY + Battle Pass + scene
moon/torii/trees are models, labels kept. Smooth enemies: engine
still ticks 10Hz, rendering interpolates path distance on
requestAnimationFrame with transform-only DOM writes (no per-frame
React re-render), walk-frame step syncs to enemy speed. Honest:
emoji remain in some older text screens (shop/quests/wiki lists,
chat emotes, log history); battle + main menu are model-based.
**Deploy needs the NEW file `assets/decor-atlas.webp + REPLACED assets/sprites-atlas.webp (q75 rows 0-35) + NEW assets/sprites-atlas-2.webp (q75 rows 36-70)`** plus root
index.html/README and assets/app.js/app.css. No Firestore rules
change. Local only — parent deploys (?v=44).

## 🔥 FINAL REAL SPRITES: ABSOLUTE + GOBLIN LORD FORMS (v37, Dec 20, 2026)

Generated 4 green-screen Style C sheets, sliced/chroma-keyed/despilled,
contact-sheet eyeballed (all clearly recognizable): **Anti-Spiral
Absolute Despair** (white spiral markings, despair beam, galaxy
collapse), **Goblin Lord Hobgoblin King** (gold crown, club smash,
horde roar), **Goblin Paladin** (silver holy armor, sword + shield),
**Goblin Demon Lord** (red horns/wings, flaming claws, demon portal)
— 8 frames each, atlas extended 67→71 rows (1280x13632, 568 frames,
q47 ~3.30MB), REAL_SPRITES wired. **Audit: all 43 heroes, every
MC/MV form, 10 monsters and 10 raid bosses now map to real sheets —
zero code-drawn units.** The 24 generic heroes use closest real
archetype sheets matched by element/role (e.g. Ren/Kenji→Ace,
Mika/Hana→Nami, Yuki/Freya/Seraphina/Aurelia→Aurora, Ryujin→Sea
Emperor raid, Void King→Anti-Spiral King); own unique sheets can
replace archetypes later. No Firestore rules change in v37. Local
only — parent deploys (?v=43).

## 🔥 MORE REAL SPRITES: SLAYER FORM, MEGA WEAPON, NEMESIS + GALAXY (v36, Dec 20, 2026)

Generated 4 green-screen Style C sheets, sliced/chroma-keyed/despilled,
contact-sheet eyeballed (all clearly recognizable): **Goblin Slayer
Slayer form** (worn steel helmet, red eye slit, sword + skull shield,
trap-set + potion-throw), **Garmadon Mega Weapon** (four-armed dark
lord, huge golden-purple mega weapon slash, dark spinjitzu tornado),
**Anti-Spiral Nemesis** (cyan spiral markings, despair beam, nemesis
field), **Anti-Spiral Galaxy Despair** (green galaxy spiral chest,
galaxy collapse blast) — 8 frames each, atlas extended 63→67 rows
(1280x12864, 536 frames, q47 ~3.17MB), REAL_SPRITES wired
(battle/menu/login/summon/cards). 46 hero units/forms + 10 raid bosses
+ 10 monsters now real. Pending honest: Anti-Spiral Absolute, Goblin
Lord Hobgoblin/Paladin/Demon, generics. No Firestore rules change in
v36. Local only — parent deploys (?v=42).

## 🔥 MORE REAL SPRITES: GOBLIN LORD RAID, DARK LORD + ONI GARMADON, MESSENGER (v35, Dec 20, 2026)

Generated 4 green-screen Style C sheets, sliced/chroma-keyed/despilled
+ neighbor-bleed component cleanup (Messenger windup/strike bounds
hand-placed — its despair beam connects the frames), contact-sheet
eyeballed (all clearly recognizable): **Goblin Lord raid boss** (gold
crown, red cape, bone armor, giant club smash, call-the-horde roar;
wired via REAL_RAID_BOSSES goblin_lord — **every raid boss now real**),
**Garmadon Dark Lord** (four arms, purple darkness, dark spinjitzu
tornado), **Garmadon Oni** (white oni mask of hatred, red aura, claw
slash + destruction burst), **Anti-Spiral Messenger** (black void
entity, cyan spiral eyes/core, despair beam; Messenger is the
Anti-Spiral base form, so the sheet replaces its art via
antispiral-base → antispiral-messenger) — 8 frames each, atlas
extended 59→63 rows (1280x12096, 504 frames, q47 ~2.97MB),
REAL_SPRITES wired (battle/menu/login/summon/cards + raid). 42 hero
units/forms + 10 raid bosses now real. Pending honest: Goblin Slayer
Slayer form, Garmadon Mega Weapon, Anti-Spiral
Nemesis/Galaxy/Absolute, Goblin Lord Hobgoblin/Paladin/Demon,
generics. No Firestore rules change in v35. Local only — parent
deploys (?v=41).

## 🔥 MORE REAL SPRITES: SILVER + NIGHTMARE SLAYER, GOBLIN LORD + ANTI-SPIRAL RAID (v34, Dec 20, 2026)

Generated 4 green-screen Style C sheets, sliced/chroma-keyed/despilled
+ neighbor-bleed component cleanup, contact-sheet eyeballed (all
clearly recognizable): **Goblin Slayer Silver Rank** (polished silver
armor/helmet, red eye slit, trap throw, potion+scroll pose),
**Goblin Slayer Nightmare** (blackened armor, red cape/aura, blazing
red eye), **Goblin Lord base** (gold crown, red cape, bone necklace,
club smash, call-the-horde roar), **Anti-Spiral raid boss** (black
void entity, green spiral galaxy eyes/chest, despair beam; wired via
REAL_RAID_BOSSES anti_spiral) — 8 frames each, atlas extended
55→59 rows (1280x11328, 472 frames, q65 ~2.95MB), REAL_SPRITES wired
(battle/menu/login/summon/cards + raid). 40 hero units + 9 raid
bosses now real. Pending honest: Goblin Slayer Slayer form, Garmadon
Dark Lord/Mega Weapon/Oni, Anti-Spiral Messenger/Nemesis/Galaxy/
Absolute, Goblin Lord Hobgoblin/Paladin/Demon, generics, last raid
boss (Goblin Lord). No Firestore rules change in v34. Local only —
parent deploys (?v=40).

## 🔥 MORE REAL SPRITES: YOUNG + MASTER LLOYD, GARMADON + ANTI-SPIRAL (v33, Dec 20, 2026)

Generated 4 green-screen Style C sheets, sliced/chroma-keyed/despilled
(tight key so Anti-Spiral's green spiral glow survives),
contact-sheet eyeballed (all clearly recognizable): **Young Lloyd**
(small blond ninja, green gi, spinjitzu), **Lloyd Elemental Master**
(dark green gi, elemental orbs + fusion blast), **Lord Garmadon base**
(black/purple armor, red eyes, dark spinjitzu tornado), **Anti-Spiral
base** (dark spiral entity, glowing green spiral eyes, despair beam)
— 8 frames each, atlas extended 51→55 rows (1280x10560, 440 frames),
REAL_SPRITES wired (battle/menu/login/summon/cards). 37 hero units
now real. Pending honest: Goblin Slayer Slayer/Silver/Nightmare
forms, Garmadon Dark Lord/Mega Weapon/Oni, Anti-Spiral
Messenger/Nemesis/Galaxy/Absolute, Goblin Lord other forms, generics,
last 2 raid bosses (Anti-Spiral, Goblin Lord). No Firestore rules
change in v33. Local only — parent deploys (?v=39).

## 🔥 MORE REAL SPRITES: GURREN + ARC SIMON, GOBLIN SLAYER + GOLDEN LLOYD (v32, Dec 20, 2026)

Generated 4 green-screen Style C sheets, sliced/chroma-keyed (tight
key + light despill so Simon's green spiral drill survives),
contact-sheet eyeballed (all clearly recognizable): **Simon Gurren
Lagann** (red jacket, green drill), **Simon Arc-Gurren** (teal armor,
cyan drill cannon), **Goblin Slayer base** (steel helmet, red eye,
sword + shield), **Lloyd Golden Ninja** (golden gi, spinjitzu tornado
+ golden dragon) — 8 frames each, atlas extended 47→51 rows
(1280x9792, 408 frames, q66), REAL_SPRITES wired
(battle/menu/login/summon/cards). 33 hero units now real. Pending
honest: Goblin Slayer Slayer/Silver/Nightmare forms, Lloyd
Young/Master, Garmadon/Anti-Spiral/Goblin Lord other forms, generics,
last 2 raid bosses (Anti-Spiral, Goblin Lord). No Firestore rules
change in v32. Local only — parent deploys (?v=38).

## 🔥 MORE REAL SPRITES: SAGE + KCM NARUTO, SIMON + LLOYD GREEN (v31, Dec 20, 2026)

Generated 4 green-screen Style C sheets, sliced/chroma-keyed/despilled
(tight key so Lloyd/Simon green energy survives), contact-sheet
eyeballed (all clearly recognizable): **Naruto Sage Mode** (red cloak,
Rasenshuriken), **Naruto KCM** (golden Kurama cloak, chakra arms),
**Simon base** (goggles, core drill — also wired to Lagann form),
**Lloyd Green Ninja** (green gi, spinjitzu tornado) — 8 frames each,
atlas extended 43→47 rows (1280x9024, 376 frames, ~2.39MB q66),
REAL_SPRITES wired (battle/menu/login/summon/cards). 29 hero units
now real. Pending honest: Simon Gurren/Arc, Goblin Slayer other
forms, Lloyd Young/Golden/Master, Garmadon/Anti-Spiral/Goblin Lord
other forms, generics, last 2 raid bosses (Anti-Spiral, Goblin
Lord). No Firestore rules change in v31. Local only — parent
deploys (?v=37).

## 🔥 MORE REAL SPRITES: GOBLIN GOD, BLOODHIDE, SUN GOD GUARDIAN + NARUTO (v30, Dec 20, 2026)

Generated 4 green-screen Style C sheets, sliced/chroma-keyed/despilled,
contact-sheet eyeballed (all clearly recognizable): **Goblin Lord
Goblin God form** (club smash + horde summon), **Naruto base**
(Rasengan strike + shadow-clone hand sign), raid bosses **Bloodhide**
(claw slash + blood roar) and **Sun God Guardian** (solar punch +
drums of liberation) — 8 frames each, atlas extended 39→43 rows
(1280x8256, 344 frames, ~2.23MB q66), REAL_SPRITES +
REAL_RAID_BOSSES wired (battle/menu/login/summon/cards + raid list).
Pending honest: Simon/Goblin Slayer/Lloyd/Garmadon/Anti-Spiral other
forms, Naruto Sage/KCM, Goblin Lord other forms, generics, last 2
raid bosses (Anti-Spiral, Goblin Lord). No Firestore rules change in
v30. Local only — parent deploys (?v=36).

## 🔥 MORE REAL SPRITES: LLOYD DRAGON, SIX PATHS, ONI EMPEROR + ANTI-SPIRAL KING (v29, Dec 20, 2026)

4 new generated green-screen Style C sheets sliced/chroma-keyed/
despilled into 8 frames each (idle x2, windup, strike, ability,
pose, hurt, victory): **Lloyd Ultimate Spinjitzu Dragon** (green/gold
ninja, spinjitzu tornado), **Naruto Six Paths** (truth-seeker orbs,
Rasenshuriken), **Lord Garmadon Oni Emperor** (four arms, purple oni
slash), **Anti-Spiral King** (galaxy cloak, despair beam). Wired via
`REAL_SPRITES` (`lloyd-dragon`, `naruto-sixpaths`,
`garmadon-emperor`, `antispiral-king` spriteKeys) — battle, menu,
login/loading, summon and cards animate with real frames. Atlas
extended 35→39 rows (1280x7488, 312 frames, ~2.06MB q66, rebuilt
from individual frames); 23 hero units now real. Contact sheet
eyeballed — all 4 clearly recognizable.
**Pending sheets (honest):** Simon/Goblin Slayer/Lloyd/Naruto/
Garmadon/Anti-Spiral other forms, Goblin Lord forms, generics, and
4 raid bosses (Bloodhide, Sun God Guardian, Anti-Spiral, Goblin
Lord). No Firestore rules change in v29.

## 🔥 MORE REAL SPRITES: SNAKEMAN, JOE BART, TENGEN TOPPA + DOOM (v28, Dec 20, 2026)

4 new generated green-screen Style C sheets sliced/chroma-keyed/
despilled/component-cleaned into 8 frames each (idle x2, windup,
strike, ability, pose, hurt, victory): **Luffy Snakeman** (Black
Mamba barrage), **Joe Bart** (astronaut, Jupiter gravity descent),
**Simon Tengen Toppa** (galaxy mech, Giga Drill), **Goblin Slayer
Doom form** (red-eye helmet, sword slash). Wired via `REAL_SPRITES`
(`luffy-snakeman`, `joebart`, `simon-tengen`, `goblin-doom`
spriteKeys) — battle, menu, login/loading, summon and cards all
animate with real frames. Atlas extended 31→35 rows (1280x6720,
280 frames, ~1.89MB q66); 19 hero units now real. Contact sheet
eyeballed — all 4 clearly recognizable.
**Pending sheets (honest):** Simon/Goblin Slayer/Lloyd/Naruto other
forms, MVs (Garmadon, Anti-Spiral, Goblin Lord), generics, and
4 raid bosses (Bloodhide, Sun God Guardian, Anti-Spiral, Goblin
Lord). No Firestore rules change in v28.

## 🔥 MORE REAL SPRITES: LAW, ACE, GEAR 2 + BOUNDMAN (v27, Dec 20, 2026)

4 new generated green-screen Style C sheets sliced/chroma-keyed/
despilled into 8 frames each (idle x2, windup, strike, ability, pose,
hurt, victory): **Law** (ROOM sphere + Gamma Knife), **Ace** (fire
fist / Flame Emperor), **Luffy Gear 2** (steaming Jet Pistol),
**Luffy Boundman** (giant Haki fists). Wired via `REAL_SPRITES`
(`law`, `ace`, `luffy-gear2`, `luffy-boundman` spriteKeys) — battle,
menu, login/loading, summon and cards all animate with real frames.
Atlas extended 27→31 rows (1280x5952, 248 frames, ~1.69MB q66);
15 hero units now real. Contact sheet eyeballed; Boundman hurt frame
neighbor-sliver cleaned, Gear 2 strike boundary hand-tuned.
**Pending sheets (honest):** Snakeman, Joe Bart, Simon/Goblin
Slayer/Lloyd/Naruto forms, MVs (Garmadon, Anti-Spiral, Goblin Lord),
generics, and 4 raid bosses (Bloodhide, Sun God Guardian,
Anti-Spiral, Goblin Lord). No Firestore rules change in v27.

## 🕹️ PIXEL UI + MEGA BUG FIX + MONSTER SPRITES (v26, Dec 20, 2026)

**Named bugs fixed:** (1) Units (Naruto/Physical brawlers) not hitting
enemies in range — flying enemies were immune to non-anti-air towers.
Now EVERY tower hits flying in range; anti-air = +50% bonus damage.
Brawler range 2.2→2.6 + splash, Assassin/Tank/Swordsman/Berserker
ranges up, first shot 0.05s after placement. (2) Upgrade menu
redesigned: pixel panel, DMG/RANGE current→next, big UPGRADE (price /
can't-afford state) + SELL, targeting, abilities. (3) Win-screen
stuck: finish now fires even while paused/menu/targeting (was gated
behind pause check), VICTORY overlay has CLAIM button, claiming shows
instantly with MENU escape + 15s timeout + RETRY CLAIM, rewards screen
has RETRY / NEXT / MENU.

**Audit fixes:** raid boss battle sprite was baked at config time
(transparent placeholder if atlas not loaded = invisible boss) — now
`raidBossId` passthrough + animated `RaidBossImg`; tapping enemy/tower
while placing places on that cell instead of inspect/select; range
circle was wrong shape (aspect-ratio on % width) — true ellipse now;
auto-ability targeting ignores reached enemies; AoE ignores reached.

**Pixel UI:** override layer at end of `theme.css` — chunky 3px black
borders, hard offset shadows, square corners, solid saturated panels,
dithered bg, pixel headings. Layout unchanged. Modern glass layer
remains below for reference; cascade wins.

**Real sprites:** ALL 10 monsters (Slime, Goblin, Skeleton, Lava Imp,
Frost Wolf, Void Wraith, Dragon, Pixel God, Cave Spider, Mushroom
Brute) + 6/10 raid bosses (Void Dragon, Magma Colossus, Plague
Mother, Mirror Wraith, Gravity Titan, Sea Emperor) — 4 generated
green-screen sheets, 2 walk frames each, flood-fill chroma (slime
hole-filled), atlas now 1280x5184 / 27 rows / ~1.49MB q66.
**Pending sheets:** raid Bloodhide, Sun God Guardian, Anti-Spiral,
Goblin Lord; heroes Gear2/Boundman/Snakeman, Law, Ace, Joe Bart,
Simon/Goblin Slayer/Lloyd/Naruto forms, Garmadon, Anti-Spiral,
Goblin Lord, generics. No Firestore rules change in v26.

# Anime Pixel Dungeon — public link

This is the **exact in-app version** of Anime Pixel Dungeon, put on
the public link: same screens and tabs (Story / Summon / Quests /
Events / Arena / Trade / Team / Wiki / Pass / Account), same characters and sprites,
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



## 🛟 SAVE + LOGIN FIX + MORE REAL SPRITES (v25, Dec 20, 2026)

**⭐ STANDING SPRITE RULE (Rizz, Dec 20, 2026): every unit — existing
and any NEW unit — must use real generated sprite-sheet art (Style C
clean 32-bit, green-screen sheet sliced/chroma-keyed into
idle/attack/ability/hurt/victory frames) + frame animation, NEVER
code-drawn/emoji sprites.** Rizz rejected code-drawn sprites ("They
look nothing like that") and loved the real Gear 5/Reaper sheets.
Future builders: generate sheet first, slice, add atlas row +
`REAL_SPRITES` entry in `src/sprites.ts`, then ship the unit.

**Bug fixes:** (1) "Missing or insufficient permissions" on summon/
everything despite 1.3K tickets/497M gems — balances fine, write
rejected: rules `validImageField` checked the EXISTING pfp/banner on
every self-save, so one oversize legacy image blocked all saves;
mirrors could carry undefined/NaN; doc near 1 MiB. Fix: sanitize
payloads, heal oversize images (clear), minimal-payload retry ladder,
plain-word errors, raw permission toast sanitized. **Rules changed**
(`imageFieldOk`: cap only when field changes) — **publish
firestore.rules**. (2) Password loop: `requireUid` prompted on every
parallel api call when session uid != token and discarded correct
sign-ins after email-version bumps. Fix: LOCAL persistence explicit,
in-flight prompt dedupe, 60s no-reprompt, try all email versions,
adopt uid owning same username.

**Real sprites now (11):** Gear 5, Baryon, Reaper, Krampus, Aurora,
El Silbón, Zoro, **Luffy base, Sanji, Nami, Chopper** (atlas
1280x2112, 88 frames). **Pending:** Gear2/Boundman/Snakeman, Law,
Ace, Joe Bart, Simon forms, Goblin Slayer, Lloyd, Naruto
base/Sage/KCM/SixPaths, Garmadon, Anti-Spiral, Goblin Lord, generics,
enemies/bosses.

## 🔥 REAL SPRITES (v24, Dec 20, 2026)

Rizz rejected code-drawn sprites ("they look nothing like that"). Real
generated Style C sprite sheets, chroma-keyed into transparent frames in
`assets/sprites/` (8 frames/unit: idle x2, windup, strike, ability, pose,
hurt, victory; 192px tall WebP, ~676KB total for 7 units).
**Upgraded:** Gear 5 Luffy, Baryon Naruto, Grim Reaper, Krampus, Aurora,
El Silbón, Zoro — real art in battle/menu/login/summon/cards with frame
animation. **Still code sprites pending next batch:** everyone else
(Sanji sheet generation was blocked; Luffy base, Nami, Chopper, Law, Ace,
Joe Bart, Simon, Goblin Slayer, Lloyd, Naruto base, Garmadon,
Anti-Spiral, Goblin Lord + generics/enemies).

## 🎨 STYLE C SPRITES + FULL-SCREEN MENU + MODE SELECT (v23, Dec 20, 2026)

Rizz: "characters to actually be moving not some emojis… better
looking pixel art this one looks mashed up and doesn't look like the
characters at all" — he picked **Style C (clean 32-bit JRPG)** from
reference sheets, then: "I don't want the bottom stuff… full screen
main menu", an animation sample, and a full-screen mode/stage
select reference ("when u click story it alike a drop down make it
like this… full screen this for story raid and everything else").

**Sprites:** every unit/enemy/boss redrawn Style C on the 48x72 grid —
bigger readable heads/faces, clean silhouettes, bright signature
colors, outline + simple shading, aura flames as a few big tongues
(no noise confetti). Signature features per character: Gear 5 cloud
hair + huge grin + purple sash, Baryon/KCM chakra cloak + seal,
Reaper void face + giant curved scythe, Krampus red demon face +
ram horns + bell chain + sack, Aurora crown + gown, Zoro haramaki +
3 swords, Sanji suit + flaming leg, Chopper pink hat + blue nose,
etc. **Real frame animation** (procedural pose frames, arms/weapons
actually move): idle x4, attack windup/strike/recover x3, ability
x2, hurt, death, enemy walk x4 — in TD battle (towers attack, enemies
walk/hurt), menu team, login/loading keyart, summon reveal, unit
cards. One shared ~9fps ticker (`src/Sprite.tsx`), cached frames,
Performance Mode/ANIM toggle respected. Emoji-as-character removed
(keyart props, battle kind markers). Sample preview for Rizz:
`files/animation-sample.html` (standalone, Gear 5/Baryon/Reaper/
Krampus/Aurora idle+attack vs dummy + ability VFX buttons).

**Full-screen main menu, NO bottom nav:** the bottom tab bar is
deleted. The menu scene is the hub — PLAY, Codes, Rerolls, Units,
Shop, Summon, Quests, Events, Trade, Wiki, Chat, Account, Settings,
Battle Pass, profile/currencies top, level/EXP + pass bottom.
Badges on menu buttons (chat unread, quest ready, pass claimable,
mail). Sub-screens get ← MENU back button. Battle HUD/tower bar
unchanged (gameplay).

**Full-screen mode/stage select:** Play hub and Story use the
reference layout — left list (art thumbnail + name + stars), right
big preview (map art, name, stage nodes 1-5 locked/unlocked,
NORMAL/HARD toggle), LOOT panel (real reward icons/amounts,
first-clear bonus, drop %), bottom BACK + AUTO STAGE + big green
SELECT. Portrait: list becomes top carousel, preview below.
**Hard mode (story):** enemies x2.5 HP/ATK, loot x2 (coins/gems/
tickets/stones), gear guaranteed — `HARD_ENEMY_MULT`/`HARD_LOOT_MULT`
+ `hardLoot()` in catalog, enforced in `completeBattle`.

Tests: `test/stylec.test.mjs` (all heroes/forms render, clean
palettes, signature colors, frames differ, no emoji characters, no
bottom nav, menu routes/badges/back, mode select, hard loot).
GAME_VERSION 23. Local only — parent deploys (?v=29).

## 🏠 MAIN MENU + UNIT ANIMATION + ABILITY VFX + CODES (v22, Dec 20, 2026)

Rizz sent a reference main menu: "I want the main menu to look like
this kinda and the unit alike those with animations just like them
for abilitys too cuz they just jump for there animation and they
slide on the screen for the abilities not cool looking like if
sukuna was in the game I would want his domain to actually pop up
and the slash effects happen" — plus: "I don't like the log screen
or loading screen I want like actually pose for them instead of
them just floating and a cool background."

**Main menu (new home/landing):** night map scene (moon, stars,
aurora, torii, trees, grass checkerboard, dirt path, particles),
big gold pixel **APD** logo + ANIME PIXEL DUNGEON + PIXEL TOWER
DEFENSE banner, your team standing center with ground shadows,
giant green ⚔️ PLAY (→ Play hub), side buttons CODES / REROLLS
(traits) / UNITS / SHOP / purple SUMMON, bottom bar SETTINGS +
player level/EXP bar (derived from stage/clears/summons/infinite/
pass kills, no new stored field) + BATTLE PASS tier, currencies on
top. Bottom nav kept (Home tab added, 11 tabs). Portrait +
landscape layouts.

**🎟️ Codes:** CODES button opens redeem modal (currency/trait
tokens/unit, one per account). Manager/Head Admin/Owner create
codes in the admin panel: reward, optional unit prize (never
staff-only MC/MV/Reaper), max uses, expiry hours, 🎲 random-code
generator, disable, use counts. Only a SHA-256 hash is stored in
`meta/settings.promoCodes` (mirrored to `meta/codes`) because
settings is readable by signed-in players — use long random codes.
Redeems recorded per account (`redeemedCodes` + `apdRedeemedCodes`
mirror); global use cap aggregates across accounts on redeem
(client-only stack: simultaneous redeems can race a cap by a hair,
per-account lock is exact). No Firestore rules change needed
(panel-write settings under current rules).

**Unit animation:** towers wind up and STRIKE toward their target
(weapon-swing arc in aura color), projectiles fly tower→target with
impact burst on arrival, placement pop with squash, idle breathing,
enemies walk-bob with ground shadows, hurt flash, death soul burst.
Bigger sprites in battle/team/summon reveal/menu. No more
jump/slide-only animation (old class names kept as aliases).

**Ability VFX scenes (on the map, cut-in shrunk to corner tag):**
domain dome expands over the battlefield with slash storm inside
(Law ROOM, Reaper's Domain, Void, any DOMAIN-named ability — a
future Sukuna domain works automatically), Gear 5 giant fist drop,
Krampus sack falls/grabs/lifts, Aurora northern-lights collapse,
El Silbón whistle rings + darkness, Reaper soul storm / scythe
sweep / time-stop greyscale / chains / raise-dead / Final Judgment
dome+slashes+souls, meteor, inferno, lightning storm, blizzard,
poison splash, holy/sky beam, supernova, summoned blades,
shockwave, aura rings. Mapping in `abilityVfxFor` (hero/kind/type).
Caps: ≤2 scenes (1 in Performance Mode), particle cap by perf/
speed, ANIM toggle disables, farming speeds shrink durations.

**Login + loading posed key art:** shared night scene backdrop;
Gear 5 laughing (HAHA! + giant fist + cloud), Grim Reaper scythe
pose ("..." + souls), Krampus sack pose (gift sack + bells), Aurora
casting (sparkles + snow), El Silbón whistling (music notes) — all
grounded with shadows on the grass, no floating lineup. Loading
keeps season/update name, tips, striped bar/percent/phases,
tap-to-enter + skip. Login card integrated over the scene.

Preserved: accounts/units/data, TD gameplay/balance, Battle Pass
Season 2, Krampus 0.01%/2,500 pity, Admin Grim Reaper + staff
no-limits, chat/DMs, roles, bans, giveaways, titles, delete
accounts, recovery codes. Tests: `test/mainmenu.test.mjs`.

## 🏰 TD UI REDESIGN + PLAY HUB (v21, Dec 20, 2026)

Rizz sent a reference screenshot: "I want the td UI to look like this
and everything else to be separate like a play area raids special
stages cuz they are cramped you have scroll down I don't like the
drop down."

**Battle screen (reference layout):** full-screen map (landscape-
friendly, scales in portrait), green grass checkerboard, winding
dirt path (SVG), decorations (trees, pond, river, barn, tent,
targets) and a ⛩️ torii base. Per-map/mode themes: meadow, canyon,
Krampus snow, El Silbón night, Spiral Keep, arena, raid. Top HUD
boxes: ❤️ lives (+bar), 🪙 money, WAVE x/y, enemies left + spawn
timer, pause/menu icons, purple ×speed button top-right (tap to
cycle). Bottom bar: **PICK A TOWER / THEN CLICK THE GRASS** panel +
6 numbered tower slots (sprite + cost, EMPTY slots shown,
unaffordable dimmed, selected gold) + START WAVE / AUTO-PLACE /
FLEE controls. Tap slot → valid grass highlights, range circle +
ghost preview follow your finger → tap grass to place. Tap a placed
tower → popup (upgrade/sell/targeting/abilities). Ready abilities
float on the right rail. Speed choices, auto-wave/ability/next/
retry, ANIM toggle, damage meter/MVP, battle log, waves/rewards
moved into the 📋 stage menu — nothing crammed over the map.
Damage numbers, FX, cut-ins, boss bar, Krampus sack, Reaper Souls,
staff no-limits all kept. No balance/data changes.

**PLAY hub (separate screens):** Story nav tab is now **Play** with
big cards — 📖 Story, 🐲 Raids, 🎪 Special Stages (events, voyages,
campaigns, Krampus, El Silbón, staff Naruto stages), ♾️ Infinite,
🏆 Arena (+leaderboard), 🎯 Training — each opens its own screen
with a ← PLAY back button. Story screen no longer stacks
Infinite/Naruto/Dummy panels under the chapters; Raids and Arena
are split screens (were one long scroll). Events/Arena bottom-nav
tabs removed (10 tabs now, less crammed); old in-game links to
Events/Arena reroute into the matching Play screen.

Everything else preserved: accounts/units, Battle Pass S2, Krampus
0.01%/2,500, Admin Reaper, chat/DMs, roles, bans, giveaways,
titles, delete accounts, login fix. No Firestore rules change.
Deploy as `?v=27` (root index.html + README, assets app.js/app.css).

## 🗑️ DELETE ACCOUNTS (v20, Dec 19, 2026)

Rizz: "Also give me the option to delete accounts" (after the login
fix release).

**Staff delete (panel):** Owner deletes anyone except the Owner
(incl. Head Admins); Head Admin deletes Manager/Admin/players —
never Owner or peer Head Admins; Admin/Manager delete nobody.
Select the player in ALL PLAYERS → 🗑️ DELETE ACCOUNT → type their
username exactly to confirm (reason optional, logged). Wipes
profile/progress/units/chat, cancels open trades, reopens unclaimed
giveaway wins for a redraw, cleans chat reports/mutes, frees the
username, audit-logs it (`meta/deletedAccounts`, mirrored to
`meta/settings.deletedAccounts`). Tutorial has a delete step
(Head/Owner only).

**Self-delete:** Account settings → 🗑️ DELETE MY ACCOUNT →
password + type `DELETE`. Permanent, logged out after. Cancels own
open trades and deletes own DMs. **The Owner account can never be
deleted** by anyone, including the Owner (panel, self-delete and
Firestore rules all block it).

**Username reuse:** deleted names can be claimed fresh — unless
permabanned: banlist entries are never removed by deletion, so a
permabanned username/device still cannot re-register. Limited
serials (`meta/serials`) are never reused. Staff deletion bumps
the synthetic-email version (`meta/deletedNames`, public-read
names+versions only) so the name is reusable immediately even
though the orphan Firebase Auth login still holds the old email;
that orphan is detected on its next login attempt, shown the
account-gone screen, auto-deleted and signed out. Recovery codes
stop working (link cleared / claim gone / uid mismatch on reuse).

**Honest limits:** a client-only app cannot delete another user's
Firebase Auth account or read/delete their DMs (DM privacy holds —
staff-deleted players' DM docs remain orphaned for the other
participant; self-delete removes own DMs). Deletion first
tombstone-wipes the user doc, so the account is gone everywhere
even if the hard-delete writes are rules-blocked.

⚠️ **Firestore rules republish REQUIRED** for hard deletes
(user doc, username claim, DM docs), staff trade-cancel cleanup
and `meta/deletedNames` public-read. Until published: deletion
still tombstone-wipes + registry-logs (account gone, login
blocked), but username reuse/hard-delete finish only after the
v20 rules publish. Deploy as `?v=26` + publish rules.

## 🛟 LOGIN FIX + NEW LOGIN MENU (v19, Dec 19, 2026)

Rizz: admins got logged out / couldn't log in or create accounts,
error "insufficient permissions". Root cause: login/loadMe awaited
an OPTIONAL save (daily bonus, Grim Reaper grant, migration heal);
when Firestore rejected it (rules republish in flight / quota), the
whole login threw and the UI dropped back to the login screen.
Fix: optional saves are non-fatal everywhere (login, register,
recovery, loadMe/getGame, leaderboard) — session continues, friendly
warning shown, save retries next login. Works under v17 AND v18
rules; no rules change needed for this fix (still publish v18 rules
for ban/giveaway/Manager writes + private DMs).
New login menu: Log In / Create Account / 🔑 Forgot tabs, show/hide
password, confirm password, plain-word errors, session-retry banner
("you were NOT logged out or banned"). TD is up; every update
(TD, chat/DMs, Head Admin, Manager, ban, forgot password, giveaways,
titles, Battle Pass, Krampus, Reaper) verified present.

## 🚫 BAN SYSTEM + 🔑 FORGOT PASSWORD + 🎁 GIVEAWAYS/MANAGER/TITLES (v18, Dec 19, 2026)

Rizz: "When you get banned make sure u can set the time and say why
they was banned and they can't do anything and add permanently bans
where they can't make an account anymore" + admin tutorial +
draggable/minimizable panel + "add forgot password" + giveaways with
one-button maxed stacked accounts, Managers, custom admin titles with
image + color.

**Roles:** Player < Admin < **Manager** < Head Admin < Owner. Owner
never bannable/demotable; no peer moderation. Admin/Manager ban
players only; Head Admin also bans Managers/Admins and creates
Managers/Admins; only Owner creates Head Admins. Manager =
giveaways/events/chat-mod specialist with panel access, capped
grants (like Admin), NO Reaper/MC/MV admin units (Admin+ only).

**Bans:** staff pick duration (1h/1d/3d/7d/30d/custom/PERMANENT) +
required reason (+ optional note) from the panel or a chat message.
Banned = ban screen only (reason, time remaining/permanent, banned
by); every API action rejects banned accounts; temp bans auto-lift
on login; ban history in player detail; mute stays separate.
Permanent bans blocklist username/synthetic email/device id/browser
fingerprint (`meta/banlist`, mirrored to `meta/settings.banlist`);
registration checks all four. Honest limit: a new device/browser can
evade (no IP access on GitHub Pages/Firebase client) — staff re-ban;
existing alts on a banned device are flagged ⚠️ POSSIBLE ALT in the
panel, not auto-banned (shared devices). Unban lifts everything.

**Panel:** draggable (touch+mouse, stays on screen) + minimizable to
a floating button, position/state remembered per account/device.
First-time staff get a role-aware tutorial (permissions, grants,
ban/mute, chat mod, giveaways, titles, staff rules), reopenable via
❓ PANEL TUTORIAL.

**Forgot password:** synthetic emails have no inbox, so each account
gets a **recovery code** at sign-up (shown once — save it); existing
accounts generate/regenerate in Account settings with their current
password. The code is the password of a secondary Firebase Auth
account linked via `recoveryUid` — Firebase verifies it server-side;
no code/hash/password is stored in Firestore. Login screen 🔑 Forgot
password = username + code → full session, then rotate to a fresh
code. Owner/Head Admin can issue a one-time reset code from the panel
(logged; single-use, must rotate after use). Wrong codes fail like
wrong passwords (Firebase throttling + client lockout after 5).
Banned accounts stay banned. Limit, honestly: the original main
password is not changed (impossible client-only without a backend) —
recovery login replaces it; regenerating kills the old code.

**Giveaways:** Manager/Head Admin/Owner create in the panel (title,
prize: currency / unit / 👑 maxed stacked account, duration). Players
enter in Events (one entry/account); draw is uniform random with
shared-device alt entries dropped, winner announced in chat + mail
(best-effort) and logged in the giveaway audit log; winner claims in
Events. **Stacked settings** (panel, editable): coins/gems/tickets/
trait tokens, unit level/stars, all-units toggle, gear count, battle
pass premium, speed unlock. 👑 ONE-BUTTON creates a maxed stacked
account and shows username/password once. Firebase client constraint:
creating an account signs you into it, so creator/winner lands signed
in as the stacked account (original account untouched; log back in
after saving credentials). Stacked accounts are player accounts — no
staff MC/MV/Reaper units.

**Custom titles:** staff title text + color + optional gradient +
image (gallery upload, downscaled) or emoji, with presets; shown in
chat, leaderboard, profiles and the panel. Owner sets anyone's, Head
Admin sets Manager/Admin/player titles, staff set their own.
Reserved: only Owner carries an OWNER title (HEAD ADMIN/MANAGER/ADMIN
likewise rank-locked).

**⚠️ Firestore rules republish REQUIRED** for full v18 enforcement
(ban fields on user docs, `meta/banlist`, `meta/giveaways`, Manager
role, recovery-session writes, staff own-title writes, expiry-aware
ban checks, username blocklist at rules level). Until republished,
client fallbacks keep bans/giveaways working via `meta/settings`
mirrors, but some Admin/Manager writes may be rules-blocked with an
in-game message. Publish the latest `firestore.rules` once (covers
v17 + v18).

## 🏰 TOWER DEFENSE REWORK + 💬 CHAT + 👑 HEAD ADMIN (v17, Dec 19, 2026)

Rizz: "Rework everything… tower defense type game… Full trash game
but keep the accounts and units… keep the battle pass and krampus
event… And admin reaper" + "Add a global chat private messages and
a place to see all player always for owner make it so I can do head
admins with better permissions" + "Remove limtes for admins too".

**Preserved (no wipe):** all accounts, units, levels, stars,
evolutions, gear, traits, currencies, shards, serials/shiny, pity
counters; Battle Pass Season 2 (progress/premium/Aurora tier 100,
TD kills pay kill XP, capped 300 XP/map); Krampus Christmas event
(0.01% / 2,500 pity, Candy Canes, SACK deletes one enemy per map);
Admin Grim Reaper (ADMIN rarity, maxed, Death Gear, quiet, Souls,
7 abilities, staff ~100M hits, regulars <10M); role gating
(regulars: Luffy/One Piece + Aurora/Krampus/El Silbón; staff:
MC/MV/Reaper), trading, summoning, wiki, mail, settings, modern UI,
loading screen, perf rules. El Silbón vs 15 Nightmares = 15 TD stages.

**New core — tower defense** (`src/td.ts` pure engine, `src/Battle.tsx` UI):
- 4 maps (Serpent Road, Zigzag Canyon, Spiral Keep, Crossroads),
  10x7 grid, enemies walk the path to your base. 20 lives, $800 start.
- Waves: story/event/infinite/naruto 15, raid 15, arena 12,
  MC-event 12, dummy 1 (training map). Mini-bosses waves 5/10,
  template boss headlines the finale. Enemy kinds: normal, fast,
  tank (leaks 2), flying (anti-air towers only), shielded (DoT burns
  through), healer, splitter, regen, boss (leaks 10, boss mechanics:
  heal/shield/drain/summon/stun/silence towers).
- Place your team as towers: cost by rarity (Common $100 … MC/MV
  $2,200, ADMIN $2,500), per-unit placement limits (Common x4 …
  Ultra+ x1), max 12 towers. In-battle upgrades Lv1-5 (x1/1.6/2.5/
  3.8/5.5 DMG), sell 70% refund, targeting First/Last/Strong/Weak/
  Close, range circles, role-based range/speed/AoE/anti-air/support
  (buffs + money/lives), passives/types with real effects (DoT,
  Frost slow, stun DR, Death Mark, whistle phases…), abilities with
  charge + cut-ins, tap-target abilities.
- Controls: start/call wave early (+$ bonus), 🤖 AUTO-PLACE,
  auto-wave, auto-ability, pause, speed 1/2/3/5/10x, ANIM toggle,
  wave preview, enemy inspect, damage meter/MVP, battle log,
  first-time ❓ HELP tutorial. Arena = defend vs rival team waves
  (rating/rewards API unchanged). Old auto-battle trashed.
- **👑 STAFF: NO LIMITS** (Admin/Head Admin/Owner): free placement
  and upgrades (past Lv5, scaling continues), no tower/per-unit
  caps, no ability cooldowns, Krampus sack unlimited, Souls not
  spent. Grid/path/occupied cells still apply; auto-place caps at
  24 towers for phone perf (manual placement uncapped). Regular
  players keep normal limits. HUD shows 💵 ∞ + the staff banner.

**💬 Global chat + ✉️ DMs** (Chat tab, `src/Chat.tsx`):
- Global: username + OWNER/HEAD ADMIN/ADMIN tag, emote flair,
  timestamps, 240-char cap, basic profanity filter, rate limit
  (1 msg/2s, 10/min), report (staff see reports), staff delete +
  mute (permission matrix), unread badge on the tab.
- DMs: inbox/conversations, unread counts, block player (both
  directions enforced), staff/Owner CANNOT read others' DMs in the
  API (only reported text is visible to staff).
- Storage within existing collections: global chat rides on each
  sender's user doc (`apdChat` outbox, capped) aggregated on read;
  moderation (deleted ids/mutes/reports) in `meta/settings.chatMod`.
  DMs try the dedicated participant-only `dms` collection first and
  fall back to the sender's user doc (`apdDms`) if rules deny it.

**👑 Head Admin + Owner all-players panel — permission matrix:**
Player < Admin < Head Admin < Owner. Owner is NEVER bannable/
demotable by anyone; nobody moderates peers or above.
| Action | Admin | Head Admin | Owner |
|---|---|---|---|
| Ban/mute | players | players + Admins | anyone but Owner |
| Promote/demote | — | player <-> Admin | + create/remove Head Admins |
| Player list | ✅ | ✅ | ✅ (ALL players, search/sort) |
| Player detail (units/progress) | — | ✅ | ✅ |
| Grant coins/gems/units | capped 100k/5k/50 | capped 5M/250k/2500 | unlimited |
| Force shiny | — | ✅ | ✅ |
| Create events | — | ✅ | ✅ |
| Reset progress | — | — | ✅ |
| Chat delete/mute/reports | ✅ | ✅ | ✅ |
| Staff units (Reaper/MC/MV) | ✅ | ✅ | ✅ |
Passwords are hashed by Firebase Auth and NEVER visible to anyone.
All-players panel: online-ish (last seen <5 min), power, stage,
units count, search + sort (power/stage/last seen/name), detail
view, grant/unban/reset/promote/demote/mute.

**⚠️ Firestore rules:** `firestore.rules` in the site folder is
UPDATED for v17 (Head Admin role + administering Admins/players,
staff meta writes incl. chat moderation, participant-only `dms`
collection). It must be **published in the Firebase console**
(Firestore → Rules → paste → Publish) before/with the ?v=23 deploy
for Head Admin powers and true DM privacy. Until then: global chat
works (user-doc design), DMs work via fallback but are NOT truly
private (signed-in users can read user docs under old rules), and
Head Admin role/promotions/grants/bans are blocked by rules with a
clear in-game error. The game code does not deploy rules itself.

Tests: `test/td.test.mjs` (engine/balance/staff-no-limits/preserved
systems) + `test/chat.test.mjs` (matrix/chat/DM privacy/owner panel)
plus all existing suites; `tsc --noEmit` clean; `bun build.mjs`.

## 🌑 EL SILBÓN VS 15 NIGHTMARES — custom event (v16, Dec 19, 2026)

Rizz: "custom event like the meme of el silbon vs 15 nigtmares" —
boss event, earn El Silbón as a unit. **Live for everyone** (regular
players included), first card in the Events tab. Dark night-plains
theme, whistle motif: **🎵 if the whistle sounds FAR, he's CLOSE.**

- **15 Nightmare nodes in order** (map + N1–N15 chips): El Duende,
  La Llorona, El Sombrerón, La Siguanaba, El Cadejo Negro, La Tunda,
  El Chupacabra, La Patasola, El Mohán, La Madremonte, La Sayona,
  El Familiar, La Muerte, The Whistle Hounds, then the finale.
  Each has its own mechanic (resist/weak/regen/reflect/enrage) AND
  its own boss ability (AoE/stun/heal/shield/drain/summon).
  Scaling raw power 20K → 7.84M (finale boss ≈677K HP / 21K ATK —
  beatable by a strong regular Gear 5/Aurora/Krampus team; staff
  units melt it, as intended).
- **Finale: EL SILBÓN, THE WHISTLING MAN** — tall thin sprite with
  hat + sack of bones. **Whistle phases** swap every 5 ticks:
  FAR whistle = he's CLOSE (team SILENCED — no ability charge gain,
  heroes deal −25% to him, he hits +20% fear aura); CLOSE whistle =
  he's far (SAFE window: +50% damage to him, he hits −30%).
  BONE SACK SLAM AoE every 8 ticks; under 30% HP he ENRAGES (+40%).
  Phase banner on his fighter card + log lines.
- **Earn EL SILBÓN** (??? rarity, Void, Mage, power 11,500 /
  HP 40,000 / ATK 9,600 — Aurora/Krampus tier, below Gear 5,
  maxed best hit ≈1.62M, inside the <10M cap): **guaranteed on
  finale first-clear**. Never summonable, never tradeable.
  WHISTLE OF DEATH (AoE + stun/silence + fear −25% enemy damage),
  passive Inverted Whistle (enemies −18% damage, 20% stun on hit).
  Evolves to EL SILBÓN: THE BONE COLLECTOR (60 shards + cores).
- **Shards bank before you own him**: every node first-clear +5
  (finale +20), replay +2 (finale +5), plus a shard drop roll on
  every win (25% +5, pity 6). Bank folds into the unit at grant.
  Full first-clear run ≈ 90 fixed shards + drops + 6,000 🦴 Bones —
  enough to evolve right after the finale. 5 stars (300 shards
  total) ≈ 30–45 finale replays (260 Bones + 5 shards + drops each).
- **Event shop** (🦴 Bones): 10 El Silbón shards / 500, 5 trait
  tokens / 300, plus the generic shop (tickets/gems/coins/gear/
  stones/cores). Event quests (5/15 nodes, 25 wins). Battle Pass
  kill XP counts here like everywhere.
- Implementation: reuses the MC-event map pipeline (`MC_EVENT_MAPS.
  elsilbon`, mode `mcevent`) with regular-player access explicitly
  allowed (not in `STAFF_ONLY_EVENT_IDS`; `completeBattle` blanket
  mcevent block exempts it), `silbonShardBank` state, node
  `bossAbility`/`whistle` fields, Battle whistle helpers
  (`whistlePhaseForTick` etc.). Update log v16; loading tip added.
  Battle Pass Season 2 + Krampus 0.01%/2,500 untouched.
  Tests: `bun test/silbon.test.mjs` (38 checks).

## Latest update — 🎟️ BATTLE PASS (v15, Dec 19, 2026)

- **Battle Pass per update/season** (new **Pass** tab, 11 tabs total):
  data-driven `BATTLE_PASSES` catalog in `src/catalog.ts` — each new
  update adds a pass with a **different tier-100 unit**; the current
  pass is the latest started one, old progress/units stay owned,
  new pass starts at tier 1.
- **Current pass: 🎟️ SEASON 2 · KRAMPUS CHRISTMAS PASS**,
  Dec 19, 2026 00:00 ET → Jan 18, 2027 00:00 ET, then 7 grace days
  to claim; after that unclaimed unlocked rewards auto-claim on
  login with a mail summary (idempotent).
- **XP from killing enemies** (main source): 20 XP/kill, boss kill
  100 XP total, counted server-side in `completeBattle` with caps
  (max 12 kills / 3 boss kills / 300 XP per battle). Quests +25 XP,
  daily login calendar +50 XP. Sweep and test dummy give no pass XP.
  Losses still pay for kills achieved.
- **100 tiers**: tier 1→2 costs 100 XP, +2 XP per tier (99→100 =
  296), total **19,602 XP ≈ 140 average battles ≈ 800 kills**
  (boss bonus included) — reachable by active play in the season.
- **Rewards every tier** on free + premium tracks (coins, gems,
  tickets, trait tokens, Candy Canes, gear, Aurora shards);
  milestones at 10/25/50/75. Free shard total 100, premium 310
  (combined 410 — enough to evolve + 5-star). Shards/shiny claimed
  before owning the unit are banked and applied on grant.
- **Tier 100 = ❄️ AURORA, Queen of the Northern Lights** (Ultra,
  Frost, God Mage) on the **FREE** track — F2P always gets her.
  Stronger than Krampus, below Gear 5 Luffy, inside the balance
  curve (<10M best hit). AURORA COLLAPSE stun AoE + Aurora Veil
  passive (30% stun on hit). Evolves to AURORA, ETERNAL WINTER
  QUEEN. Never summonable, never tradeable (wiki: Battle Pass
  tier 100). Duplicate grant = +60 shards.
- **Premium Pass: 3,000 in-game gems** (no real money), retroactive
  claims; premium tier 100 = ✨ shiny Aurora + 160 shards + loot.
- Claim single / claim all, nav badge shows claimable count,
  anti-double-claim server-side, progress persists per account.
- **🎄 Krampus rates changed (Rizz: "he's that good")**:
  **0.01% per pull** (`KRAMPUS_RATE = 0.0001`), **pity guaranteed
  by pull 2,500** (`KRAMPUS_PITY = 2500`). Existing pity counters
  are preserved (normalize clamp uses the new max). UI, rates
  viewer and wiki all show 0.01% / 2,500.
- Tests: `bun test/battlepass.test.mjs` (46 checks: curve/caps,
  claims, premium, banking, tier-100 grant, Aurora balance/gating,
  rollover, expiry settlement, Krampus rates/pity preservation).

## Previous update — ⚡ PERFORMANCE UPDATE (v11, Dec 2026)

- **Less lag on phones**: removed the expensive glass `backdrop-filter`
  blur from every panel/card/badge (the #1 mobile lag cause — it now
  lives only on the top HUD + bottom nav), dropped fixed background
  attachment, per-card blur filters and full-screen modal blur.
- **No more whole-tab re-renders**: countdown timers tick inside their
  own tiny label components instead of re-drawing the Summon/Events
  tabs every second; animations pause when the tab is hidden.
- **Capped lists**: heroes/collection/wiki (48), gear (40), quests
  (30), leaderboard (30) and arena rivals (15) render a first page
  with SHOW MORE; offscreen cards use `content-visibility`.
- **Battle lighter**: fighter views no longer remount every tick
  (component hoisted), FX/damage-number counts capped.
- **⚡ Performance Mode** (Account → Settings): no blur, snow or idle
  animations, lighter battle FX. Auto-enables on struggling phones
  (low memory/cores, reduced-motion, or slow load frames).
- Loading screen kept (snow 36→18 flakes), Firebase scripts deferred
  with preconnect. Same modern look, no gameplay changes.

## Previous update — 🚀 MEGA QoL UPDATE (v10, Dec 2026)

- **Fortnite-style loading screen**: full-screen Season 2 key art
  (Luffy Gear 5 / Krampus / Joe Bart lineup), gradient sky, falling
  snow, striped loading bar with %, rotating tips, tap-to-enter +
  skip. Never blocks login.
- **Favorites ⭐ / wishlist 💖 / gear locks 🔒**: favorited units and
  locked gear can't be traded; locked gear can't be sold. Recent
  summons row, bulk sell junk (equipped/locked/Secret/MC protected),
  max-level / auto-equip / star-up / unequip whole team.
- **Mail 📬 + daily login calendar 📅** (7-day loop, streaks),
  badges 🏅, account stats + collection %, profile flair (showcase
  unit, emote, accent themes), copy username/profile, help center +
  getting-started checklist.
- **Search/filter/sort everywhere**: heroes (owned/missing/fav/wish/
  recent/team), gear, shop (affordable/owned/compare), quests
  (pin to HUD, claimable-first), events, stages, leaderboard,
  trade history. Empty states with clear-filter actions.
- **Battle QoL**: pause/resume, battle timer + enemies/HP left,
  team damage meter + MVP, tap any fighter to inspect, battle log
  history, damage-numbers + reduced-motion settings.
- **Settings/accessibility**: text size, high contrast, reduced
  motion, compact cards, SFX blips, pity-bar toggle. Toast queue,
  nav badges (mail/quest ready), daily-reset countdowns.
- No balance/economy changes beyond small calendar/mail gifts;
  role gating (Admin/Owner-only MC/MV content) unchanged.

## Previous update — 🌌 MODERN UI REWORK (Dec 2026)

- **Everything modern**: deep navy/charcoal theme, glass panels
  (translucency + blur), neon gold/cyan/purple accents, rounded
  16–20px corners and soft shadows across EVERY screen — login,
  Story, Summon, Shop, Quests, Events, Arena, Trade, Team, Wiki,
  Account, modals and toasts.
- Pixel font kept for the logo/headings/numbers; clean modern sans
  for body, labels and buttons. Glass top HUD with currency pills,
  floating glass bottom nav with glowing gold active tab, modern
  battle HUD/boss bar/damage numbers (attack animations + ability
  cut-ins unchanged), modern unit cards with rarity glow.
- Mobile-first: fits 360px, 44px+ tap targets, safe areas, reduced
  motion respected. **No gameplay/data changes** — same accounts,
  units and progress.

## Previous update — ✨ UI REVAMP + BATTLE ANIMATIONS (Dec 2026)

- Same pixel style/feel, cleaner and a little more modern: floating
  pill bottom nav (10 tabs, active-tab highlight, safe-area padding),
  event cards with LIVE / 🔒 DEC 19 / ⏳ ENDING SOON chips, featured
  art panels and progress bars, rarity-glow unit cards.
- Battle HUD revamp: gradient HP bars with shield stripes + low-HP
  gold, big boss HP bar, cooldown shading + charge bars on
  skill/ability buttons, cleaner arena/log.
- **Attack animations**: units dash at targets with type FX (fire
  burst, lightning, bleed slash, poison splash, frost shards, holy
  beam, void/cosmic blast), target flash/shake, popping damage
  numbers; enemies animate too.
- **Ability cut-ins**: dramatic sprite slide-in + ability banner +
  aura flash; MC/MV/Limited abilities get the big version.
  Animations scale with battle speed (basic FX calm above 4x) and
  can be toggled with 🎬 ANIM in battle. No gameplay changes.

## Previous update — 🧹 MC/MV CLEANUP: LUFFY STAYS! (Dec 2026)

- There was too much stuff, so for **regular players** all MC units
  except **Luffy** and all MV units are removed: Naruto, Simon,
  Goblin Slayer, Lloyd, Lord Garmadon, The Anti-Spiral and Goblin
  Lord, plus their event maps/campaigns, are now **Admin/Owner
  exclusive**.
- The **One Piece update stays fully** for everyone: Luffy (Common →
  Gear 5 MC), Straw Hat Mythics, Grand Line Voyage, MC traits,
  family and familiar.
- **Admins and the Owner keep everything**, exactly as before.
- Nothing is deleted: a regular player's MC/MV units, shards and
  progress are preserved underneath and come back if they're
  promoted to Admin. Teams containing removed units heal on login.
- MC/MV **gear** in the Gem Shop stays purchasable for everyone
  (gear isn't units). Christmas/Krampus (Dec 19), the Joe Bart
  banner end (Dec 19, 6:25 PM ET), max level 1000 and the Gem Shop
  are unchanged.

## Previous update — ⬆️ MAX LEVEL 1000 + 💎 GEM SHOP (Dec 2026)

- **Max unit level is now 1000** for every unit; stats keep scaling
  the whole way.
- **🚀 MAX LEVEL button** in unit detail: one tap levels a unit
  straight to Lv1000 if you have enough coins (total cost on the
  button). Not enough? It levels as far as your coins reach and
  shows the full price. Level cost is 500 × current level, so
  Lv1 → Lv1000 = 249,750,000 coins total.
- **💎 GEM SHOP** (Shop tab): spend gems on exact-stat gear
  (Rare 250💎 → Mythic 8,000💎), plus the rarest gears in the game:
  **🤫 Secret gear (50,000💎)** and **👑 MC gear (150,000💎)** with
  Secret/MC set bonuses — shop only, never dropped.
- **⬆️ Gear upgrading**: upgrade any piece to **+10** (gems + coins,
  guaranteed, +10% stats per level) in the Shop tab.

## Previous update — 🌀👿 THE BIGGEST UPDATE EVER: MC vs MV! (Dec 2026)

- **🌀 SIMON THE DIGGER — NEW MC!** Obtained in the **SPIRAL GALAXY
  VOYAGE** event (never summonable): pilot planet to planet, beat
  planet bosses for Spiral Energy, Simon shards, Dai-Gurren family
  bonds and his OWN custom evo items at hard rates with pity
  (Core Drill Shard 25%, Spiral Core 15%, Galaxy Core 8%, Tengen
  Toppa Core 4%). Forms: Base → Lagann → Gurren Lagann →
  Arc-Gurren Lagann → **TENGEN TOPPA GURREN LAGANN (MC)** with
  **Spiral Power** stacking in battle (+4% damage/stack, max +80%).
  Own MC trait pool, Team Dai-Gurren family, 🐷 BOOTA familiar from
  the final planet.
- **🪤 GOBLIN SLAYER — SUPPORT MC!** Obtained in the **GOBLIN NEST
  CAMPAIGN** (never summonable): clear caves/villages for Guild
  Coins, shards, party bonds and his custom evo items (Trap Kit
  25%, Silver Rank Badge 15%, Goblin Lord Heart 8%, Doom Core 4%,
  all pity). Forms: Rookie → Goblin Slayer → Silver Rank →
  Nightmare of Goblins → **DOOM SLAYER (MC)**. Not the strongest
  DPS — the best helper: stun traps that work on bosses (with
  diminishing returns), poison/fire traps, healing, buffs, cleanse,
  shields and revive. Own MC trait pool, party family,
  🕊️ PRIESTESS SPIRIT familiar.
- **🥷 LLOYD, THE GREEN NINJA — NEW MC!** Obtained in the
  **NINJAGO REALM VOYAGE** event (never summonable): voyage realm
  to realm (Ninjago City → Source Dragon Temple) for Elemental
  Essence, Lloyd shards, Ninja Team family bonds and his OWN custom
  evo items at hard rates with pity (Jade Dragon Shard 25%, Golden
  Power Core 15%, Elemental Crystal 8%, Dragon Form Core 4%).
  Forms: Young Lloyd → Green Ninja → Golden Ninja → Elemental
  Master → **ULTIMATE SPINJITZU MASTER (Dragon Form, MC)**.
  Balanced elemental MC — Spinjitzu tornado AoE + elemental
  combos. Own MC trait pool, Ninja Team family (Kai/Jay/Cole/Zane/
  Nya/Wu/Misako/Pixal), 🐉 ELEMENTAL DRAGON familiar from the
  final realm. New **Elemental gear set** too.
- **👿 NEW RARITY: MV — MAIN VILLAIN!** The opposite of MC: top-tier
  OP villains with a black/red/purple 👿 MV badge, their OWN
  exclusive MV trait pools (never on MC/normal units, MC traits
  never on MVs), **LEGIONS** instead of families (villain crew
  bonds, stronger than gear), **DARK FAMILIARS**, form switching,
  and their OWN custom evo items from their OWN villain campaigns
  at hard rates with pity (25%/15%/8%/4%, pity 8/12/20/30 —
  unbuyable, untradeable). MVs are **never summonable** — earn
  them in their campaigns (node 1 grants the villain, final node
  grants the dark familiar, once per account):
  - **👿 LORD GARMADON** (Lloyd's opposite) — **GARMADON'S
    CONQUEST** campaign (Underworld Gate → Oni Emperor's Throne).
    Forms: Lord Garmadon → Dark Lord → Mega Weapon → Oni
    Garmadon → **ONI EMPEROR (MV)**. **Corruption** stacks: enemies
    take +3% damage and deal -2% per stack (max 10, then stunned).
    Garmadon Legion (Skulkin/Serpentine/Stone Army/Nindroids/
    Overlord/Oni Warband...), 🐲 OVERLORD DRAGON dark familiar.
  - **👿 THE ANTI-SPIRAL** (Simon's opposite) — **ANTI-SPIRAL
    DESPAIR** campaign (Despair Gate → Anti-Spiral Throne). Forms:
    Messenger → Spiral Nemesis → Galaxy Despair → Absolute
    Despair → **ANTI-SPIRAL KING (MV)**. **Despair** stacks: enemy
    attack -3% and charge drained per stack. Anti-Spiral Legion,
    🌀 DESPAIR SPIRAL dark familiar.
  - **👿 GOBLIN LORD** (Goblin Slayer's opposite) — **GOBLIN
    EMPIRE** campaign (Nest Throne → Goblin God Throne). Forms:
    Goblin Lord → Hobgoblin King → Goblin Paladin → Demon Lord →
    **GOBLIN GOD (MV)**. **Horde** strikes: minions hit with him,
    poison enemies and heal him. Goblin Legion, 👹 HOBGOBLIN
    BRUTE dark familiar.
  - New **Villain gear set** (+damage, lifesteal, boss damage),
    MV achievements/quests (collect all 3 MVs, clear villain
    campaign nodes). Simon stays the strongest raw unit overall;
    the villains are right behind him with nastier debuffs.
- **📖 Chapters 9–12** (Stages 41–60): Spiral Frontier, Goblin
  Wastes, Galaxy Core, Doom Throne — new mechanics, bosses,
  dialogue, quests, Cosmic/God Core pity farming.
- **🐲 New raid bosses**: ANTI-SPIRAL and GOBLIN LORD, unique
  models/abilities. **New gear sets**: Spiral + Goblin + Elemental.
- **📜 Weekly quests**, more daily/achievement/event quests,
  **🏅 Infinite Mode floor milestones** (10/25/50/75/100).
- **⚙️ QoL**: claim-all quests, auto-equip best gear, team presets
  (5 slots), hero/wiki search+filter+sort, stage sweep x1/x5 for
  cleared stages, settings toggles (skip summon animation, fast
  summon results, sell confirmation), pity counters shown on
  banners/chapters/event nodes. Update log v5.

## Previous update — 🪐 Joe Bart is leaving (Dec 2026)

- **⏳ JOE BART LEAVES IN 2 DAYS**: the JUPITER 2011 banner + event
  END **December 19, 2026 at 6:25 PM (ET)** and close automatically
  by date check — a live countdown shows on the banner and in Events
  ("⏳ ENDS IN Xd Xh Xm — Joe Bart leaves Dec 19!"). After that he can
  never be summoned again and his event stages/shop close (shown as
  ENDED). Players KEEP every owned Joe Bart — serials, ✨SHINY
  copies, banked shards and traits stay forever, and STAR UP / EVOLVE
  with banked shards keeps working. Wiki/banner rates reflect the
  ended status automatically. Update log bumped to v4 so everyone
  sees the warning on login.

## Previous update — 🎄 Christmas + 🍥 Naruto (Dec 2026)

- **📜 Update log** popup on login shows what's new each update
  (once per account; reopen in Account → What's New).
- **♾️ Infinite mode** (Story tab): endless floors, boss HP scaling
  into the billions, scaling rewards, best floor saved + leaderboard.
- **💪 Stages buffed** much harder (early stages stay newbie-friendly).
- **🎄 Krampus Christmas event**: visible with countdown, unlocks
  **Dec 19, 2026 (ET)**. KRAMPUS is rarity ??? + LIMITED — bells
  stun, SACK ability instantly deletes one enemy once per stage.
  Summon with Candy Canes from Christmas Infinite Mode; shiny 1/100.
- **🐲 Raid bosses reworked**: way more HP/damage, unique model and
  own ability per boss.
- **🎯 Test dummy** (Story tab): huge/custom HP, live damage + DPS,
  no rewards.
- **🍥 Naruto, new MC**: DROP from his own stage, never summonable.
  Base → Sage → KCM → Six Paths → Baryon Mode (MC), form switching,
  own MC traits, Team 7 family, Kurama familiar, and his OWN custom
  evo items from his OWN stages at hard drop rates (with pity).
- **📖 Wiki tab**: where to get every unit + make/save your own
  S/A/B/C/D tier list.
- Earlier: One Piece update (Luffy Common → Gear 5 MC, MC traits/
  families, Straw Hat Mythics, Grand Line Voyage sailing mode,
  Sunny Spirit familiar, Chapters 7–8, banner UNITS/RATES viewer).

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

## One Piece update (Dec 17, 2026)

- **Luffy** summons as a **Common** (standard banner featured) and
  evolves Base → Gear 2 → Boundman → Snakeman → **Gear 5**. At Gear 5
  his rarity becomes **MC (Main Character)** — new top rarity above
  Limited, strongest unit in the game (above maxed Joe Bart). Forms
  can be switched anytime in his unit detail; each form has different
  stats, type, passive, ability and sprite. Duplicate Luffys bank
  +20 shards (never auto-eaten) for form evolutions / manual star-up.
- **MC trait pool (permanent MC rule):** MC units reroll only MC
  traits (Rubberized, Straw Hat Will, Conqueror's Will, Joy Boy,
  Sun God, Drums of Liberation); normal traits never land on MC
  units and MC traits never land on non-MC units. Auto-reroll tiers
  follow the unit's pool.
- **MC Families (permanent MC rule):** MC units assign up to 4 family
  bond members (Luffy = Straw Hats: Zoro, Sanji, Nami, Chopper,
  Robin, Brook, Franky, Jinbe) for boosts bigger than gear, stacking
  with gear/trait/form, plus 2/4-member synergy. Bonds drop from
  GRAND LINE VOYAGE Stage 4/5, its event shop (400 Berries), One
  Piece Mythic duplicate summons, or 300 gems in Luffy's detail.
- **Zoro, Sanji, Nami, Chopper, Law, Ace** added as Mythics.
  New **GRAND LINE VOYAGE** event (featured Zoro, Berries).
- No Firestore rules change; existing accounts/serials/trades keep
  working. Form/family/trait progress round-trips through the
  legacy mirror (`apd.evoStage/form/family`, `inventory.family_*`).


## Patch notes — Dec 17 (link only)

- **📋 Banner Units / Rates**: every summon banner now has a
  UNITS / RATES button listing every possible unit grouped by rarity
  with exact rates, featured rate-up, Luffy Common→MC note and Joe
  Bart Limited serial/shiny/pity notes. Generated from the real
  summon pools.
- **🏴‍☠️ GRAND LINE VOYAGE sailing mode**: prominent at the top of the
  Events tab. Sail your ship ⛵ across a sea map of 8 islands
  (Foosha → Shells Town → Baratie → Arlong Park → Alabasta → Enies
  Lobby → Marineford → Laugh Tale), beat each island boss for
  Berries, Luffy shards, Luffy evo items (Storm/Earth Stones, Cosmic
  + God Cores), Straw Hat Family Bonds and limited loot. Islands
  unlock in order; replays give smaller rewards.
- **🦁 MC FAMILIAR — SUNNY SPIRIT**: clearing the final island
  (Laugh Tale) grants the MC Familiar once per account. It sails
  with Luffy forever: +75% DMG, +50% HP, +15% crit/speed, +25% boss
  damage, stacking with trait/family/gear/form. Shown in Luffy's
  unit detail.
- **New story chapters**: Chapter 7 Grand Line Sea (Stages 31-35,
  Cosmic Core farm) and Chapter 8 God Core Sanctum (Stages 36-40,
  God Core farm), with new mechanics, dialogue and quests.
- **New raid bosses**: SEA EMPEROR (Haki: Physical halved, Bleed/
  Cosmic up; God Core 20%) and SUN GOD GUARDIAN (Cosmic/Holy only,
  regen + enrage; God Core 30%, Cosmic Core x2 guaranteed).
- **🎯 Rare-drop pity**: Chapter 7 completions guarantee a Cosmic
  Core within 10, Chapter 8 guarantee a God Core within 10, raid
  rare drops guarantee within 8 wins. Counters show in the chapter
  panel, stage menu, raid cards and victory screen; natural drops
  reset pity. Evo-item source lists include all new sources + pity.
- Grand Line Voyage visibility: builtin events always render first
  and custom events can no longer shadow a builtin event id.

## Update v12 — ☠️ GRIM REAPER (ADMIN rarity)

Admin/Owner-exclusive unit, auto-granted to staff accounts on login.
Seven abilities, Souls mechanic, Death Mark, Fear Aura, tap-to-target.
Regular players: nothing changes. He is quiet. ...

## ⚖️ Balance Update (Dec 19, 2026, ?v=19, GAME_VERSION 13)
Smaller numbers, same power: maxed Gear 5 ATK 221M → ~171K, Bajrang
Gun ~169M+ → ~2.44M vs boss; stage 60 boss HP 1.28B → ~3.75M;
infinite floor 62 boss HP 10.4B → ~12.8M. No maxed hit reaches 10M.
Grim Reaper ships COMPLETE for Admin/Owner (Lv1000, 5★, DEATH
INCARNATE, FINAL SILENCE, exclusive Death Gear set +10 equipped).
Detail in ../anime-pixel-dungeon-site-src/README.md.

## 👑 Staff Units Unleashed (Dec 19, 2026, ?v=20, GAME_VERSION 14)
Admin/Owner-exclusive units (Grim Reaper + staff MC/MV) are exempt
from the balance curve: maxed best abilities land ~56M–115M
(Reaper Final Judgment ~115.0M, Simon ~88.1M). Regular units
unchanged (Gear 5 ~2.44M, cap <10M) and will power-creep up in
future updates. Arena: regular players never face staff teams
(filtered server + client). Detail in
../anime-pixel-dungeon-site-src/README.md.

- v38 expanded: reward-claim timeout root-caused (huge full save payload + retry ladder >15s; retry could double-grant). Fixed: lean minimal save for big payloads, fast loadMe on completeBattle, idempotent claimId (lastClaims), local-first pending claim in localStorage + 3x auto-retry + resume on login. Atlas q47→q75 split 2 files, preloaded. Polish: menu names wrap, pill alignment, rewards models.
