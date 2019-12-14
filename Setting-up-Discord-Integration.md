v1.1.0 introduced the long awaited Discord Integration feature, allowing users to get even more out of ezApps!

**The webhook**
***
Discord
* Right click your server --> Settings --> Webhooks
* "Create Webhook"
* Name it "ezApps", and select the channel you want the webhook to post in. _(Note: This channel should be viewable by everyone.)_
* Copy the link given.
***
ezApps
* Admin Navigation --> Settings
* Paste the link you copied into the "Discord Webhook" input.
* "Update Settings"

**The account linking**
* In your file directory, head in "3rdparty" and open "discord.php"
* Head over to [Discord's Developer Portal](https://discordapp.com/developers/applications/)
* "New Application", Name it whatever.
* Copy "Client ID" and "Client Secret"
* In discord.php, paste the Client ID and Client Secret in the given areas. (Line 17 & Line 18)
* Back on the developer portal, click "OAuth2"
* "Add Redirect"
* Paste the EXACT SAME URL you have set in "config.php" in the input field.
* At the end of the URL, add "/3rdparty/discord.php"

Done! Everything should be working successfully now! If you have any questions, ask on our Discord.