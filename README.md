# Tylesser - Trade Crier

A World of Warcraft addon for **WoW Forever** that keeps your **crafting ads in Trade chat**. Write your messages once
with your **profession links**, and while you are in a city with Trade chat each message's button by your character
**lights up when it is due**: one click posts it, and you can click it any time before that too. It is also a module of [Tylesser - Codex](https://tylesser.com/codex/).

## Features

- **Your messages with your profession links** (up to 8 per character): `<Tailoring>` becomes your Tailoring link when it is posted,
  `<professions>` all of them, so other players can click it and see every recipe you know. Buttons on the options
  page put them in for you, and Shift-clicking an item or a recipe puts its link in too.
- **Each message has its own time** in seconds (30 at least, 600 for a new one): its button counts down and lights
  up when that time has passed. The countdown only keeps track: a click posts the message whenever you want.
- **Room to write**: each message has a box of several lines, so you see all of it. Fold a message with its **-**
  button to keep only its first words on one line; **+** opens it again.
- **A button per message**, with its own icon, countdown and glow: click the one you want to post. The post key posts
  the one that has waited longest. Side by side or in a column; drag any of them to move them all, or tick "Move each button on its own" to
  place each one where you like. A sound or a
  chat line when one is ready, if you like. Untick a message to keep it without posting it. Posts go to
  **Trade**, **Trade (Services)** or **General**.
- **An icon per message**: until you pick one, a message takes the icon of the profession it links (`<Tailoring>` = Tailoring's).
  The picker also has the capitals' teleport icons.
- **Where and when**, if you like: the button next to a message's icon picks the city it is for, the channel it goes to (Trade, Trade (Services) or General) and the time of day (mornings, afternoons, evenings or nights). Its button shows only then.
- **One click posts it.** The game only sends a Trade chat message when you click or press a key, so the addon never
  posts on its own: click the button, press the key you picked, or type `/crier post`.
- **Only where it makes sense**: the button shows in the capital cities (where Trade chat is), and you can pause it
  per character.
- **Quiet when busy**: no glow, sound or reminder while you are queued for a group (or a battleground), in a group inside an instance or away (AFK). Each can be switched off, and a click still posts.
- **Stats per message**: each message shows how often it was posted and how many players whispered you within 5 minutes after it. Right-click the numbers on its row to reset them.
- **Crafters in your guild**: Trade Crier shares what your recipes make with your guild and group (never in public channels), and `/crier crafters` (or **Show the crafters** on the options page) finds who can craft an item: search by name or Shift-click a link; online players come first, and **Whisper** opens a polite request in your chat box for you to send. Item tooltips say "Crafted by" with their names. Lists not seen for 14 days are forgotten; untick sharing on the options page to stop.
- **Bigger or smaller windows**: hold Alt and drag a corner of the buyers' window or a picker to change its size; Alt + right-click a corner gives it its normal size back.
- Shows how long each message is with its links (the game takes 255 letters) and what it will look like in chat.
- **Buyers in Trade chat** (off until you switch it on): Trade Crier watches Trade and Trade (Services) (General and
  LookingForGroup too, if you like) for players asking for something you make: a link to an item your recipes make,
  your profession ("LF tailor"), an item's name or one of your own keywords, together with a request word ("LF",
  "WTB", "need", ... in your game's language; you can change the list). You get a chat line with the buyer's name
  (click it to whisper), a sound if you like, and `/crier requests` lists the last ones with a **Whisper** button.
  Whisper only opens the chat box with your reply in it (your profession links); nothing is sent until you press
  Enter. Adverts (a message with a profession link, WTS, LFW), your own messages and the same buyer again within 5
  minutes are left out. Open each of your profession windows once so it learns what you make.

## Usage

- `/crier`, or Esc > Options > AddOns > **Tylesser** > Open Tylesser settings. The options open in Tylesser's own settings window.
- Click a message's button to post it, right-click for the options, Shift-right-click to pause, drag to move the buttons (all together, or one by one).
- `/crier post` posts the message that has waited longest, `/crier pause` / `/crier resume`, `/crier status`, `/crier reset` puts the buttons back, `/crier requests` lists the buyers.

Please keep to your realm's Trade chat rules: a post every few minutes is plenty, so keep the times long.

Languages: English, German, French, Spanish (Spain and Mexico), Russian and Brazilian Portuguese, following your game client.

## Look

Every Tylesser addon has the same eight looks (themes) as Codex: Runestone (dark stone, gold borders and studs, the
default), Hearthwood, Classic, Slate, Dusk, Obsidian, Onyx and Bronze. Pick one with **Theme** at the top of the
Tylesser settings window. One theme goes for every Tylesser addon, and for Codex when it's installed; it shows after a
reload (**Reload now** in the picker).

## Feedback

Found a bug or have an idea? Click **Feedback** on the options page or type `/crier feedback` in game to get the
link, or go straight to [tylesser.com/feedback](https://tylesser.com/feedback/#tradecrier).

No GitHub account? Join the [Tylesser Discord](https://discord.gg/n2rEB6mRxF) and post in #bug-reports or #ideas with the addon's tag; each post is copied to GitHub and the bot answers with the link.

Like the addons? You can support them on [GitHub Sponsors](https://github.com/sponsors/Tylesser) or [Buy Me a Coffee](https://buymeacoffee.com/tylesser). They stay free either way: supporting doesn't unlock anything in the game.

## Installation

Install from CurseForge or Wago, or download the latest zip from [Releases](https://github.com/Tylesser/TradeCrier/releases) and extract it to `Interface/AddOns`. The folder must be named `TradeCrier`.

## Releasing (maintainers)

Releases are built by [BigWigsMods/packager](https://github.com/BigWigsMods/packager). Push a version tag to publish to GitHub Releases, CurseForge and Wago Addons:

```
git tag v1.0.0
git push origin v1.0.0
```

## License

[MIT](LICENSE)
