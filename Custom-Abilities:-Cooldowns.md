# Intro

When making an ability, it may be a bit too powerful to allow a player to constantly use it, this is where cooldowns come in. Cooldowns make sure a certain amount of time has passed before the ability can be used again. By default abilities do not have any cooldowns, so if you want one, you must explicitly tell the interpreter that you would like one.

# Example

An example of an ability with a cooldown is provided below:

```
test-ability:
  trigger: 'right-click'
  cooldown: 20 #delay in ticks (seconds x 20)
  show-cooldown: true #an optional field that defaults to false, if set to true it will send the player an actionbar that will tell them how much time is left on the cooldown timer
  keywords:
    - 'message(?player, it has been at least one second since you last used this ability)'
```