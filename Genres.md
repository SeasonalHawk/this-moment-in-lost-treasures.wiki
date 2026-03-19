# Genres

20 curated treasure genres used as thematic lenses for AI story generation. When "Random Treasure" is clicked, one genre is randomly selected and shapes the storytelling angle.

| # | Genre |
|---|-------|
| 1 | Sunken Ships & Drowned Gold |
| 2 | Buried Pirate Loot |
| 3 | Lost Crown Jewels |
| 4 | Vanished Art Masterpieces |
| 5 | Forgotten Tombs & Crypts |
| 6 | Cursed Treasure Hunts |
| 7 | Missing War Plunder |
| 8 | Legendary Lost Mines |
| 9 | Disappeared Museum Collections |
| 10 | Shipwrecked Fortunes |
| 11 | Hidden Vault Disasters |
| 12 | Stolen Relics & Artifacts |
| 13 | Lost Libraries & Scrolls |
| 14 | Misplaced National Treasures |
| 15 | Treasure Maps Gone Wrong |
| 16 | Accidental Treasure Discoveries |
| 17 | Ransomed Riches Never Returned |
| 18 | Gold Rush Catastrophes |
| 19 | Royal Heirlooms Gone AWOL |
| 20 | Embarrassingly Lost Fortunes |

## How Genres Work

The genre doesn't filter a database — it instructs Claude to *find* a real treasure event on the given date that fits the genre, then *tell* that story through the genre's comedic lens. This means:

- Every genre + date combination produces a unique story
- The same date can yield 20 different stories
- All stories remain historically accurate regardless of genre
- The genre affects tone, pacing, and which absurd details get emphasized

## Adding a New Genre

1. Add the genre string to `src/lib/genres.ts`
2. Update the genre count in `src/__tests__/genres.test.ts`
3. No other changes needed — the genre is automatically available in Random Treasure
