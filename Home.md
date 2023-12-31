## Wiki home

Welcome to the *`workshop for handsome adventurer`* wiki!

This won't be a comprehensive manual for the same reason that there is no in-game help - if I need to explain a bookshelf, I made a lousy bookshelf.

There are some things, however that need explanation, most importantly tags and magical support for modded wood, so here we go:

## Item tags
* **forge:books**  (located at `data/forge/tags/items/books.json`) Workshop uses this tag to tell what can go onto the bookshelf. If a modder forgot to add their manual to this tag, you need to add it. This isn't Workshop's tag, it existed long before it and is used for other things.
* **forge:workbench** (same path) Used for crafting recipes that use crafting tables as ingredient. You need not worry about this one.
* **workshop_for_handsome_adventurer:allowed_on_potion_shelf** (located at `data/workshop_for_handsome_adventurer/tags/items/allowed_on_potion_shelf.json`)  This tells us what can go onto the potion shelf. For things that aren't potions (fluid bottles) from other mods, you may want to add them to this tag. Honey bottles are a good example (you can remove those from tag, they don't really fit the theme).
* **dont_allow_onto_toolrack** (same path) Controls what can or can not go onto toolrack. In general, this mod can't tell for arbitrary item whether it's a tool or not. Sure, we can recognize pickaxes, swords, etc. but some random non-stackable item - we can't tell.
* **dont_rotate_on_toolrack** (same path) Items in this tag are hung vertically on toolracks. Non-tool items that are not in this tag are rotated by 45 degrees on toolrack.
* **label_components** (same path) Crafting ingredients for container labels (not yet implemented).
* **lanterns** (same path) Tells us what items are accepted by dual table to give it internal light. Try it, it will save you some room.
* **supported_planks** (same path) Contains planks that can give us our crafting tables in 2x2 configuration. Absent planks give vanilla crafting table. This is used if an option to craft our tables directly is turned on.
* **minecraft:bookshelf_books** (located at `data/minecraft/tags/items/bookshelf_books.json`)  Added by Mojang in 1.20, this controls what items can go into those chiseled bookshelves. Obviously this mod allows everything from this tag onto its bookshelves. As a rule, modders should add readable books into this tag and also `forge:books` (`c:books` from 1.21 onwards). Non readable books (enchantments, etc.) should only go into later tag.


## Block tags

asdasdasdasd

## Support for various wood types
(separate page)
