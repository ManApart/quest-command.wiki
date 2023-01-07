
# Crafting

## Recipes

Recipes take in a set of skills, properties for the required tool, and a set of ingredients. They can be triggered by explicitly crafting a recipe or by using an ingredient on a tool etc. Sliced Apple can be created by `craft sliced apple`, by `use dagger on apple` or by `slash apple` if the ingredients, tools, and skills are all present.

In the case of an Apple Pie, an Apple, Pie Tin and Dough are required. The Apple must have the tag `Sliced`.

```
"name": "Apple Pie",
"ingredients": [
  {
    "name": "Apple",
    "tags": "Sliced"
  },
  "Pie Tin",
  "Dough"
]
```

In the case of baked fruit, we don't know exactly what fruit we'll be given, because the ingredient doesn't have a name, but we do know it must have the `Fruit` and `Raw` tags.

```
"name": "Baked Fruit",
"ingredients": [
  {
    "tags": [
      "Fruit",
      "Raw"
    ]
  }
],
```

Recipes generally yield a single result: `"results": ["Apple Pie"]`, but they can also yield multiple items, like in the case of Dough: `"results": ["Dough","Bucket"]`.

They can also add or remove tags to a passed in ingredient. In the case of baked fruit, the first passed in ingredient (referenced by `"id": 0`) is given the baked tag and loses the raw tag:
```
  "results": [
   {
     "id": 0,
     "tagsAdded": [
       "Baked"
     ],
     "tagsRemoved": [
       "Raw"
     ]
   }
 ]
 ```
 A new item can be created (using the `name` property instead of the `id` property) and have tags added / removed as well.


A couple things to note:

- All conditions for recipes are `AND`; all conditions must be met for a recipe to be used.
- In the above Baked Fruit example you could not re-bake the fruit because `Fruit` must be `Raw` and that tag is removed from the result.
- A recipe without any tool properties can be made without a specific tool.


## Combined Items

Items can be combined / crafted together
- For each ingredient in a recipe it can include a bodypart/location that the ingredient will be equipped to in the constructed item
- Items can have bodyparts/locations with 'equipped' items 
- An item’s combined properties include the adjustments from the sub-equiped items
- Maybe crafted item has taglist of adjusted stats, and only those stats are changed by equipped items?
- Items’ bodies have body parts with the different materials of an item (a hatchet has a wooden handle and metal head)

Ex: Hilt + blade = sword. Iron blade gives 2 attack to sword, but steel blade gives 3 etc

Ex2: Leather gauntlet can be crafted into casting gauntlet. Casting gauntlet has location/slots for liner, gem, and decoration. Liner could have a steel mesh that ups defence or a fur liner that increases heat. In battle / targeting these sub locations are ignored and only used to build the item’s total properties

Ideas
- Fletching
- Tanning
- In depth combination of parts
- Properties transfer from crafted ingredients to final weapon?

## Other

- Cooking / recipes
  - Burn if not enough skill (first warn), consume ingredients
  - Gain xp for cooking
- Current manner of matching recipes with ingredients has a possible bug that the order of ingredients in an inventory could determine whether a recipe could be used or not - write a test and fix it


## Materials

Body parts can have a material
If none, revert to material for whole body?

Properties like hardness, smoothness, etc.
Materials are singletons (one reference from anywhere, by id)
Crafting and combining takes the material for the body, not the previous items


element interaction with materials

Tree should be climbing the body, not new locations

