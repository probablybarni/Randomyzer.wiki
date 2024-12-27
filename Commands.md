# Basic commands

#### These commands start with `/randomyzer`.

| Command name | Description |
| ------------ | ----------- |
| `config`     | Base for all config options, which are typed after this. |
| `cycle`      | Runs one cycle where you can test config options, or you can<br>set up command blocks to use the functionality of the mod.  |
| `toggle`     | Starts and stops the countdown timer.  |

# Config options

#### These commands start with `/randomyzer config`.

| Config option name | Description | Possible Values            |
| ------------------ | ----------- | -------------------------- |
| `countdownStyle`   | Controls how the countdown is shown.<br>Examples with pictures: [Timer display mode examples](https://github.com/barnabasd/Randomyzer/wiki/Commands-%E2%80%90-Examples#timer-display-mode) | > `bossbar`<br> > `actionbar`<br> > `none` |
| `countdownTime`    | Controls how much time should pass between item drops.<br>Measured in seconds. | Any number above 0 works. |
| `distributionType` | Controls how players recive the items.<br>Examples with pictures: [Item distribution exmaples](https://github.com/barnabasd/Randomyzer/wiki/Commands-%E2%80%90-Examples#item-distribution) | > `randomDifferent`<br> > `sameDifferent`<br> > `randomGlobal`<br> > `sameGlobal` |
| `enableDropSound`  | Controls if sound plays at the end of each item drop. | > `false`<br> > `true` |
| `itemCount`        | Controls how many items each player gets.<br>`distributionType` changes the behaviour of it. | Any number from 1 to 64. |