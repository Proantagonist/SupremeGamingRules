# Atlas Plugins

Below are the active plugins on all of the Atlas grid servers and how to use their commands. Click a plugin name to open its API page. Commands are typed in the game chat window.

## [Atlas Shop](https://arkserverapi.com/index.php?resources/atlas-shop-currency-kits.84/)

Enables us to provide items to players in exchange for points earned during gameplay and by donations.

### Commands

| Command | What it does |
| --- | --- |
| `/points` | Shows current amount of points. |
| `/buy ID Amount` | Buys the item from the shop. |
| `/trade 'CharacterName' Amount` | Sends points to another player. Single quotes around the character name are necessary. |
| `/kit` | Shows all kits. |
| `/kit KitName` | Redeems the kit. |
| `/buykit KitName Amount` | Buys a kit if the kit has a price. |
| `/shop Page` | Shows a list of available items in the shop. |
| `/shophelp` | Shows the custom help message. |

## [Tribe Log Relay](https://arkserverapi.com/index.php?resources/atlas-tribe-log-relay.162/)

Gives tribe owners the ability to have in-game tribe log events forwarded to a Discord channel of their choosing.

### Commands

| Command | What it does |
| --- | --- |
| `/tlr webhooklink` | Sets a Discord webhook for the tribe. |

Example:

```
/tlr https://discordapp.com/api/webhooks/315979965489115181/mu2vzlrztppeurhneyPu0XfytYlEVj781YV
```

## [Structures Limit](https://arkserverapi.com/index.php?resources/structures-limit.151/)

Limits structures per tribe or player on each grid to 10000.

### Commands

| Command | What it does |
| --- | --- |
| `/ShowLimits` | Shows the amount of player or tribe structures and the specific limits for certain items. |

## [Kals Cross Chat](https://arkserverapi.com/index.php?resources/kalscrosschat-atlas-edition.230/)

Enables grid-wide chat communication and supports custom character name coloring based on donation rank.

## [Suicide](https://arkserverapi.com/index.php?resources/suicide.78/)

Found yourself in a sticky situation? Use this plugin to kill your character so you can get back to your gaming session without waiting for an admin to be available.

### Commands

| Command | What it does |
| --- | --- |
| `/suicide` | Kills your character on the spot. |
