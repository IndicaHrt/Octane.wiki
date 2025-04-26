# Commands Wiki

Welcome to the Octane Bot Commands Wiki! Below you will find detailed descriptions of each command, including required arguments and their functionality.

## General Commands

### /help
- **Description:** Displays help information for commands.
- **Usage:** `/help`

### /info
- **Description:** Provides information about the bot and its developers.
- **Usage:** `/info`

### /profile [Player]
- **Description:** View player profiles.
- **Usage:** `/profile [Player]`

### /guild
- **Description:** View guild information and settings.
- **Usage:** `/guild`

### /stats [Player]
- **Description:** View detailed vehicle stats.
- **Usage:** `/stats [Player]`

### /leaderboard [XP / Coins / Level]
- **Description:** View the Guild and Global leaderboard, sorted by the provided option. 
- **Usage:** `/leaderboard [XP / Coins / Level]`

### /inventory
- **Description:** View any car parts you have found, and the estimated value.
- **Usage:** `/inventory`

### /phone
- **Description:** Open your phone to access apps like Contacts, Messages, and more. Used to receive messages from NPCs and system.
- **Usage:** `/phone`

### /crew
- **Description:** You can join or create a crew. Crews offer bonuses through the Crew Tokens earned in donations. There are several subcommands to manage crews.
- **Usage:** `/crew <create / settings / list / join / info / leave / disband / kick / promote / demote / donate / upgrade>`

### /job
- **Description:** Similar to a crew, players can also manage their job with the various subcommands below. Players can choose a job, get promoted, and earn more. Businesses coming soon!
- **Usage:** `/job <list / apply / view / info / leave>`

## Economy Commands

### /store
- **Description:** Display available items in the store, with a selector menu to purchase items.
- **Usage:** `/store`

### /dealer
- **Description:** View the available cars to buy at the dealership. 
- **Usage:** `/dealer`

### /work
- **Description:** Engage in work to earn rewards! You also earn XP towards promotions.
- **Cooldown:** 20 minutes
- **Usage:** `/work`

## Rewards Commands

### /daily
- **Description:** Claim your daily reward.
- **Cooldown:** 24 hrs
- **Usage:** `/daily`

### /weekly
- **Description:** View and claim your weekly rewards.
- **Cooldown:** 7 days
- **Usage:** `/weekly`

### /lottery [Count]
- **Description:** Spin the prize wheel to win prizes! Requires Lucky Tokens.
- **Usage:** `/lottery <TokenCount>`

### /junkyard
- **Description:** Use your Junkyard pass to enter and search for usable parts. Mostly returns scrap parts
- **Usage:** `/junkyard`

### /scrap
- **Description:** Scrap any unusable car parts for coins!
- **Usage:** `/scrap`

### /feast
- **Description:** Use supply coupons to do runs for Feast Supplies. The run time and amount of feast supplies rewarded depends on the type of coupon. Players may have up to 3 supply runs going at a time. Feast Supplies are used at the /shrine for player bonuses, pray to the car gods to receive blessings!
- **Usage:** `/feast`

### /shrine
- **Description:** Visit your shrine to view active blessings, and acquire new ones. Players can have a maximum of 5 blessings, each draw will go to the first available/unlocked slot. You may lock blessings you want to keep, to build the Shrine how you want. Blessing stats will increase as the shrine levels up.
- **Note:** Re-use the command after locking a slot to prevent blessings from being overwritten! Due to the way the data is cached, in some cases locking a slot and then pressing Get Blessing, will replace the locked slot anyways. To prevent this, use the command again to see the refreshed lock state.
- **Usage:** `/shrine`

### /challenges
- **Description:** Track the progress of your Daily and Starter challenges here. Daily challenges reward every 24 hours. More challenges to come!
- **Usage:** `/challenges`

## Racing Commands

### /race
- **Description:** Challenge AI vehicles to a street race. Win to earn rewards.
- **Usage:** `/race`

### /garage
- **Description:** View your stored cars and their stats.
- **Usage:** `/garage`

### /practice <Player>
- **Description:** Practice race against another player. This does not give rewards and can be done anytime.
- **Usage:** `/practice <Player>`

### /refuel
- **Description:** Refuel your active vehicle completely.
- **Cooldown:** 10 minutes
- **Usage:** `/refuel`

### /upgrade
- **Description:** Upgrade your active vehicle with usable parts found in the junkyard.
- **Usage:** `/upgrade <Part Name>`

## Misc Commands

### /settings <levelupmessages / levelupchannel / allowedchannels>
- **Description:** Customize settings for your guild.
- **Permissions:** Guild Admin
- **Usage:** `/settings <Option> <Value>`

### /start
- **Description:** Start your adventure with Octane!
- **Usage:** `/start`

### /top
- **Description:** View the top guilds.
- **Usage:** `/top <XP / Coins>`

### /group
- **Description:** Create a small group with a friend to race together against AI.
- **Usage:** `/group <invite> <Player>` 

Each command may have additional subcommands and options, detailed further in specific command sections or sub-pages.
