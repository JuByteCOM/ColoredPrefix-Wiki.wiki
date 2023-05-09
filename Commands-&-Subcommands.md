| Command | Description | Permission | Required arguments | Optional arguments |
|---------|-------------|------------|--------------------|--------------------|
| [/prefix](https://github.com/JuByteCOM/ColoredPrefix-Wiki/wiki/Commands-%26-Subcommands#prefix) | Opens the prefix selection inventory | - | - | - |
| [/reloadprefix](https://github.com/JuByteCOM/ColoredPrefix-Wiki/wiki/Commands-%26-Subcommands#reloadprefix) | Reloads all plugin configs and messages | command.reloadconfig | - | - |
| [/adminprefix](https://github.com/JuByteCOM/ColoredPrefix-Wiki/wiki/Commands-%26-Subcommands#adminprefix) | Opens the admin prefix command overview | prefix.admin | - | - |
| [/adminprefix reset](https://github.com/JuByteCOM/ColoredPrefix-Wiki/wiki/Commands-%26-Subcommands#adminprefix-reset-player) | Resets the prefix of a player | prefix.admin | `<player>` | - |
| [/adminprefix showactive](https://github.com/JuByteCOM/ColoredPrefix-Wiki/wiki/Commands-%26-Subcommands#adminprefix-showactive-player) | Shows the active prefix of a player | prefix.admin | `<player>` | - |
| [/adminprefix give](https://github.com/JuByteCOM/ColoredPrefix-Wiki/wiki/Commands-%26-Subcommands#adminprefix-give-player-prefix) | Gives the player a prefix item that can be redeemed with a right-click | prefix.admin | `<player>`, `<prefix>` | - |

***

Sure, here it is:

## `/prefix`

Opens the prefix selection inventory.

**Permission:** None

## `/reloadprefix`

Reloads all plugin configs and messages.

**Permission:** `command.reloadconfig`

## `/adminprefix`

Opens the admin prefix command overview.

**Permission:** `prefix.admin`

## `/adminprefix reset <player>`

Resets the prefix of a player.

**Permission:** `prefix.admin`

**Required arguments:**

- `<player>`: The name of the player to reset the prefix for.

## `/adminprefix showactive <player>`

Shows the active prefix of a player.

**Permission:** `prefix.admin`

**Required arguments:**

- `<player>`: The name of the player to show the active prefix for.

**Optional arguments:** None

## `/adminprefix give <player> <prefix>`

Gives the player a prefix item that can be redeemed with a right-click.

**Permission:** `prefix.admin`

**Required arguments:**

- `<player>`: The name of the player to give the prefix item to.
- `<prefix>`: The ID of the prefix to give.

###

**Note:**
- Required arguments are marked with angle brackets - e.g. `<required>`.
- Optional arguments are marked with square brackets - e.g. `[optional]`.
