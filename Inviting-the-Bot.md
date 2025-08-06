# Inviting the Bot

Adding Scryarc to your server is the first step to automating your campaign setup. This guide will provide you with the necessary links and explain the permissions the bot needs to function correctly.

---
### The Quick & Easy Invite

This link is pre-configured with the recommended permissions for Scryarc to operate flawlessly. For most users, this is the only link you will need.

**[➡️ Click here to invite Scryarc to your server!](https://discord.com/oauth2/authorize?client_id=1402363837637988488&permissions=275146427408&integration_type=0&scope=bot+applications.commands)**

*(Note: The link requests `Administrator` permission because it is the simplest way to ensure the bot can manage all the channels and roles it needs to create without running into complex permission issues.)*

---
### Manual Setup (For Advanced Admins)

If you prefer to grant granular permissions instead of Administrator, you can generate your own invite link.

1.  Go to the Discord Developer Portal and select your Scryarc application.
2.  Navigate to the **OAuth2** tab, then **URL Generator**.
3.  In the "Scopes" box, check **`bot`** and **`applications.commands`**.
4.  A "Bot Permissions" box will appear below. Check the following permissions:
    * **Manage Channels:** *Required* to create, edit, and delete the game channels and categories.
    * **Manage Roles:** *Required* to create the game-specific role and assign it to the GM.
    * **Read Messages/View Channels:** *Required* for the bot to see commands and channels.
    * **Send Messages:** *Required* to send all confirmations, approval requests, and other messages.
    * **Send Messages in Threads:** *Required* for potential future features.
    * **Embed Links:** *Required* for displaying information in a clean, formatted way.
    * **Read Message History:** *Required* for the PbP Activity Tracker feature.
5.  Copy the generated URL at the bottom and use it to invite the bot.

---
### Troubleshooting

**"I invited the bot, but I don't see its slash commands when I type `/`."**
> This usually means the bot was invited without the `applications.commands` scope. You will need to kick the bot from your server and re-invite it using the correct link provided above.

**"Scryarc gives me a 'Missing Permissions' error when I try to run a command."**
> This can happen for two reasons:
> 1.  The bot was invited without the necessary permissions. Please re-invite it using the recommended link.
> 2.  The `Scryarc` role in your server's role list is positioned below other roles that are denying its permissions. Go to `Server Settings > Roles` and drag the `Scryarc` role up higher in the list, especially above any player or general member roles.

---
### Where to Next?
* Once Scryarc is in your server, it's time to get it configured! Head to the **[[First Time Server Setup]]** guide.