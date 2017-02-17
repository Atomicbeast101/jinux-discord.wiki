Jinux can be easily configured through the configuration file named 'config.ini' which can be found in the root folder.

### Jinux
#### Channel
ID of the channel where Jinux will post its notifications. Messages inflicted by commands will ignore this setting and will be posted in the same channel where the command was given.

#### Character
The command character Jinux will listen to (- by default). If set to / Jinux will listen to /help rather than -help. This setting can be used to make Jinux work nicely alongside other bots.

#### Client_ID
Client ID of the bot. This value can be found on the Discord developers page under My Apps > "Bot name" > App Details. The Client ID is necessary to recognize @mentions for the conversation feature.

#### Logging
This can be set to on/off, yes/no, true/false or 1/0. When enabled Jinux will log all actions taken to jinux.log.

#### Playing
Text that which appear underneath the name of the bot in the user list within Discord.

#### Token
Token of the bot. This value can be found on the Discord developers page under My Apps > "Bot name" > App Bot User. Remember to keep this value to yourself because it's the authentication key for the bot.

### Twitch
#### Channel
ID of the channel where Jinux will post the Twitch livestream notifications. When left empty the channel set in the [Jinux] section will used instead.

#### Enabled
Whether the Twitch function is enabled or not. This can be set to on/off, yes/no, true/false or 1/0.

#### Interval
How long Jinux will wait between checks for live channels in seconds. Lowering this value will put more load on the server but will decrease the time it takes for Jinux to notice it when someone goes live and vice versa.

#### Users
The Twitch usernames Jinux will check seperated by a comma eg "streamer1,streamer2,streamer3". Note that Jinux has the "twitch add" command do set this for you.

### Functions
A list of miscellaneous functions that Jinux has. Each individual function can either be enabled or disabled by setting it to on or off *(yes/no, true/false or 1/0 is also possible)*.