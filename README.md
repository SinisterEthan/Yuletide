# Yuletide

![Yuletide](https://raw.githubusercontent.com/SinisterEthan/Yuletide/main/docs/showcase/hero_banner.jpg)

A festive Yule mod for Valheim. It adds gingerbread folk, rogue elves and winter beasts, Krampus as a late-game boss, Yule raids, festive weapons, Santa's camp in the Mountains, a gingerbread building set, decorations that glow at night, and sleighs pulled by your own tamed reindeer.

Found a bug or have feedback? Join the Discord: https://discord.gg/NYysUcywHZ

## Creatures

![Creatures of Yule](https://raw.githubusercontent.com/SinisterEthan/Yuletide/main/docs/showcase/sheet_creatures.jpg)

Every creature has its own model and its own attacks. Their stats match the vanilla creatures of the biome they live in.

| Creature | Where |
|---|---|
| Gingerbread Man | Meadows and Black Forest |
| Gingerbread Warrior, Gingerbread Brute | Black Forest |
| Rogue Elf Scout | Swamp and Mountains |
| Rogue Elf Archer, Rogue Elf Shaman | Mountains |
| Living Snowman, Reindeer, Golden Goat | Mountains |
| Mountain Grump | Mountains: wakes in his lair, a cave full of stolen presents. Also a rare night spawn |
| Jack Frost | Mountains, rare, at night in a snowstorm |
| Gift Goblin | Plains. Snatches presents and runs off with them |
| Ember Gingerbread, Ember Brute | Ashlands |
| Krampus (boss) and his demons | Summoned at the Krampus altar |
| Mouse King, Mouse Soldier, Nutcracker Soldier | The Mouse King's raid |

![Holiday Hordes](https://raw.githubusercontent.com/SinisterEthan/Yuletide/main/docs/showcase/sheet_groups.jpg)

### Krampus
Krampus is a late-game boss. His summon item, the naughty list, is a rare drop from creatures of the Ashlands and the Deep North. Offer it at the Krampus altar to call him. He swings his chain, hooks and reels in anyone who keeps their distance, breathes fire, stomps the ground into a burning circle, throws coal once he is hurt, and calls six demons when he is nearly dead. Beating him unlocks the Krampus Night raid.

## Santa's camp

![Santa's Camp](https://raw.githubusercontent.com/SinisterEthan/Yuletide/main/docs/showcase/sheet_santa.jpg)

Santa is a merchant who has made camp at a few fixed spots in the Mountains. Monsters stay away from his camp. He sells:
- Santa hat and Santa belt
- Reindeer harness and sleigh bell
- Wrapped presents (open one for a random item you have already discovered)
- Golden wool, sugar, ginger root and beet seeds

## Weapons

![Festive Arsenal](https://raw.githubusercontent.com/SinisterEthan/Yuletide/main/docs/showcase/sheet_weapons.jpg)

Fifteen weapons: Snowflake Splitter, Krampus Cleaver, Aurora Splitter, Candy Cane Mace, Nutcracker Hammer, Holiday Ham Club, Ember Ham, Turkey Leg Club (you can take a bite of it in hand), Ember Greatsword, Frost Candied Staff, Snowball Sling, Icicle Spear, Fruitcake Brick, Mitten Fists and Jingle Knuckles.

## Raids

![Yule Raids](https://raw.githubusercontent.com/SinisterEthan/Yuletide/main/docs/showcase/sheet_raids.jpg)

Seven raids that come to your base once you have beaten the boss they need:

| Raid | Unlocked by |
|---|---|
| Elf Ambush (night) | Eikthyr |
| Gingerbread Uprising | The Elder |
| Snowstorm Siege | Bonemass |
| Elf Warband | Moder |
| The Mouse King's Army | Moder |
| Ember Uprising | The Queen |
| Krampus Night (night) | Krampus |

## Building and decorations

![Gingerbread Building Set](https://raw.githubusercontent.com/SinisterEthan/Yuletide/main/docs/showcase/sheet_gingerbread_house.jpg)

![Building pieces](https://raw.githubusercontent.com/SinisterEthan/Yuletide/main/docs/showcase/sheet_building_pieces.jpg)

A gingerbread building set on the hammer: walls, windows, doors, roofs, floors, stairs, candy cane fences, gates and pillars, peppermint and sugar blocks.

![Deck the Halls](https://raw.githubusercontent.com/SinisterEthan/Yuletide/main/docs/showcase/sheet_decorations.jpg)

![Yule Lights](https://raw.githubusercontent.com/SinisterEthan/Yuletide/main/docs/showcase/sheet_lights.jpg)

Decorations: Christmas tree, snowman, nutcrackers, lamp posts, hanging lanterns, mistletoe, wreath, garland, aurora lights, stockings, gift chests, advent calendar, great log hearth and the Krampus altar.

## Sleds and sleighs

![Sleds and Sleighs](https://raw.githubusercontent.com/SinisterEthan/Yuletide/main/docs/showcase/sheet_sleighs.jpg)

Tame reindeer by feeding them carrots, then hitch them to one of three sleds (wood, reinforced, and Santa's royal sleigh for two reindeer) and ride across the snow.

## Also included
Festive food and drinks, ginger and chestnut pickables, and new plantable crops.

## Installation
Install with a mod manager (r2modman, Thunderstore Mod Manager or Gale), or by hand: put `Yuletide.dll` in `BepInEx/plugins/Yuletide/`. Needs BepInEx and Jotunn.

Every player and the server need the mod. Santa's camps and the Mountain Grump's lairs are placed when the world generates an area, so in an existing world they appear only in Mountains you have not explored yet.

## Configuration
The config file `oblitus.yuletide.cfg` is in `BepInEx/config`. Main options:
- **Mob balance**: scaling profile Auto, Vanilla or Path of Valheiman, with multipliers for mob and boss health and damage, weapon damage and food. Auto detects Path of Valheiman.
- **Raids**: turn each raid on or off.
- **Krampus**: naughty list drop chance in the Deep North and the Ashlands.
- **Presents**: whether they open, the golden ticket chance and excluded items.
- **Decorations**: stockings only during the festive season, and its date window.
- **Sleds**: hitch distance and how sleds right themselves.
- **Turkey leg club**: the key to take a bite (default Y).
- **Santa**: his red coat and hat placement.

## Compatibility
- Path of Valheiman: detected automatically. The mod uses a balance profile made for it.

## Credits
Made by OblitusEs. Built with BepInEx and Jotunn.

Changelog: see the Changelog tab.
