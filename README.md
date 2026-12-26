# Nhumbi

Nhumbi finds gear on the auction house that beats what you are wearing. It adds an "Upgrade" tab that lists every
upgrade for your class, level and spec with its cheapest price, scored with your own Pawn scale.

An addon for World of Warcraft Forever. The name is Shona for clothes and belongings.

## What it does

- Searches all uncommon or better armour, weapons, necks, rings and off-hand items you can wear, and shows the gain,
  the price and the gain per gold.
- Reads the real stats of random suffixes such as "of the Bear".
- Compares rings with the weaker of the two you wear. With "Both weapon styles" it also compares a two-hander with a
  one-hander and off hand together, using the other half from your bags.
- "Solo" gives Stamina more weight without changing your Pawn scale.
- The price limit goes by your level and can be changed.

A click on a row opens the item on the normal buy page. Nhumbi never buys anything itself.

## Installation

You need [Auctionator](https://www.curseforge.com/wow/addons/auctionator) and
[Pawn](https://www.curseforge.com/wow/addons/pawn).

Download [Nhumbi-1.0.0.zip](https://github.com/ukama-dev/Nhumbi/raw/main/Nhumbi-1.0.0.zip) and unpack it into `World of Warcraft/_forever_/Interface/AddOns`.

At the auction house, open the "Upgrade" tab and pick the Pawn scale for your spec at the top left.

## Limits

- Trinkets are left out, and effects such as "Chance on hit" are not counted, because Pawn cannot value them.
- Weapon skill is not part of the score. The weapon menu shows yours.
- Nhumbi relies on parts of Auctionator that are not meant for other addons. If an update changes them, it says so in
  the chat and switches itself off until it is fixed.

## Licence

MIT, see the LICENSE file in the zip. Auctionator and Pawn are separate addons with their own licences and are not included.

## Support

Found a bug? [Open an issue](https://github.com/ukama-dev/Nhumbi/issues).

Nhumbi is free. If it is useful to you, you can [buy me a coffee](https://buymeacoffee.com/ukama).
