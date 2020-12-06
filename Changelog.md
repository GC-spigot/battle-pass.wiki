### Changelog
This page details all of the changes that are made to the plugin in each version and any other information that you may need with each update. Take a look here if you want to see if something has been fixed.

## Updates

__**BattlePass 3.10 - An Early Christmas**__

Click for more information if you want to use the feature. Some require additional config flags

**Added:**
  - Progress support for BigIntegers (you can have large required progress now e.g 99999999999)
  - [TONS of new placeholders for PlaceholderAPI (`completed_quests`, `completed_quests_CATEGORY`, `quest_amount` `week` `time_to_daily_reset` `time_to_next_week` and `time_to_season_end`)](https://github.com/titanlabs-mc/battle-pass/wiki/PlaceholderAPI-Placeholders)
  - [Convert excess points into currency. E.g once you reach tier 50 each point can be converted into $20. Supports both Vault and internal balance via commands/placeholders.](#convert-excess-points-into-currency)
  - [Head support for Base64/username (`material: "head:the_base_64"` or `material: "head:username"`).](#base64-and-username-head-support)
  - [Permission node to disallow plugin use (`battlepass.block`). Must be enabled in the settings.yml](#permission-node-to-disable-battlepass-for-specific-users)
  - More info in debug dumps (total points for pass types)
  - [Per tier reward menu items](#per-tier-reward-menu-items)
  - [`enchant-anvil`](https://github.com/titanlabs-mc/battle-pass/wiki/Quests#enchant-anvil) and [`enchant-all`](https://github.com/titanlabs-mc/battle-pass/wiki/Quests#enchant-all) quest types (all is both via a table and anvil)
  - [`/bpa close menu <player>` command](https://github.com/titanlabs-mc/battle-pass/wiki/Commands) to close a player's open menu
  - [Close menu action (`[menu]{close}`)](https://github.com/titanlabs-mc/battle-pass/wiki/Actions#menu-action)
  - [`playtime` quest (must be enabled in the settings.yml and it is executed in 5 second chunks).](#the-playtime-quest)
  - [Daily quest IDs can be specified as permanent and will be picked every reroll.](#permanent-daily-quests)
  - [Projectile quest (`throw-projectile`)](https://github.com/titanlabs-mc/battle-pass/wiki/Quests#throw-projectile)
  - [`close-on-reward-claim` option added to the rewards menu](#the-close-on-claim-option-for-rewards)
  - [`dont-give-premium-free-rewards` option added to the free.yml pass. If set to true, premium users can't claim free rewards.](#the-dont-give-premium-free-rewards-option)
  - [Boss bar support implemented for quest progress & completion.](#boss-bar-support)
  - [Use of an rgb section for leather armour](#using-rgb-on-leather-items)

**Fixes:**
  - Redid a lot of the quest pipeline - cleaner and more efficient now.
  - `holding.item` variable will now be `none` if the player is not holding an item.
  - `use-improved-tier-points` added to fix an off case where maybe points didn't work as expected by default. (When disabled, the points specified on tier 2 are those to reach tier 3, not those to reach tier 2).
  - Fix executing certain command actions async causing errors.
  - PAPI placeholders finally work in menus!
  - Recoded daily quest reset - no longer affected by server lag.

## Details & Config Changes

### __Convert Excess Points Into Currency__

This feature allows you to make excess points be converted into currency. E.g if you have a total of 7800 points for every point over 7800 points they will be given the specified amount of currency. There is support for both an internal system (using PlaceholderAPI + commands to add/remove money) and directly into vault for support with other plugins.

**Config Changes:**

`plugins/BattlePass/settings.yml`

```yml
reward-excess-points: # If set to vault, Vault & an economy plugin is required. If set to internal, no other plugins are required.
  method: none # Set this to none, vault or internal. If it's internal, the value will be stored within BattlePass and you must use commands to add/remove and placeholders to get.
  currency-per-point: # The amount of currency given per every excess point.
    free: 50
    premium: 100
```



### __Base64 and Username Head Support__

Anywhere the `material: X` flag is used you can now specify a head using a username or using the Base64 texture.

![](https://zak.pink/2020/11/Materialistic-Shoveler-10235.png)

Tip for base64: You want the `Value` section from the `textures` if you're getting the base64 from a /give command. [minecraft-heads](https://minecraft-heads.com/custom-heads) is a good website for getting these heads.



### __Permission Node to Disable BattlePass for Specific Users__

Added this version you can give users the `battlepass.block` permission to block them from using the BattlePass. It must be enabled in the `settings.yml`and the player must not be OP.

**Config Changes:**

`plugins/BattlePass/settings.yml`

```yml
enable-ban-permission: false # Enables the battlepass.block permission which blocks users from using the battlepass.
```



### __Per Tier Reward Menu Items__

In the `free.yml` and `premium.yml` you can already specify the `locked-tier-item`, `unlocked-tier-item`, `claimed-tier-item`, etc... Now you can do this individually for each tier. They must be inserted under the section for X tier in the `free.yml` & `premium.yml` (the old items section will act as a fallback. If a tier doesn't have an item specified, it'll use the one for that pass).

**Example From the New `premium.yml`:**

```yml
tiers:
  '2': # The tier number
    rewards: ['1'] # The reward numbers to give to the player (see rewards.yml).
    required-points: 120 # The amount of points the player must get to advance to the tier.
  '4':
    rewards: ['4', '2']
  '10':
    rewards: ['1', '2', '3', '4']
    required-points: 500
    locked-tier-item: # You can specify any of the items in the 'items' section above per tier. They're completely optional for each tier.
      material: 'barrier:0'
      name: '&eTier %tier%'
      lore:
        - ''
        - '&7Rewards:'
        - '%lore_addon%'
        - ''
        - '&7Status: &cSpecial Locked Item'
```



### __The Playtime Quest__

The `playtime` quest type has been added. Since it uses a scheduled task, to remove any unnecessary performance defects, it must be enabled via the `settings.yml`. See the description of the quest type [here](https://github.com/titanlabs-mc/battle-pass/wiki/Quests#playtime).

**Config Changes:**

`plugins/BattlePass/settings.yml`

```yml
enable-play-time: false # Switch this to true if you're going to use a playtime quest.
```

**Example Quest Usage:**

```yml
1: # Quest id
  name: 'Week 5 - Insomnia' # Name used in quest messages.
  type: playtime # Type must be playtime here
  variable: none # Variable for playtime must be none
  required-progress: 86400 # The user must play for 86400 seconds, equivalent to 24 hours.
  points: 200 # User is rewarded with 200 points for completion
  item: # The item that will be displayed in menus.
    material: diamond_pickaxe:0
    amount: 1
    name: '&eInsomia'
    lore:
      - '&7Get &a1 day &7of playtime'
      - ''
      - '%progress_bar% &7(&a%percentage_progress%&7)'
```



### __Permanent Daily Quests__

You can now specify that a specific daily quest will be selected every day. It will still have its progress reset.

**Config Changes:**

`plugins/BattlePass/settings.yml`

```yml
permanent-daily-quest-ids: [] # ['1', '3', '5']
```

**Example Usage:**

```yml
permanent-daily-quest-ids: ['1', '3', '5']
```

It's important to remember that these **use the IDs** not the names of the quests. This is the quest ID: ![](https://zak.pink/2020/11/Dishonest-Mayfly-10237.png)

### __The `close-on-claim` Option for Rewards__

With the `close-on-claim` option added to the `rewards.yml` **menu** file, you can now make the menu close when they click to claim a reward. This of course only works if they don't automatically receive rewards.

**Config Changes:**

`plugins/BattlePass/menus/rewards.yml`

```yml
close-on-reward-claim: true # If set to true, the menu will be closed when a reward is claimed
```



### __The `dont-give-premium-free-rewards` Option__

This option allows you to make it so that users with the premium battlepass will only receive premium rewards. This requires a config change.

**Config Changes:**

`plugins/BattlePass/passes/free.yml`

```yml
dont-give-premium-free-rewards: false
```



### __Boss Bar Support__

You can now enable a boss bar to display quest progress & completion. This requires quite a few config changes and also bear in mind, there are more options available on 1.9+ server versions. **Don't forget the lang.yml changes**

**Config Changes:**

`plugins/BattlePass/settings.yml`

```yml
boss-bar:
  enabled: true
  persistent: false # If true, the boss bar will always be displayed after it's displayed once (it will never hide after shown)
  hide-after: 5 # How long to show the boss bar after a quest is progressed (IN SECONDS). If persistent, this setting does not apply
  use-notify-percentages: true # If true, the boss bar will only be shown when one of the progression thresholds is reached
  disabled-quest-types:
    - 'fly'
    - 'glide'
    - 'sneak'
    - 'walk'
    - 'sprint'
    - 'move'
  # 1.9+ settings ONLY
  color: PINK # must be a color from https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/BarColor.html and in all caps
  style: SOLID # must be a style from https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/BarStyle.html and in all caps
```

`plugins/BattlePass/lang.yml`

```yml
quests: # This section already exists, you just need to add the sub values
  boss-bar-message-progressed: "&7&e%quest_name% Quest Progressed &8(&e%progress%&7/&8&e%required_progress%&8)"
  boss-bar-message-completed: "&7&e%quest_name% Quest Completed"
```

```yml
daily-quests: # Same applies here
  boss-bar-message-progressed: "&7&e%quest_name% Quest Progressed &8(&e%progress%&7/&8&e%required_progress%&8)"
  boss-bar-message-completed: "&7&e%quest_name% Quest Completed"
```

### __Using RGB On Leather Items__

Within menus you can now specify items that have RGB via adding an `rgb` section to the config (this only works if the item is leather).

**Example:**
```yml
material: leather_boots:0
rgb: 100, 100, 100
```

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