# Context Checks
This library adds a couple new context checks that me be useful when creating Jokers.
***
**context.slime_stop_drag**

This context is used for triggering effects when a card stops being dragged.
```lua
if context.slime_stop_drag and context.card == card then
```
```lua
context.card -- The card that was dragged.
```

***
**context.slime_upgrade**

This context is used for triggering effects when a card is [upgraded](https://github.com/ellestuff/slimeutils/wiki/Card-Upgrades).
```lua
if context.slime_upgrade then
```
```lua
context.card -- The card that was upgraded.
```