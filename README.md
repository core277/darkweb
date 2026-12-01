# Dark Web

A live chat + voice-call server, launched from an iPad Safari **bookmark** instead of typing a URL —
inspired by the "bookmarklet loads a script from GitHub Pages" trick. Multiple text/voice channels,
real-time messaging, WebRTC group voice calls, and an admin panel to manage channels and users.

## How it works

- The **bookmarklet** is a tiny `javascript:` snippet. Tapping it injects one `<script type="module">`
  tag pointing at [`docs/app.js`](docs/app.js), hosted on GitHub Pages.
- `app.js` builds the entire app as a full-screen overlay inside a **Shadow DOM**, so its styles never
  clash with whatever page it was launched from.
- **Firebase** (Firestore + Email/Password Auth) is the live backend: real accounts (email + password),
  chat messages, channel list, user profiles/roles, presence, and voice-call signaling all sync in real
  time. GitHub hosts 100% of the app's code — Firebase only holds live data that a static site can't
  push on its own.
- **Images** (chat attachments and profile pictures) are resized in the browser and stored inline in
  Firestore as compressed JPEG data URLs — no Firebase Storage bucket needed, which keeps the project
  on the free plan. Chat images are capped at ~700 KB after compression; profile pictures are cropped
  to a 128px square.
- **Accounts**: sign up with a username + password; email is optional but recommended (it's the only
  way to reset a forgotten password). Username-only accounts get an internal
  `username@users.darkweb.local` login behind the scenes and can add a real email later from User
  Settings → Account. Change display name, status, avatar (uploaded picture or emoji fallback), email,
  and password from User Settings.
- **Reactions**: hover a message and click the smiley icon to react with any emoji; click an existing
  reaction pill to add or remove yours. Stored the same way as poll votes - a `reactions: { uid:
  [emoji, ...] }` map on the message, with rules allowing anyone to touch only their own key.
- **Polls**: the bar-chart icon in the message bar creates a poll (question + 2-10 options, optional
  "pick more than one"). Votes live in a `votes: { uid: [optionId, ...] }` map on the poll message
  itself; the rules let anyone touch only their own key in that map, so votes update live for everyone
  without opening up the rest of the message to editing. Works in channels, forum posts, and DMs.
- **Direct messages**: the chat-bubble button in the rail opens your conversations. Click any member
  (or a message author's name) to DM them. Stored under `dms/{uidA_uidB}` and readable only by the
  two participants - site admins included. Unread counts show on the rail button.
- **Servers**: every user can create servers and invite people with a code. Data lives under
  `servers/{code}` with `channels`, `messages`, and `voiceChannels` nested beneath it; `memberIds`
  on the server document drives access in `firestore.rules`. Site admins can read and manage all of
  them.
- **Voice calls** use WebRTC directly between participants (mesh, up to 6 per voice channel), with
  Firestore documents used to exchange the offer/answer/ICE handshake instead of a dedicated signaling
  server. **Direct messages** get 1:1 voice/video calling too — the phone icon in a DM's header starts
  a call at `dms/{dmId}/call/current`, and camera/screen share work the same as in a server call.

## Project structure

```
docs/                     <- published via GitHub Pages
  index.html               install page (generates the bookmarklet link for you)
  app.js                   the injected app (UI, Firebase, chat, admin panel)
  firebase-config.js        your Firebase project's web config (fill in, see below)
  styles.css                app styling (loaded into the Shadow DOM)
  lib/webrtc.js             WebRTC mesh voice calling + Firestore signaling
  logo.svg                  the lightning-bolt logo (also inlined in app.js)
  bookmarklet.txt           raw bookmarklet source, for reference
firestore.rules            Firestore security rules (paste into the Firebase console)
```

## Install page unlock

The install page (`docs/index.html`) opens as a real, fully-working calculator themed "Dark Web
Launch Console — Locked". Enter an expression that evaluates to **1337** and press **=** to reveal
the install instructions, bookmarklet links, and a copy-paste box with the raw bookmarklet code (for
when the "Copy Link" long-press doesn't work well on iOS). It's a hacker-themed puzzle gate, not a
disguise — the page's `<title>`, this README, and the repo are all upfront about what the site is.
Change `UNLOCK_VALUE` in `docs/index.html` if you want a different code.

## Setup

### 1. Create a Firebase project

1. Go to the [Firebase console](https://console.firebase.google.com/) and create a new project (free
   Spark plan is enough).
2. **Build → Authentication → Get started → Sign-in method** → enable **Email/Password**.
3. **Build → Firestore Database → Create database** → start in production mode (any region).
4. In the Firestore **Rules** tab, paste the contents of [`firestore.rules`](firestore.rules) and
   publish.
5. **Project settings → General → Your apps** → add a **Web app** → copy the `firebaseConfig` object.

### 2. Add your Firebase config

Paste the values you copied into [`docs/firebase-config.js`](docs/firebase-config.js), replacing the
placeholders. This config is safe to commit — it's a public client identifier, not a secret. Real
access control is enforced by `firestore.rules`.

### 3. Publish with GitHub Pages

1. Push this repo to GitHub.
2. **Settings → Pages** → Source: Deploy from a branch → Branch: `main`, folder: `/docs` → Save.
3. Wait for the Pages build, then visit `https://YOUR_USERNAME.github.io/YOUR_REPO/` — that's the
   install page.

### 4. Install the bookmarklet on iPad

Open the install page above **on the iPad in Safari** and follow its on-page instructions (bookmark
any page, then edit that bookmark's address field to paste the copied launcher code — iOS Safari
won't let you type a `javascript:` bookmarklet directly into a brand-new bookmark, so you always
create a normal bookmark first, then overwrite its URL).

### 5. Make yourself the first admin

1. Launch Dark Web once and sign up with your own email/password (this creates your `users/{uid}`
   document).
2. In the Firebase console, go to **Firestore → users**, find the document with your display name,
   and change its `role` field from `"member"` to `"admin"`.
3. Reopen Dark Web — a shield icon now appears in the bottom-left user panel.

### 6. Create a server

Anyone can create their own server: hit the green **+** in the left rail → **Create**, give it a
name, and you get a `#general` text channel and a `voice` channel automatically. The server's
8-character **invite code** (Server name ▾ → **Invite People**) is what friends enter under
**+ → Join** to get in.

- **Home server**: the lightning-bolt button at the top of the rail is a server *everyone* is in
  automatically and can't leave. It's created the first time a site admin logs in (document id
  `HOME`), comes with `#general` and `voice`, and only site admins can manage it.
- **Server owners** manage their own server: Server name ▾ → **Server Settings** — upload a server
  icon, rename, manage channels (text, voice, or **forum**), create **roles** with colours and
  permissions (manage channels, delete anyone's messages, mention @everyone) and hand them out on
  the Members tab, kick members, delete the server. Role permissions are stored on the server
  document as `memberPerms` so the Firestore rules can enforce them. A **Server Settings → Audit
  Log** tab records who did what (channel/category/role changes, kicks, icon/name changes,
  moderator message deletions) under `servers/{id}/auditLog`, visible only to the owner and site
  admins.
- **Forum channels** hold posts: each post is a thread with a title and its own replies.
- **Casino channels** (channel type **Casino**) let everyone play with **Volts ⚡**, an in-app
  currency: every user can claim **500 Volts once a week** (Server Settings isn't needed for this —
  it's per-user, not per-server), then bet them on four games:
  - **🎰 Slots** — 3 spinning reels, up to 20× on a jackpot.
  - **🎡 Wheel** — a custom weighted wheel from 0× busts to a 5× jackpot.
  - **🎯 Roulette** — a genuine 37-pocket European wheel (single zero), uniform odds per pocket,
    every number labeled right on the wheel face (as child elements of the spinning wheel, so
    they rotate with it for free). Bet Red/Black/Even/Odd/1–18/19–36 at 2×, or a straight-up
    single number at 36×; 0 loses every outside bet, the standard house rule.
  - **🃏 Blackjack** (solo) — full rules against a dealer who stands on 17: Hit, Stand, or Double
    Down (first two cards only). Blackjack pays 3:2, a push returns your bet, dealer plays out
    automatically once you stand. Aces count as 1 or 11, whichever keeps the hand ≤21.
  - **🂡 BJ Table** (multiplayer) — up to 4 people share one dealer hand at the same table in
    real time. Everyone takes a seat, places their own bet, and acts in turn (Hit/Stand/Double,
    same rules as solo); once the last player finishes, the dealer plays out once for the whole
    table and each player settles **their own** Volts independently — nobody's client ever touches
    anyone else's balance, only their own `users/{uid}` doc via the same `applyCasinoResult()`
    every other game uses. The shared table itself lives at
    `servers/{sid}/channels/{cid}/bjTable/current` (cards, turn order, bet *amounts* — never
    Volts), one doc per casino channel, and needs its own rules match since it's a path nothing
    else uses (see below). The dealer's auto-play and each player's settlement are both driven
    reactively by every connected client's listener rather than one "leader" client, using the
    same idempotent-transaction pattern as the voice presence heartbeat: safe for several people
    to be watching (and nudging) the same table at once, with a small random stagger so they
    don't all race to draw the same card in the same instant. Each seat shows its **hand total**
    live, and a 30-second **turn timer** (visible as a countdown next to whoever's up) auto-Stands
    anyone who doesn't act in time — driven by the same idempotent-any-client pattern, so the
    table can never get stuck on someone who walked away.

  Quick-bet buttons (**1/3**, **1/2**, **All In**) set the bet field to that fraction of your
  current balance on every game. A **Volt Lords** leaderboard tab ranks the top holders
  server-wide, crowning #1. Every bet (including a finished blackjack hand) is settled with one
  Firestore transaction so two rapid actions, or two tabs, can never push a balance negative. No
  rules changes are needed for this feature — it rides on the existing "you can always edit your
  own user doc" rule. The bet amount is always clamped to your real balance, no matter what gets
  typed into the box. Roulette and the Wheel share the same rotation math (`base = rotation -
  (rotation % 360); rotation = base + spins*360 + landingOffset`) so the pointer always lands
  exactly on the number/segment that was actually picked, for any number of spins in a row — this
  is the formula that replaced an earlier version with a double-subtraction bug. **Site admins**
  can
  give (or take away) Volts from anyone in **Site Admin → All Users → ⚡ Volts**. A **🛍️ Shop** tab
  spends Volts on cosmetics, shown on your display name/avatar everywhere they appear (chat,
  member lists, profile card, the leaderboard, voice):
  - **19 name colors** (300–700⚡) plus three animated ones, **Rainbow** (5,000⚡), **Nebula**
    (15,000⚡, blue/purple/pink) and **Supernova** (30,000⚡, fire) — overrides a role color.
  - **23 flair badges** (100–40,000⚡) plus two glowing, color-cycling top-tier badges, **Mythic**
    (25,000⚡) and **Immortal** (75,000⚡, the single most expensive item in the shop) — a small
    pill next to your name.
  - **12 profile banners** (800–4,000⚡) plus two animated ones, shimmering **Aurora** (6,000⚡)
    and **Neon Dream** (8,000⚡) — gradient backgrounds for your profile card. You can also upload
    your **own banner image** in Settings → Profile (`bannerUrl`, same crop/compress pipeline as
    the profile picture); a custom image always wins over a purchased gradient.
  - **10 avatar frames** (1,000–5,000⚡) plus two animated spinning-ring frames, rainbow **Cosmic**
    (10,000⚡) and fire **Phoenix** (15,000⚡) — a glowing ring around your avatar, everywhere
    `makeAvatar()` is used.
  - **9 message highlights** (500⚡) plus two animated ones, **Prism** (20,000⚡, rainbow) and
    **Wildfire** (25,000⚡, fire) — a tinted background + accent bar on your own sent messages (an
    @mention's highlight always wins over this cosmetic one if both would apply).
  - **13 profile titles** (1,000–50,000⚡, e.g. "The Chosen One", "Local Menace", "Ratio'd") — a
    curated italic vanity line under your name on the profile card. Curated, not free text, same
    reasoning as badges: nothing for anyone to type that needs moderating.

  Every animated color/frame/highlight is one of three shared variants — **rainbow**, **nebula**,
  or **solar** (fire) — so a new animated item in an existing variant needs no new CSS, just a
  catalog entry with `animated: true, variant: "..."`.

  Every item shows a **rarity ribbon** (Common/Rare/Epic/Legendary/Mythic, color-coded by price
  tier via `rarityFor()`) with a matching glow on the card; equipped items get a checkmark and a
  blurple outline, owned-but-unequipped ones get an "OWNED" tag. A sticky jump-nav strip at the
  top of the Shop tab scrolls to any of the six sections. A **🎁 Mystery Crate** (2,500⚡,
  `MYSTERY_CRATE_PRICE`) grants one random item you don't already own from the *entire* catalog,
  weighted so cheap/common pulls are far likelier than an expensive one. Opening one plays a
  slot-reel-style reveal — cycling random item previews, slowing down, before landing on the real
  prize — but only *after* the purchase transaction has already confirmed what you actually won,
  so the animation can never show a different result than what you were charged for. It doesn't
  auto-equip, so a surprise pull never silently changes your look.

  The whole catalog lives in `SHOP_CATALOG`/`SHOP_FIELDS`/`SHOP_SECTION_META` (one generic
  buy/equip/render path per category, template generated from the same keys) so adding a new
  category is a small, mechanical addition, not a rewrite.

  Owned items equip/unequip with a free click; buying auto-equips. Stored as
  `owned`/`equipped` pairs per category (`ownedColors`/`equippedColor`, `ownedBadges`/
  `equippedBadge`, `ownedBanners`/`equippedBanner`, `ownedFrames`/`equippedFrame`,
  `ownedTitles`/`equippedTitle`, `ownedHighlights`/`equippedHighlight`), plus `bannerUrl` for a
  custom uploaded banner image, on the user doc — again no rules change needed, same self-update
  rule.
- **Voice/call presence**: Firestore has no server-side "someone disconnected" signal, so a closed
  tab, dead network, or crash used to leave a permanent "ghost" entry in a voice channel or call —
  showing someone as present who's long gone. Each client now touches its own participant doc every
  15s (`lastSeen`); anyone whose heartbeat goes quiet for ~35s is treated as not actually there,
  everywhere that list is shown (sidebar, call panel, DM call banner), rechecked every 10s so a
  ghost fades out on its own even with no new Firestore writes to react to. Requires the rules
  below: a participant doc's own owner may create/update/delete it outright (a rejoin after a
  ghost is a plain `setDoc()` on a doc that still exists, which Firestore rules treat as an
  *update*, not a create — restricting that update to a narrow `lastSeen`-only touch would lock
  the very person the ghost belongs to out of ever rejoining).
- **Site admins** (users with `role: "admin"`) see *every* server in the rail — servers they're not
  a member of get a yellow ring — and get a shield button in the bottom-left user panel that opens
  the **Site Admin** panel (all servers, all users, promote/ban/delete). Deleting an account wipes
  the profile, locks it out, removes it from every server, and shows its old messages as
  "Deleted User" — the Firebase Auth login itself can only be removed from the Firebase console
  (Authentication → Users), since browsers can't call the Admin SDK.

### 7. (Optional) Turn on GIF search

The **GIF** button in the message bar searches [Tenor](https://tenor.com). It needs a free API key:

1. Go to the [Google Cloud Console](https://console.cloud.google.com/), pick your Firebase project
   (it's a Google Cloud project too).
2. **APIs & Services → Library** → search **Tenor API** → **Enable**.
3. **APIs & Services → Credentials → Create credentials → API key** → copy it.
4. Paste it into `tenorApiKey` in [`docs/firebase-config.js`](docs/firebase-config.js), commit, push.

Prefer GIPHY? Get a free key at [developers.giphy.com](https://developers.giphy.com) (**Create an
App → API**) and put it in `giphyApiKey` instead — the app uses Tenor if that key is set, otherwise
GIPHY. Until one is set the GIF tab just explains that it's not set up. Emoji work with no setup — the smiley
button opens a picker with recently-used, and emoji-only messages render large.

## Local testing (no iPad needed)

```bash
npx serve docs
```

Open the printed `localhost` URL in a regular browser and use the install page's "desktop" bookmarklet
link (drag it to your bookmarks bar, then click it on any `http://localhost` or `https://` tab).

## Limitations

- **No TURN server** — voice calls rely on a public STUN server only, so they work reliably between
  peers on the same network (e.g. a school Wi-Fi) but may fail across strict/symmetric NATs. Adding a
  TURN server (e.g. a free tier from a provider like Twilio or Metered) would fix this if needed.
- **Microphone access requires HTTPS.** Launch the bookmarklet from a secure page for voice calls to
  work — browsers block `getUserMedia` on plain HTTP pages.
- **Page Content-Security-Policy.** Some sites block injected `<script>` tags entirely; if the
  bookmarklet does nothing, launch it from the Dark Web install page itself instead.
- **Role changes need a moment.** An admin's promote/ban actions apply as soon as Firestore syncs
  (typically well under a second) — banned users are kicked out live via a real-time listener on their
  own user document.
