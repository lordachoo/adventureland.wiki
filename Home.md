Welcome to the adventureland wiki!

Just using this as my personal script/snippet/space

##### Table of Contents  

- [Scripts (Snippets)](#scripts)  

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

## Server Actions

### Change Servers

```
change_server(region, name)
change_server('EU', 'I')  // Change to Europas I
change_server('US', 'PVP')  // Change to Americas PVP
```