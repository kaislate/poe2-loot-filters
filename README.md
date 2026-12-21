# PoE2 "Sanctuary" loot filters (v8)

Diablo 3-style item filters for Path of Exile 2 (1.0). Black labels, rarity-coloured text, permanent light beams. Nothing is hidden.

![Example drops with the v8 filter: red, orange, yellow and white beams over labelled items](docs/filter-preview.png)

*Mockup of the labels, drawn with the filter's exact colours and font sizes; not an in-game screenshot.*

| File | Levelling section tuned for |
|---|---|
| `poe2-allrounder-v8-witch.filter` | Chaos Witch: wands, staves, foci (sceptres secondary) |
| `poe2-allrounder-v8-sorceress.filter` | Sorceress: wands, staves, foci (sceptres secondary) |
| `poe2-allrounder-v8-titan.filter` | Titan: two-hand and one-hand maces, tower shields |

The files differ only in section [03], which applies in the campaign (area level 64 and below). The endgame rules are the same in all three.

## Beam colours = pick-up priority

| Beam | Meaning |
|---|---|
| Red | Jackpot (Divine, Mirror, Perfect Jeweller's, Pinnacle Keys, Legacy augments) |
| Orange | Any unique |
| Yellow | Always pick up |
| White | Worth grabbing |
| None | Optional |

The minimap icon uses the same colour; its shape shows the item type (star = currency, square = waystone, triangle = gem, hexagon = tablet, diamond = league item, kite = your build's weapon).

## Install

Copy the files into `%userprofile%\Documents\My Games\Path of Exile 2\` (or the OneDrive Documents folder if it's backed up), then choose one in Options → Game → Item Filter.
