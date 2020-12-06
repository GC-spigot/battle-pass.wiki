### Changelog
This page details all of the changes that are made to the plugin in each version and any other information that you may need with each update. Take a look here if you want to see if something has been fixed.

## Updates

#### `3.10 - An Early Christmas`

This is a big one, you can view the changelog [here](https://github.com/titanlabs-mc/battle-pass/wiki/3.10---An-Early-Christmas).

***

#### `3.8 - Additions & Fixes`

**Added**:
  * Actions for whenever a quest is completed, not just on tier up.
  * You can now use the enchantment type as a variable for the enchant quest :smiley:. Took a bit of work.
  * There is now the %tier% placeholder in command rewards.
  * OR in your variables, so you can do OAK_LOG OR DARK_OAK_LOG in your config files.
  * Holding variables available for every quest (example at bottom)
  * hide-tiers-without-rewards: false option added to the rewards.yml menu file. This will allow you to hide tiers that are defined but have no associated rewards.
  
**Fixed**:
  * Fixed anti-abuse just not working
  * Some more issues with action ordering in rare circumstances (probably not noticed).
  * The draw past max tiers option & changed the default
  * Don't apply anti abuse if the quest is finished
  * Fix purely cosmetic message for setting pass sub when a permission is being used.
  * Removed a duplicated, unused setting from the default config (don't use current-season.daily-quests-enabled)
  * Fixed an issue with a bedwars1058 quest (NoSuchMethodException)
  * All logs in the console are now prefixed with [BattlePass] for consistency sake.
  * Fixed PlaceholderAPI error messages (overridden with a message telling you to update that isn't as scary).

**Example of using holding:**
```yaml
variable:
  root: some_root
  holding:
    item: shears:0 # (data must be included, even if 0)
    name: 'Some item name' # Remember all these are optional, so you can have one, two or all.
    amount: 2
```

Release Date: 23/10/2020<br/>
Notes: N/A

***

#### `3.7 - Additions & Fixes`

**Added**:
  * Official 1.16.3 support.
  * Added anti-abuse option to `block-break` and `block-place` quests. Example: `anti-abuse: true`
  * BattlePass gives a better message if you have an outdated version of PlaceholderAPI, rather than an error.
  

**Fixed**:
  * Fixed an issue with the user subcommand.
  * Fixed lore-addons not being in order.
  * Fixed order in quest registry. 
  * Fix errors being thrown for invalid items in menus. 
  * Fixed quest world whitelist and blacklist not working.

Release Date: 28/09/2020<br/>
Notes: N/A

***

#### `3.6 - Additions & Fixes`

**Added**:
  * Catching errors on loading players if there were to be an issue.
  * Clear quest data when executing the new season command.
  * Recode how hooks work, fixing multiple issues.
  * Automatically reward the first tier.
  

**Fixed**:
  * Fixed a multitude of bugs on 1.16.
  * Fixed error when material was null.
  * Fix PlaceholderAPI error.
  * Fix spelling mistake in config, that caused errors.

Release Date: 04/09/2020<br/>
Notes: N/A

***


#### `3.5 - Additions & Fixes`

**Added**:
  * Added more logging points.
  * Added a cooldown to the daily quests refresh command.
  * Added the ability to use 'OR' for variables. Example: `variable: stone:0 OR cobblestone:0`
  * Added daily quest lang messages.
  * Added new season command. Command: `/bpa new season - Resets user tiers, pending rewards and points.`, use with caution.
  * Added glow on quest completion option. Example: 
```yaml
current-season:
    quest-glow-on-completion: true
```

**Fixed**:
  * Fixed small mistake with lang.
  * Fixed issue with placeholderapi.
  * Fixed api events throwing errors.
  * Fixed quest progression inconsistency. 
  * Fixed placeholderapi quest not working.

Release Date: 19/08/2020<br/>
Notes: N/A

***

#### `3.4 - Small Additions & Verification`

**Added**:
  * Verification for quest unlocked in commands.
  * [Command action.](https://github.com/titanlabs-mc/battle-pass/wiki/Actions)
  * [Console command action.](https://github.com/titanlabs-mc/battle-pass/wiki/Actions)
  * Set the pass of online players command.
  * Set the pass of all players command.

**Fixed:**
  * If the start date is before the current date, week 1 will no longer be unlocked.
  * Bug with doesnt-have-pass-item being required in the rewards menu.
  * A visual issue with the require-previous-completion option.
  * Fix issue with placeholderapi user not found after reloading.
  * Updated to latest placeholderapi methods
  * Fixed issue related to data corruption and concurrency (this will not fix already broken data).
  * Players being able to take from menus when the plugin is disabled/they still have the menu open.
  * Glide quest related issue.

Release Date: 05/08/2020<br/>
Notes: N/A

***

#### `3.3 - Additions & Fixes`

**Added:**
 * Menu action is now less limited.
 * Added autosell_break quest.
 * Added LobbyPresents quests.
 * Added Citizens quests.
 * Added UltraSkyWars quests.
 * Added Benzimmer's KOTH quests.
 * Added AuctionHouse Kludge quests.
 * Added season finished options. (locking daily quests and/or locking all quests)

**Fixed:**
 * Fixed a multitude of issues related to the rewards menu.
 * Fixed drawing past max tier option being inverted. 
 * Fixed AuctionHouse Kludge quests.
 * Fixed issue with shift-clicking a crafting quest.
 * Fixed the `/bp open` for daily quests menu.
 * Fixed API events.

Release Date: 29/07/2020<br/>
Notes: For the season finished options, add the following:
```yaml
season-finished:
  stop-daily-quests: false # Whether once the season is finished, daily quests will stop being rolled / progress not counted.
```
***

#### `3.2 - Additions, Fixes & 1.16 Support`

**Added:**
 * Added 1.16 support (Upgrading armour to netherite will not work as of now - It's a Spigot limitation, there's nothing we can do).
 * `/bpa progress daily quest <player> <quest id> <amount>` will now issue the appropriate messages.
 * Added command to view a player's statistics.
 * Added UserLoadEvent to the API
 * Added `/bpa bypass locked quests <player>` command to unlock all weeks in advance for a player.
 * Added optional locked-week-item to quest-overview menu.
 * Cleaning up code with a cleaner library. 
 * Added glow option to items.
 * Added `%tier%` placeholder to tier-up actions.
 * Added Cluescrolls quests
 * Added The Lab quests
 * Added Skillapi quests
 * Added Shopkeeper quests

**Fixed:**
 * An attempt to fix concurrency issues causing data issues (repeated keys in a user's data).
 * Fixed bug with fishing quest.
 * Fixed user delete command.
 * Fixed lang.yml not reloading.
 * Fixed with message actions being forced lowercase.
 * Fix set points command not executing the appropriate computations.

Release Date: 11/07/2020<br/>
**Notes:** For the stats command, apply [these lang.yml changes](https://github.com/Hyfe-JavaDebug/battlepass-wiki-v3/commit/dc258fd1efd1296697b03882476a60a3ea5c5120)

***

#### `3.1 - Additions & Fixes`

**Added:**
 * `ground-move` quest -> Combines the sneak, sprint and walk quests into one.
 * `chat-stripped` quest -> Chat text without colours to fix certain chat plugins. Use this if having issues with chat colours.
 * Actions executed on tier up.
 * Require previous week to be completed (queuedMissions)
 * You can now disable daily quests entirely.
 * Sound action
 * Made sure the %week% placeholder does not go over the max amount of weeks and added finished option to the lang.yml
 * Close inventory action `[menu]{close}`
 * Per quest world whitelist and blacklist (global will still take effect).
 * `[message]{text}` action to players.
 * Option to delay the claim rewards message on login.

**Fixed:**
 * Fixed issues with progress quest command / made it more error-resilient (going over max progress)
 * Fixed lock previous weeks disabling some quests.
 * Other misc issues.

Release Date: 27/06/2020<br/>
**Updating:** All config changes are optional in this version, but you may benefit from adding them. Click [here](https://github.com/Hyfe-JavaDebug/battlepass-wiki-v3/commit/86ef3700f6577e5d403f08bc41383a70a51e7356) to view the new additions.<br/>
**Notes:** We will soon be adding more wiki contents for things like actions, quest options and all the external quest variables, but this will take time. We are also working on **1.16.x support** for v3.2 as well as recoding our whole material system (this will improve efficiency and also fix issues with crops).