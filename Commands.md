# Basic commands

Every command listed here starts with: `/randomyzer`.

| Command name | Description |
| ------------ | ----------- |
| `toggle`     | Starts and stops the countdown timer.  |
| `cycle`      | Runs one cycle where you can test config options, or you can<br>set up command blocks to use the functionality of the mod.  |

# Config options

These ones start with: `/randomyzer config`.

| Config option name | Description | Possible Values            |
| ------------------ | ----------- | -------------------------- |
| `itemCount`        | Controls how many items each player gets.<br>`distributionType` changes the behaviour of it. | Any number from 1 to 64. |
| `distributionType` | Controls how players recive the items.<br>More here: [Item distribution exmaples](https://github.com/barnabasd/Randomyzer/wiki/Commands-%E2%80%90-Examples#item-distribution) | > `randomDifferent`<br> > `sameDifferent`<br> > `randomGlobal`<br> > `sameGlobal` |
| `countdownStyle`  | Controls how the countdown is shown.<br>Examples here: [Timer display mode examples](https://github.com/barnabasd/Randomyzer/wiki/Commands-%E2%80%90-Examples#timer-display-mode) | > `bossbar`<br> > `actionbar`<br> > `none` |
| `countdownTime`    | Controls how much time should pass between item drops.<br>Measured in seconds. | Any number above 0 works. |
| `enableDropSound`  | Controls if sound plays at the end of each item drop. | > `false`<br> > `true` |