# First Time Server Setup

Welcome, Administrator! Once Scryarc has been invited to your server, your first step is to configure it to match your community's needs.

Under its new architecture, Scryarc is a powerful **Game Template Engine**. This means that instead of setting many individual global options, your primary setup task is to review and customize the default "blueprint" that Scryarc will use to create new game spaces.

---
### Step 1: The First Command & Automatic Template Creation

The first time you run any `/config` command on a new server, Scryarc will automatically perform its initial setup. This includes creating a versatile, pre-loaded template named **"Starter Campaign"**.

To begin, simply view the current configuration:
* **Command:** `/config view`

This will confirm that the bot is active and has created your first template.

---
### Step 2: Review and Customize Your Template

The "Starter Campaign" template is designed to be a great starting point, but you should customize it to fit your server perfectly.

1.  **Open the Template Editor:**
    * **Command:** `/config template edit`
    * **Action:** Select the "Starter Campaign" template from the dropdown list.

2.  **The Interactive Form:**
    * This command will open an interactive form (a Discord Modal) where you can customize every aspect of this template, including:
        * **Template Name & Description:** Rename it to something that makes sense for your community.
        * **Creation Style:** Decide if this template should create a new category for each game or place channels in an existing one.
        * **Channel Layout:** Add, remove, or rename the default channels. When customizing channel names, you can use placeholders to dynamically insert information. For a full list of options, see the [[Available Placeholders|Available Placeholders]] guide.
        * **Permissions & Tags:** For each channel in the template, you can set default permissions for roles and pre-define tags for any forum channels.

This template will now serve as the default blueprint for new games on your server.

---
### Step 3: Set Your Game Creation Mode

The final step is to decide who is allowed to use these templates to create games. This is one of the few server-wide settings.

* **Command:** `/config mode`
* **Choose Your Mode:**
    * `Open`: Any server member can create games using your templates.
    * `Role Restricted`: Only members with a specific role can create games.
    * `Moderator Approval`: Anyone can request a game, but it must be approved by your staff.

If you choose `Role Restricted` or `Moderator Approval`, be sure to also use the `/config role` and `/config moderator_channel` commands to complete the setup.

---
### You're All Set!

Your server is now fully configured with a custom game template, and your moderation rules are in place. Users who meet the criteria you've set can now use the `/new_game` command to create their campaigns based on the blueprints you designed.

---
### Where to Next?
* See how the template is used from a player's perspective: [[Detailed Guide: /new_game|Detailed Guide: /new_game]]
* Learn about all the administrative commands: [[Detailed Guide: /config|Detailed Guide: /config]]