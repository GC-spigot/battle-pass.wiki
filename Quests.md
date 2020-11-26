## Internal Quest Types (32)
 * **[block-break](#block-break)** - Break blocks
 * **[block-place](#block-place)** - Place blocks
 * **[chat](#chat)** - Say something in chat
 * **[chat-stripped](#chat-stripped)** - Saying something in chat but stripped of colour codes *(since v3.0.6)*
 * **[right-click](#right-click)** - Right click anything
 * **[left-click](#left-click)** - Left click anything
 * **[right-click-block](#right-click-block)** - Right click a block
 * **[left-click-block](#left-click-block)** - Left click a block
 * **[consume](#consume)** - Consume a consumable
 * **[craft](#craft)** - Craft items
 * **[damage-player](#damage-player)** - Deal damage to players
 * **[enchant](#enchant)** - Enchant an item using an enchant table
 * **[enchant-anvil](#enchant-anvil)** - Enchant an item using an anvil *(since v3.10)*
 * **[enchant-all](#enchant-all)** - Enchant an item using an enchantment table OR anvil *(since v3.10)*
 * **[execute-command](#execute-command)** - Execute a command in chat
 * **[fish](#fish)** - Fishing
 * **[gain-experience](#gain-experience)** - Gain experience
 * **[item-break](#item-break)** - Have an item break e.g pickaxe, sword
 * **[fly](#fly)** - Fly
 * **[glide](#glide)** - Glide
 * **[sneak](#sneak)** - Sneaking (Shifting)
 * **[walk](#walk)** - Walking
 * **[sprint](#sprint)** - Sprinting
 * **[swim](#swim)** - Swimming
 * **[move](#move)** - Whenever you move a block regardless of how
 * **[kill-mob](#kill-mob)** - Kill mobs
 * **[kill-player](#kill-player)** - Kill players
 * **[login](#login) - Login**
 * **[milk](#milk)** - Milk a cow
 * **[playtime](#playtime)** - Time played measured in seconds. Must enable in `settings.yml`. *(since v3.10)*
 * **[throw-projectile](#throw-projectile)** - When a player throws any projectile (egg, snowball, etc..). *(since v3.10)*
 * **[regenerate](#regenerate)** - Regenerate health
 * **[ride-mob](#ride-mob)** - Ride a mob
 * **[shear](#shear)** - Shear a sheep
 * **[smelt](#smelt)** - Smelt an item in a furnace
 * **[tame](#tame)** - Tame a pet (Ocelot/Wolf)

## External Quest Type (76)
 * **AdvancedEnchantments**
   * **[advancedenchantments_enchant]()** - Adding a custom enchant to an item.
 * **ASkyBlock**
   * **[askyblock_create_island]()** - Creating an island.
   * **[askyblock_warp]()** - When a player creates a warp.
 * **AuctionHouse by Kludge**
   * **[auctionhouse_kludge_list]()** - Listing an item on the auction house.
   * **[auctionhouse_kludge_sell]()** - Successfully selling an item on the auction house.
   * **[auctionhouse_kludge_buy]()** - Buying an item from the auction house.
   * **[auctionhouse_kludge_profit]()** - Making x money from selling.
   * **[auctionhouse_kludge_spend]()** - Spending x money on the auction house.
 * **AutoSell** - Since v3.2.1
   * **[autosell_break]()** - Alternative to block_break when autosell is applied (autosell breaks the normal quest).
 * **BedWars1058**
   * **[bedwars1058_break_beds]()** - Breaking the beds of other teams.
   * **[bedwars1058_kill_players]()** - Killing opponents.
   * **[bedwars1058_play_games]()** - Playing BedWars games.
   * **[bedwars1058_buy_items]()** - Buying items from the shop.
   * **[bedwars1058_buy_upgrades]()** - Buying team upgrades from the shop.
 * **Benzimmer's KOTH**
   * **[koth_capture]()** - Capture for X seconds (time in seconds is progress).
   * **[koth_win_cap]()** - Win the capture of a point.
 * **[BuildBattle by Tigerpanzer](https://www.spigotmc.org/resources/44703/)**
   * **[buildbattle_join]()** - Join a game.
   * **[buildbattle_play]()** - Triggered for every player when a game starts.
   * **[buildbattle_finish]()** - Triggered for every player when a game finishes.
 * **ChatReaction**
   * **[chatreaction_win]()** - Winning chat reaction games (repeat/unscramble).
 * **ChestShop**
   * **[chestshop_buy]()** - Buying items from a player's chest shop.
   * **[chestshop_sell]()** - Selling items to another player via a chest shop.
   * **[chestshop_spend]()** - Spending money at a chest shop.
   * **[chestshop_profit]()** - Making money from a chest shop.
   * **[chestshop_create]()** - Placing/creating a chest shop.
   * **[chestshop_destroy]()** - Destroying a chest shop.
 * **Citizens**
   * **[citizens_click]()** - Clicking a citizens NPC.
 * **Clans**
   * **[clans_create]()** - Creating a clan.
   * **[clans_join]()** - Joining a clan.
 * **CrateReloaded**
   * **[cratereloaded_open]()** - Opening a crate.
 * **CratesPlus**
   * **[cratesplus_open]()** - Opening a crate.
 * **CrazyCrates**
   * **[crazycrates_open]()** - Opening a crate.
 * **CrazyEnvoy**
   * **[crazyenvoy_use_flare]()** - Using a flare to start an envoy.
   * **[crazyenvoy_open_envoy]()** - Opening an envoy crate/drop.
 * **DiscordMinecraft**
   * **[discordminecraft_link]()** - Linking your Discord account with Minecraft.
 * **FactionsUUID**
   * **[~~factionsuuid_kill_enemy~~]()** - **Disabled due to name issues**
 * **Jobs**
   * **[jobs_join]()** - Joining a job.
   * **[jobs_gain_exp]()** - Gaining experience from working.
   * **[jobs_level_up]()** - Leveling up.
 * **KoTH (King of The Hill)**
   * **[koth_win_cap]** - Win a KoTH and be the capping player.
   * **[koth_capture]** - Capture a KoTH for X seconds (increments on time).
 * **MoneyHunters**
   * **[moneyhunters_level_up]()** - Leveling up.
   * **[moneyhunters_gain_exp]()** - Gaining experience from working.
 * **MythicMobs**
   * **[mythicmobs_kill_mob]()** - Killing a MythicMobs mob.
 * **NuVotifier**
   * **[votifier_vote]()** - Voting.
 * **PlaceholderAPI**
   * **[placeholderapi_match_{placeholder}]()** - The variable must match what is resolved from the placeholder.
   * **[placeholderapi_integer_{placeholder}]()** - The number resolved from the placeholder will be set to the progress.
 * **PlotSquared**
   * **[plotsquared_claim]()** - Claim a PlotSquared plot.
   * **[plotsquared_visit]()** - Visit a player's plot.
   * **[plotsquared_trust_player]()** - Trust another player.
   * **[plotsquared_become_trusted]()** - Become a trusted player (must be online).
   * **[plotsquared_rate]()** - Rate a player's plot.
   * **[plotsquared_teleport]()** - Teleport to a player's plot.
 * **ProCosmetics**
   * **[procosmetics_buy_cosmetic]()** - Buying cosmetics from ProCosmetics.
   * **[procosmetics_buy_treasure]()** - Buying treasures from ProCosmetics.
   * **[procosmetics_open_treasure]()** - Opening treasures from ProCosmetics.
 * **Shopkeepers** (Since v3.2)
   * **[skopkeepers_trade]()** - Trade an item with a shopkeeper.
   * **[skopkeepers_open]()** - Open a shopkeeper's GUI.
 * **[SkillAPI](https://www.spigotmc.org/resources/skillapi.4824/)** (Since v3.2)
   * **[skillapi_damage]()** - Damage someone with a skill.
   * **[skillapi_combo]()** - Get an x hit combo (combo length is progress).
   * **[skillapi_upgrade]()** - Upgrade a skill.
   * **[skillapi_unlock]()** - Unlock a skill.
   * **[skillapi_loose_mana]()** - When you loose mana for any reason.
   * **[skillapi_reach_level]()** - When you reach x level (level is the progress).
   * **[skillapi_change_class]()** - When you change your class.
 * **StrikePractice**
   * **[strikepractice_host_events]()** - Hosting an event for others to play.
   * **[strikepractice_play_games]()** - Playing matches.
   * **[strikepractice_play_bot_games]()** - Playing matches against the bot.
   * **[strikepractice_win_games]()** - Winning matches.
   * **[strikepractice_win_bot_games]()** - Winning matches against the bot.
   * **[strikepractice_lose_games]()** - Losing matches.
 * **SuperiorSkyblock2**
   * **[superiorskyblock2_create]()** - Creating an island.
   * **[superiorskyblock2_join]()** - Joining a player's island.
   * **[superiorskyblock2_upgrade]()** - Purchasing an island upgrade.
 * **TokenEnchant**
   * **[tokenenchant_gain]()** - Gain tokens.
   * **[tokenenchant_enchant]()** - Enchant an item.
 * **uSkyBlock**
   * **[uskyblock_invite]()** - Inviting someone to your island.
   * **[uskyblock_invited]()** - Being invited to an island.
   * **[uskyblock_join]()** - Joining an island.
   * **[uskyblock_island_chat]()** - Talking in the island chat.

***

#### `block-place`
**Triggered:** When a player places a block.<br/><br/>
**Variable:** The block's material.
***

#### `chat`
**Triggered:** When a player sends a message in chat.<br/><br/>
**Variable:** The message sent (lower case)
***

#### `chat-stripped`
**Triggered:** When a player sends a message in chat - stripped from colour codes.<br/><br/>
**Variable:** The message sent (lower case)
***

#### `right-click`
**Triggered:** Whenever a player right clicks.<br/><br/>
**Variable:** none.
***

#### `left-click`
**Triggered:** Whenever a player left clicks.<br/><br/>
**Variable:** none.
***

#### `right-click-block`
**Triggered:** Whenever a player right clicks a block.<br/><br/>
**Variable:** The block's material.
***

#### `left-click-block`
**Triggered:** Whenever a player left clicks a block.<br/><br/>
**Variable:** The block's material.
***

#### `consume`
**Triggered:** Whenever a player consumes (eats) something.<br/><br/>
**Variable:** The item's material.
***

#### `craft`
**Triggered:** Whenever a player crafts an item.<br/><br/>
**Variable:** The crafted item's material.
***

#### `damage-player`
**Triggered:** When a player deals damage to another player.<br/><br/>
**Variable:** none.
***

#### `enchant`
**Triggered:** When a player enchants an item using an enchantment table.<br/><br/>
**Variables:**
  - `root`: The name of the enchantment (see [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html))
  - `level`: The level of the enchantment
  - `cost`: The level cost of enchanting
***

#### `enchant-anvil`
**Triggered:** When a player enchants an item using an anvil.<br/><br/>
**Variables:**
  - `root`: The name of the enchantment (see [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html))
  - `level`: The level of the enchantment
***

#### `enchant-all`
**Triggered:** When a player enchants an item using an enchantment table OR an anvil.<br/><br/>
**Variables:**
  - `root`: The name of the enchantment (see [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html))
  - `level`: The level of the enchantment
***

#### `execute-command`
**Triggered:** When a player issues a server command (cannot be bungee).<br/><br/>
**Variable:**: The command executed (must be lower case).
***

#### `fish`
**Triggered:** When a player catches an item from fishing.<br/><br/>
**Variable:** The item caught from fishing.
***

#### `gain-experience`
**Triggered:** When a player gains exp.<br/><br/>
**Variable:** none.
***

#### `item-break`
**Triggered:** When the item a player is using breaks.<br/><br/>
**Variable:** The item's material.
***

#### `fly`
**Triggered:** When a player flies.<br/>
**Extra Info:** Progression is measured in blocks flown.<br/><br/>
**Variable:** none.
***

#### `glide`
**Triggered:** When a player glides.<br/>
**Extra Info:** Progression is measured in blocks glided.<br/><br/>
**Variable:** none.
***

#### `sneak`
**Triggered:** When a player moves a block sneaking.<br/>
**Extra Info:** Progression is measured in blocks snuck.<br/><br/>
**Variable:** none.
***

#### `walk`
**Triggered:** When a player walks a block.<br/>
**Extra Info:** Progression is measured in blocks walked.<br/><br/>
**Variable:** none.
***

#### `sprint`
**Triggered:** When a player sprints a block.<br/>
**Extra Info:** Progression is measured in blocks walked.<br/><br/>
**Variable:** none.
***

#### `swim`
**Triggered:** When a player swims a block.<br/>
**Extra Info:** Progression is measured in blocks walked.<br/><br/>
**Variable:** none.
***

#### `move`
**Triggered:** When a player moves (basically just counting every other movement quest in one).<br/>
**Extra Info:** Progression is measured in blocks walked.<br/><br/>
**Variable:** none.
***

#### `kill-mob`
**Triggered:** When a player kills a mob.<br/><br/>
**Variable:** The type of mob.
***

#### `kill-player`
**Triggered:** When a player kills another player.<br/><br/>
**Variable:** The name of the killed player.
***

#### `login`
**Triggered:** When a player logs into the server.<br/><br/>
**Variable:** none.
***

#### `milk`
**Triggered:** When a player milks a cow.<br/><br/>
**Variable:** none.
***

#### `playtime`
**Triggered:** Progressed 1 for every second a user is online (done in 5 second chunks, you must enable this in the settings.yml)<br/><br/>
**Variable:** none.
***

#### `throw-projectile`
**Triggered:** When a player throws/shoots a projectile<br/><br/>
**Variable:** The projectile thrown (see [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html)).
***

#### `regenerate`
**Triggered:** When a player regenerates health.<br/><br/>
**Variable:** The reason for regaining health (see [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/EntityRegainHealthEvent.RegainReason.html)).
***

#### `ride-mob`
**Triggered:** When a player rides a mob.<br/><br/>
**Variable:** The type of entity.
***

#### `shear`
**Triggered:** When a player shears a sheep.<br/><br/>
**Variable:** none.
***

#### `smelt`
**Triggered:** When a player smelts an item in a furnace.<br/><br/>
**Variable:** The material of the item received from smelting (e.g, iron_ingot).
***

#### `tame`
**Triggered:** When a player tames a mob.<br/><br/>
**Variable:** The type of entity tamed.
***