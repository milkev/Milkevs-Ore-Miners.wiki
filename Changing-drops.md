## General Idea
You can use datapacks to replace the default drop tables. These are all in the milkevsoreminers namespace, view [this](https://github.com/milkev/Milkevs-Ore-Miners/tree/main/src/main/resources/data/milkevsoreminers/recipe/processing) to find the specific file you would like to overwrite and for examples. This wiki will not cover how to create datapacks.

## Caching
The ore rigs and black hole extractors cache their recipes when the structure is validated. This cache is not saved anywhere. This means that sometimes, machines may appear to not respect changes with a /reload. This can be resolved by breaking & replacing the controller block, or by unloading and reloading the chunk.

I know this seems dumb, but its an insane performance boost when you got a bunch of these things running. And realistically its not wasting much time for devs anyway.

## Outputs
"< weight>;<tag/itementry/otherdroptable>"

All recipes have an "output" field. This is the same across all recipes for all processing. This field is a list of Strings. Each part of the string means different things. If an entry is not in the registry, then it will simply be skipped over. You can (todo) enable recipe logging in the settings, and it will log all unsuccessful entries on recipe cache if you need that.

<details><summary>Example entry: "1;minecraft:raw_iron"</summary>
The 1 is the weight, while minecraft:raw_iron is the item. Adding this to the list will add raw_iron with a weight of 1.
</details>

<details><summary>Example 2 entry: "2;#c:raw_silver"</summary>
As before, the 2 is the weight, but this time the # denotes a tag. This entry will attempt to add the first item in the c:raw_silver tag.
</details>

<details><summary>Example 3 entry: "3;#c:raw_osmium[mekanism:raw_osmium]"</summary>
As before, the 3 is the weight, and we are trying to grab the c:raw_osmium tag. However this time the item listed in square brackets will be marked as the preferred entry, and if its present in the registry, it will be used instead of the first item found in the tag.
</details>

<details><summary>Example 4 entry: "#milkevsoreminers:basic_mining_rig"</summary>
Unlike the prior examples, this one has no weight. This references another recipe's output. This can be used between any of the recipe types. It will simply add all of the output list of that table into this ones table with the same weights.

When adding milkevsoreminers:sifter or milkevsoreminers:advanced_sifter to the output, add ";<item.>" as well to specify which input to copy. Ex: #milkevsoreminers:sifter;minecraft:sand
</details>

## Chance & Rolls
All recipes also have chance & roll entries.

Chance is a float from 0 to 1. This determines the chance of the recipe successfully trying to roll the output table.

Rolls is the number of times the table will be rolled. This is also a float, and if left at a non-int value (ex: 1.3) the decimal value will be a random chance of rolling again (1.3 = 30% chance of rolling twice)

## Sifters
The sifters only unique entry is the Input. This is an ItemStack entry such as {"count": 1,"id": "minecraft:dirt"}. Regardless of whats listed in count, items will only be consumed one at a time.

## Powered Machines
All powered machines have a powerCost and basePowerConsumption entry in their recipes.

powerCost is the amount of rf required in order to roll the output.

basePowerConsumption is the base rate of power consumption. Be aware that upgrades may modify this value.

## Mining Rig Lens

Todo