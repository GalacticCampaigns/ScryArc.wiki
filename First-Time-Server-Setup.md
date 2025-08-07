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
### Step 2: Review and Customize Your Game Template

The "Starter Campaign" template is designed to be a great starting point, but you should customize it to fit your server perfectly.

1.  **Open the Template Editor:**
    * **Command:** `/config template edit`
    * **Action:** Select the "Starter Campaign" template from the dropdown list.

2.  **The Interactive Form:**
    * This command will open an interactive form (a Discord Modal) where you can customize every aspect of this template, including its name, creation style, channel layout, and default permissions. For a full list of placeholders you can use in channel names, see the [[Available Placeholders|Placeholders]] guide.

---
### Step 3: Configure Player & Role Management

This is a critical server-wide decision. You must decide how Scryarc will manage player permissions for all games created on your server.

* **Command:** `/config roles`
* **Your Two Choices:**
    1.  **Auto-Create Roles (Recommended):** Use `/config roles enable_creation True`. With this setting, Scryarc will create a new, unique role for each game (e.g., `@GAME: The Dragon's Hoard`). GMs will then manage their players by assigning this single role. This is the cleanest and easiest method. You can also set a custom naming convention with `/config roles set_naming_template`.
    2.  **Individual Permissions:** Use `/config roles enable_creation False`. With this setting, Scryarc will *not* create any roles. Instead, it will manage players by applying permission overwrites for each individual user on every game channel. This offers more granularity but can be more difficult to manage.

---
### Step 4: Set Your Game Creation Mode

The final step is to decide who is allowed to use your templates to create games.

* **Command:** `/config mode`
* **Choose Your Mode:**
    * `Open`: Any server member can create games.
    * `Role Restricted`: Only members with a specific role can create games.
    * `Moderator Approval`: All requests must be approved by your staff.

If you choose `Role Restricted` or `Moderator Approval`, be sure to also use the `/config role` and `/config moderator_channel` commands to complete the setup.

---
### You're All Set!

Your server is now fully configured with a custom game template and a clear policy for player and game creation. Users who meet the criteria you've set can now use the `/new_game` command.

---
### Where to Next?
* See how the template is used from a player's perspective: [[Detailed Guide: /new_game|Detailed Guide: /new_game]]
* Learn about all the administrative commands: [[Detailed Guide: /config|Detailed Guide: /config]]