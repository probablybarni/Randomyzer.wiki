# Basic commands

Every command listed here starts with: `/randomyzer`.

| Command name | Description |
| ------------ | ----------- |
| `toggle`     | Starts and stops the countdown timer.  |
| `give`       | Runs one cycle where you can test config options, or you can<br>set up command blocks to use the functionality of the mod.  |

# Config options

These ones start with: `/randomyzer config`.

| Config option name | Description | Possible Values            |
| ------------------ | ----------- | -------------------------- |
| `itemQuantity`     | Controls how many items each player gets.<br>`itemDistribution` changes the behaviour of it. | Any number from 1 to 2304.<br>(2304 is the maximum amount of items<br> that stack to 64 that fit in an inventory) |
| `itemDistribution` | Controls how players recive the items.<br>More here: [Item distribution exmaples](https://github.com/barnabasd/Randomyzer/wiki/Commands-%E2%80%90-Examples#item-distribution) | > `randomMultipleItems`<br> > `randomSameItem`<br> > `sameMultipleItems`<br> > `sameSameItem` |
| `timerDisplayMode` | Controls how the countdown is shown.<br>Examples here: [Timer display mode examples](https://github.com/barnabasd/Randomyzer/wiki/Commands-%E2%80%90-Examples#timer-display-mode) | > `bossbar`<br> > `actionbarAsText`<br> > `actionbarAsProgress`<br> > `experience`<br> > `hidden` |
| `timerDuration`    | Controls how much time should pass between item drops.<br>Measured in seconds. | Any number above 0 works. |
| `cycleSound`       | Controls what sound plays at the end of each item drop. | > `experience`<br> > `itemPickup`<br> > `none` |