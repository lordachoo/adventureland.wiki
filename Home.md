Welcome to the adventureland wiki!

Just using this as my personal script/snippet/space

##### Table of Contents  

- [Scripts (Snippets)](#scripts)
- [Scripts (Specific Tasks, Bots, Etc)](#buyupgrade-item-in-mainmap)

# Scripts (Snippets)

## Push Items (by id)

```
for (let i = 0; i < 10; i++) { send_item("LordAchoo", i); }
# Or w/ quantity
for (let i = 0; i < 10; i++) { send_item("LordAchoo", i, 0); }
```

## Use Skill

```
use_skill(skillName)
use_skill(name, target_or_name=null, extra_arg=null)

	if(!is_on_cooldown("partyheal") && character.mp > 400)
	{
		set_message("Party Heal!");
		use_skill("partyheal");
	}
```

## Upgrade/Compounds

```
upgrade(inventory_index, scroll_index, offering_index=null)
upgrade(2, 3)  // inventory.id - 0 based, last one is the 'upgrade scroll' item id 

compound(inventory_index1, index2, index3, scroll_index, offering_index=null)
compound(2, 3, 4, 5) // these are inventory.id (starts with 0) - last one is the "compound scroll" 
```

## Potion Stuff

```
if (character.hp < character.max_hp - 200 || character.mp < character.max_mp - 300) {
                use_hp_or_mp();
            }   
```

## Server Actions

### Change Servers

```
change_server(region, name)
change_server('EU', 'I')  // Change to Europas I
change_server('US', 'PVP')  // Change to Americas PVP
```

# Scripts (Specific Tasks, Bots, Etc)

- Meant for use in game (Vanilla)

## Buy/Upgrade Item in mainmap

REF: From [Earthiverse](https://github.com/earthiverse/adventureland-bots/blob/master/source/vanilla_scripts/buy_and_upgrade.js)

```
const ITEM_TO_BUY_AND_UPGRADE = "helmet"
const NUM_TO_KEEP = 4
const NUM_TO_BUY = 5 // If this is less than NUM_TO_KEEP, we won't buy anything.
const LEVEL_TO_UPGRADE_TO = 8

async function buyAndUpgradeLoop() {
    try {
        /** Buy items if we need */
        let numItems = 0
        for (let i = 0; i < character.isize; i++) {
            const item = character.items[i]
            if (!item) continue // No item in this slot
            if (item.name !== ITEM_TO_BUY_AND_UPGRADE) continue // Not the item we're looking for
            numItems += 1
        }
        if (numItems < NUM_TO_BUY) {
            await buy(ITEM_TO_BUY_AND_UPGRADE)
            buyAndUpgradeLoop()
            return
        }
        if (numItems <= NUM_TO_KEEP) return // No more to upgrade

        /** Find the lowest level item, we'll upgrade that one */
        let lowestLevel = Number.MAX_SAFE_INTEGER
        let lowestLevelPosition
        for (let i = 0; i < character.isize; i++) {
            const item = character.items[i]
            if (!item) continue // No item in this slot

            if (item.name == ITEM_TO_BUY_AND_UPGRADE) {
                // This is an item we want to upgrade!
                if (item.level < lowestLevel) {
                    lowestLevel = item.level
                    lowestLevelPosition = i
                }
            }
        }

        /** Don't upgrade if it's already the level we want, or there's no items to upgrade */
        if (lowestLevel < LEVEL_TO_UPGRADE_TO) {
            /** Find the scroll that corresponds with the grade of the item */
            const grade = item_grade(character.items[lowestLevelPosition])
            const scroll = `scroll${grade}`

            /** Buy a scroll if we don't have one */
            let scrollPosition = locate_item(scroll)
            if (scrollPosition == -1) scrollPosition = (await buy(scroll)).num

            /** Speed up the upgrade if we can */
            if (can_use("massproduction")) use_skill("massproduction")

            /** Upgrade! */
            await upgrade(lowestLevelPosition, scrollPosition)
        }
    } catch (e) {
        console.error(e)
    }
    buyAndUpgradeLoop()
}
buyAndUpgradeLoop()

// Move to a spot where we can buy scrolls and equipment, and upgrade.
smart_move({ map: "main", x: -225, y: -125 })
```