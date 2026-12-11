# Blake's Game Shelf

A single-page site for browsing the collection. Open `index.html` in a browser; no build step.

## Updating the collection

All game data lives in **`games.js`**. You never need to touch `index.html` to add, remove or edit a game.

1. **Add a game:** copy the `TEMPLATE` block at the bottom of `games.js`, paste it into the right shelf section, and fill it in.
2. **Edit a game:** change the field in place.
3. **Remove a game:** delete its `{ ... }` block.
4. Run the checker before pushing:

   ```bash
   node scripts/validate-games.mjs
   ```

   It flags syntax errors, missing fields, unknown mechanic/mood/shelf codes, bad player or time formats, and duplicate games.

### Field notes

- `bgg` is the number in `boardgamegeek.com/boardgame/<ID>/...`. It drives the "Open on BoardGameGeek" link. Use `null` if you don't know it yet; the button runs a search instead.
- `emoji` is the game's token: a coloured tile whose colour comes from the game's name. Pick an emoji no other game uses; the checker notes duplicates.
- `players` is `"2"` or `"2-4"`. The player-count filters read min/max from it automatically.
- `weight` is the BGG complexity score (1 to 5). It decides the weight category and sort order.
- Valid `mechanics`, `moods` and `shelf` codes are defined at the top of `games.js`. Add a new code there if you need one.

### Game night picker

The 🌙 button in the header asks three questions, one per screen: how many players, how long the games should be, and how heavy. Length and weight both take any mix (say Quick plus Medium for "a few fillers or one proper game"), or none for anything. It then shows your answers as a sentence you can tap to change, a featured pick with a "Something else" reroll, a few runners-up, and a "Show all" link. After the first run it opens straight to results; "Start over" walks the questions again.

A game fits when the head count is inside its player range, its length bucket (from its *longest* listed time) is one you picked, and its weight is one you picked. Games whose time range overlaps a picked length without landing in it show under "If you play fast" (in the full list, or when nothing fits). Answers are remembered in the browser.

### Look and feel

The site follows the phone or computer's light/dark setting: a dark "felt table at night" theme and a light "game café" theme. Every colour is a token in the `:root` block at the top of the `<style>` in `index.html` (dark first, then the light overrides), so a palette change happens in one place.

### Changing site behavior

Thresholds (weight categories, time buckets, game night picker defaults and length buckets, compare limit) live in the `CONFIG` object at the top of the script in `index.html`.
