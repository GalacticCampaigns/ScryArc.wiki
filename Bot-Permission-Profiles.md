# Bot Permission Profiles (Premium)

**Note:** Bot Permission Profiles are a premium feature. Free Tier servers are limited to **2** profiles, while Premium Tier servers can create **unlimited** profiles.

---
### What is a Bot Permission Profile?

A Bot Permission Profile is a saved template of permissions that Scryarc can automatically apply to any role—especially other bots—whenever a new game channel is created.

**The Problem It Solves:**
When a new private game channel is created, it's hidden from everyone by default. This means you would typically have to go into the channel's settings and manually give your server's other bots (like dice rollers, music bots, or character sheet managers) permission to see the channel and send messages. Doing this for every new game is tedious and time-consuming.

**The Scryarc Solution:**
With Bot Permission Profiles, you can do this setup **once**. You tell Scryarc, "Create a profile for `@Avrae` and give it `Send Messages` and `Read Message History` permissions." From that point on, every time a new game is created, Scryarc will automatically grant `@Avrae` those exact permissions in the new channel, with no manual intervention required.

---
### How to Manage Profiles

All management is handled through a future expansion of the `/config` command.

#### **Creating a Profile**
* **Command:** `/config bot_profiles add` (as planned in the roadmap)
* **How it Works:** This command will prompt you for two things:
    1.  **The Role:** You will select a role from your server (e.g., `@Dice Maiden`).
    2.  **The Permissions:** You will be given a multi-select menu to choose all the permissions you want that role to have in new game channels.

#### **Viewing Profiles**
* **Command:** `/config permissions`
* **How it Works:** This command will display a list of all the permission profiles you have created for your server, showing which permissions are assigned to each.

---
### Default Profiles

Scryarc comes with two built-in, non-editable permission profiles that can be used for GMs: 'Basic GM' and 'Advanced GM'. Your custom profiles allow you to extend this functionality to any other role on your server.

The permissions you can assign are stored as a list of strings and validated by the bot.

---
### Where to Next?
* Learn about all the admin commands: [[Detailed Guide: /config|Detailed Guide: /config]]
* See how premium features compare: [[Free vs. Premium Tiers|Free vs. Premium Tiers]]