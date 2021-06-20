# Intro

If you have not read the basic custom item page, I suggest you read it [here](https://github.com/BoBoBalloon/InnovativeItemsDOCS/wiki/Custom-Items).

Now, let's get started. As stated in the previous section, our custom item system allows for an immense amount of customization to allow server owners to build whatever item they want with our system. But there are some types of items that require a bit of specific options that other items don't. That very topic is what we will cover on this page. Keep in mind that these are features that work in addition to everything else that was covered in part one of items. Meaning you can use this on top of previously mentioned features.

# Player Skulls

Unlike normal items, player skulls has the extra option of setting their texture to match other players. Because of this, Innovative Items provides extra support. Let's say you wanted a player skull item that had Pewdiepie's skin, that would be possible if we did this:

```
test-skull:
  material: 'PLAYER_HEAD'
  skull:
    player-name: 'sub2pewdiepie12'
```

But this leads to a problem, what if you don't care about the player, you just care about the skin, if the player you provided was to change their skin, the skull item would reflect that change. This is where the second option comes in. All skins in minecraft are rendered via Mojang's servers, they store all the skins. So if we were to reference the url of where Mojang is hosting the skin on the open internet, we could use that. This is where base64 comes in. Base64 is a type of encoding that converts bytes into raw text.

The base64 for the current skin by pewdiepie is this:

```
ewogICJ0aW1lc3RhbXAiIDogMTYyNDE5NzM0NTIxNywKICAicHJvZmlsZUlkIiA6ICJjYTk3YWY3Y2I4MDY0MWVhOWY0MTZmYWFlMDk0OTE5MCIsCiAgInByb2ZpbGVOYW1lIiA6ICJzdWIycGV3ZGllcGllMTIiLAogICJzaWduYXR1cmVSZXF1aXJlZCIgOiB0cnVlLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZjk2NmI2OTFiNjkzZjAxODNlZDhkODE2MDE0M2ViNzk1MWExYWRkNTA4NmMxMzY3ZjdmMDY3M2Y1MzBiMjA2IgogICAgfQogIH0KfQ==
```

You can put that into a base64 decoder [like this website here](https://www.base64decode.org/) to convert it back into a raw json file. You can use websites like [mineskin](https://mineskin.org/) to get the base64 encoded string for the skin you want.

An example of a config using base64 for a player skull is provided below:

```
test-skull:
  material: 'PLAYER_HEAD'
  skull:
    base64: 'ewogICJ0aW1lc3RhbXAiIDogMTYyNDE5NzM0NTIxNywKICAicHJvZmlsZUlkIiA6ICJjYTk3YWY3Y2I4MDY0MWVhOWY0MTZmYWFlMDk0OTE5MCIsCiAgInByb2ZpbGVOYW1lIiA6ICJzdWIycGV3ZGllcGllMTIiLAogICJzaWduYXR1cmVSZXF1aXJlZCIgOiB0cnVlLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZjk2NmI2OTFiNjkzZjAxODNlZDhkODE2MDE0M2ViNzk1MWExYWRkNTA4NmMxMzY3ZjdmMDY3M2Y1MzBiMjA2IgogICAgfQogIH0KfQ=='
```

If you have both the *player-name* field and the *base64* field, the base64 field will be given the priority and the player-name field will be ignored.

Please remember that this option only works when the material field is set to *PLAYER_HEAD*, if the material field is not set to that, the entire *skull* section will be ignored.

# Leather Armor

Just like player skulls, leather armor has extra options that normal items don't and that's what color to dye them. Leather armor dye can be set in one of two ways. One way is to provide the name of the color of which you wish to dye the armor, but that doesn't give you much control. The second option is to provide a [RGB](https://en.wikipedia.org/wiki/RGB_color_model) value that is separated by commas(,). If both options are present, the plugin will prioritize the RGB value and ignore the name of the color. An example of each is provided here:

```
test-leather-armor:
  material: 'LEATHER_LEGGINGS'
  leather-armor:
    rgb: '200,0,0' #If this section is deleted the armor will be blue
    color: 'BLUE'
```

A list of valid color names can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html). While a RGB color picker can be found [here](https://www.rapidtables.com/web/color/RGB_Color.html).

Also please remember that in this example, the armor will be red, not blue. This is because the RGB value overrides the color name value. The color name value only works when the RGB value is not present. 

Unlike the player skull, this field will be valid as long as the material is set to one of the four pieces of leather armor, if it is not, the *leather-armor* section will be ignored.

# Potions

Another advanced option that this plugin provides is support for custom potions. This works as long as the item is a potion, that means that it works for splash and lingering potions as well. Here is an example:

```
test-potion:
  material: 'POTION'
  potion:
    rgb: '245,66,158' #Potion would be red if this was not present
    color: 'RED'
    effects:
      - 'JUMP 100 2'
      - 'HEALTH_BOOST 100 99'
```

Just like the previously mentioned leather armor, you can set the color of potions as well. Both the names of colors and a RGB picker are linked on that section. But unlike leather armor, the *potion* section also provides the *effects* field. In each effect there must be three values, if you miss one or do not follow the syntax, a warning will be thrown in console and the effect will fail to load. The first value is the name of the potion effect, a list of names can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html). The second value is the duration of the effect, the time is measured in ticks. In minecraft there are twenty ticks in one second, meaning if you want something to last three seconds the value you would put is sixty. The final value, the level of the effect, in minecraft, levels are one level down, so if you wanted a level one effect, you would enter zero, if you wanted a level two effect, you would enter one. So if the value you enter is:

```
- 'JUMP 100 2'
```

That would mean that you want the Jump Boost effect, and for it to last five seconds, and for it to be level three. As shown in the config example, you can have as many of these effects as you want per potion.

# Final Thoughts

With all of this said, you can see how powerful the plugin is. With Innovative Items, there is very little you can't do!