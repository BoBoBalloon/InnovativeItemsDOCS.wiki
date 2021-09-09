# Intro

When making a minecraft server, it is best to assume that not all your players are knowledgeable about the backend work that is done to make everything run smoothly. Because of this some players may try and use custom items you have made in crafting recipes that will destroy the custom item. After that it would be safe to assume that they would come to you asking for help to give them back their item. But from your perspective this could be a player who is lying to you to get their hands on a valuable item for free. To prevent this from happening, the item defender system was created.

# Features

The item defender is capable of preventing players doing the following with custom items:
* Crafting
* Smelting
* Brewing
* Smithing

# What you can do

This system may negatively interact with other plugins that add custom crafting recipes in the game. To prevent this conflict you have the ability to disable some of the item defenders features. The following features can be disabled:
* Crafting Prevention
* Smelting Prevention
* Brewing Prevention

To disable these features please go into the plugin root folder and go into the file named "config.yml", this is the main config file with many general options for the plugin. Once you are there, look for the section named "item-defender". Once you have found it, there should be three options: allow-crafting, allow-smelting and allow-brewing.

The allow-crafting option will make sure that if a player attempts to craft an item using a custom item as an ingredient, the item defender will prevent them from doing so. If this value is set to true, the item-defender will not interfere with crafting.

The allow-smelting option will make sure that if a player attempts to smelt an item using a custom item as an ingredient or as fuel, the item defender will prevent them from doing so. If this value is set to true, the item-defender will not interfere with smelting.

The allow-brewing option will make sure that if a player attempts to brew an item using a custom item as an ingredient or as fuel, the item defender will prevent them from doing so. If this value is set to true, the item-defender will not interfere with brewing.

```
#The item defender will make sure players can't use custom items on vanilla interactions#
item-defender:
  allow-crafting: false #if true, when a custom item is used in a crafting recipe, the item defender will not prevent it
  allow-smelting: false #if true, when a custom item is used in a furnace recipe, the item defender will not prevent it
  allow-brewing: false #if true, when a custom item is used in a brewing recipe, the item defender will not prevent it
```

# Final Thoughts

The item defender system was built not only to help you as a server owner but also as a safeguard to prevent players from harming themselves. This system is by no means ever a finished product and [if there are interactions in the game that the item defender does not prevent, please report them on the support discord here](https://discord.com/invite/jd2Ew5eHjp).