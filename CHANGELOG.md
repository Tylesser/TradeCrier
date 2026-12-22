# Changelog

## 1.14.1

- Crafters: lists saved while the game leaves out your realm's name (since its update of 20 November) are kept when it names the realm again.

## 1.14.0

- Crafters: share what your recipes make with your guild and group, find who can craft an item (`/crier crafters` or the button on the options page) and whisper them, and see "Crafted by" in item tooltips. Lists older than 14 days are forgotten; sharing can be switched off.

## 1.13.1

- The Tylesser settings window lists the addons in one column, each with its icon and name.

## 1.13.0

- Themes: pick one of eight looks (Runestone, Hearthwood, Classic, Slate, Dusk, Obsidian, Onyx, Bronze) with **Theme** at the top of the Tylesser settings window. One theme for every Tylesser addon, the same as Codex's when Codex is installed; it shows after a reload.

## 1.12.0

- Trade Crier's pickers and request list and the Tylesser settings window work with a controller in gamepad mode: the cursor moves into a window when it opens and B closes it.

## 1.11.1

- Tylesser settings window: the addon list is narrower: each addon is a small square icon tile, three to a row; an addon with sub-pages (Buff Tracker's Party buffs and Dispels, ...) has a +/- in its tile's corner that shows or hides them.

## 1.11.0

- Hold **Alt** and drag a corner of the buyers' window or the icon and where-and-when pickers to make them bigger or smaller. Alt + right-click a corner gives it its normal size back; each window keeps its size.

## 1.10.0

- **Quiet when busy:** while you are queued or listed in the group finder (or for a battleground), in a group inside an instance, or away (AFK), a due message's button doesn't glow, play its sound or post its chat reminder. The button stays and a click still posts. Each of the three is its own option, on by default, and the button's tooltip says why it is quiet.
- **Stats per message:** each message counts its posts and the players who whispered you within 5 minutes after one. They show on its row in the options and in its button's tooltip; right-click the numbers to reset them.
- Tylesser settings window: each addon's row in the list shows only its icon (hover it for the name); sub-pages keep their names.

## 1.9.0

- New option **Move each button on its own**: drag one message's button anywhere without moving the others. Buttons you never drag stay together in the bar; "Put the buttons back" brings them all home.

## 1.8.0

- Tylesser settings window: drag its bottom right corner to make it bigger, and each addon in its list shows its icon.
- Messages can also go to **General** chat, for the whole account or one message (its where-and-when button). General is in every zone; "Only show the button in cities" still keeps the buttons to the cities.
- The icon list and the where-and-when list close when you click anywhere else.

## 1.7.0

- A click posts a message whenever you want: the countdown only shows when it is due (and lights the button then).
- Each message is written in a box of several lines, so you see all of it. Its **-** button folds it to one line, **+** opens it again.

## 1.6.1

- Backspace and other keys work again in chat and search boxes while the options page is open. The key button took key presses even when it wasn't waiting for a key.

## 1.6.0

- **Buyers in Trade chat** (off until you switch it on, on the options page): players asking in Trade chat for something you make (a link to an item your recipes make, your profession, an item's name or your own keywords, with a request word like LF, WTB or need) give a chat line with their name to click, a sound if you like, and a row in `/crier requests` with a **Whisper** button. Whisper only opens the chat box with your reply and profession links in it; nothing is ever sent for you. Open each profession window once so Trade Crier learns what you make.

## 1.5.0

- **Clearer options page**: thin lines separate the messages, the chat preview and the channel, button and key settings.
- **Tylesser settings window**: the options now open in a window of their own with room for everything, every Tylesser addon you have listed on its left. Options > AddOns has one **Tylesser** entry that opens it.

## 1.4.0

- **In your language**: German, French, Spanish, Russian and Brazilian Portuguese game clients now show the addon in their language (other clients stay in English). Russian clients get the game's own font for headings, since the addon's fonts have no Cyrillic letters.
- **A channel and a time of day per message**: the city button's list now also picks the channel a message goes to (Trade or Trade (Services), or the one set for all) and the time of day it is for (mornings, afternoons, evenings or nights, by your clock). Outside its hours a message's button hides and the post key skips it. The list stays open, so you can set all three at once.

## 1.3.0

- **A message for one city only**: the new city button next to a message's icon picks the city it is for (or any city). Its button then shows only there, and the post key skips it elsewhere, so you can write a different message for each city you trade in.
- **City icons**: the icon picker has the six capitals' teleport icons, so a message's button can show which city it is for.
  ([#1](https://github.com/Tylesser/TradeCrier/issues/1))

## 1.2.0

- **A button per message** by your character, each with its own icon, countdown and glow. Click the one you want to post; the post key still posts the one that has waited longest. The buttons sit side by side (or in a column: "Stack the buttons in a column"), and dragging any of them moves them all.

## 1.1.0

- **Several messages** (up to 8 per character), **each with its own time in seconds** (30 at least): a message goes out again only once its time has passed, and the button posts the one that has waited longest. Untick a message to keep it without posting it. Your message and your time from 1.0 become the first message.
- **An icon per message**: click a message's icon to pick another. Until you do, it shows the profession the message links. The button shows the icon of the message that goes next.
- The options page scrolls.

## 1.0.1

- Trade Crier: no more Lua error every frame while a post is due (the button's glow).

## 1.0.0

- First version: write a message with your profession links once, and a button by your character lights up every few minutes while you are in a city with Trade chat. One click (or a key you pick, or `/crier post`) posts it.
