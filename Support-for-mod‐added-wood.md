## Support for 3rd party wood
Yes, this mod offers support for many wood types that other mods will add. 
This was added in 1.14.

### Requirements

The system somewhat relies on [Dynamic asset generator](https://modrinth.com/mod/dynamic_asset_generator) by lukebemish. The mod is an optional dependency because there is a backup sub-system for what DAG does and you can use workshop without it. It is still highly recommended, especially if you want to retexture blocks or change recipes.

Another thing DAG is used for is automatic locating of textures. With DAG in your mod directory, everything just works. Without it, you'll get blocks with pink-and-black textures; then, you need to open the config file, write that (for example) path for *Aether*'s plank textures is `block/construction/%s_planks` and path for logs is `block/natural/stripped_%s_log`. You get those paths by manually looking inside this third mod's jar file. It should be clear that using Dynamic asset generator is better than the alternative, but, just saying, it's optional.

As of version 1.14 of workshop, old systems for adding blocks in modded wood types (EveryCompat mod and my own addons) are unneeded.

Temporarily, versions for 1.18.2 and 1.19.2 do not make use of DAG (see above); that will hopefully be fixed. Newer versions will keep using it.

### What is supported out of the box

Wood types that follow Mojang's naming structure (something_planks, something_slab, stripped_something_log) are supported without the need for touching config file. That includes BoP, Regions Unexplored and majority of small mods I tried.

### What can be made to work

Primarily, blocks that don't have logs at all (like bamboo) or have stems instead of logs. Take a look at a file called `workshop_for_handsome_adventurer-special-common.json` in config directory (we'll explain configs in more detail below). There is a line saying something like:
`"stripped_log_substitution_list_for_recipes": "embur=byg:stripped_embur_pedu,  sythian=byg:stripped_sythian_stem"`
...what it really means is *"do not skip this wood because it doesn't have a log, use specified block in recipes; also use it for block texture unless we specify something else in separate config line."*.

### What currently doesn't work

Wood types with their own naming scheme. For example GrowthCraft apple wood - their slab is called apple_plank_slab - to a human it's obvious that that's the block (slab) we need but a mod can't guess that. We'll see about it in future versions. This group is usually small low-experience-modder mods with one or two wood types so you're not missing much. IE's treated wood is here and is kind of an exception to the rule.

#### About config files

asdasdadad as asd

#### Common config

#### Client config
sd
sdfsdf sdfsdfsdf

### Afterword

While this system is quite something - after all, it is powered by unicorn magic - there will be weird incompatibilities and other issues. Please open an issue here on github or contact author on [discord](https://discord.gg/2VayYKktvx). We'll fix it.

Enjoy!

