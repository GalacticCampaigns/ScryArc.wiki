# Detailed Guide: /manage_games (Premium)

**Note:** `/manage_games` is a premium feature.

The `/manage_games` command is a powerful, administrator-only dashboard for viewing and managing all games created by Scryarc on your server. It provides a central hub for moderators to perform essential administrative tasks, correct errors, and maintain the health of the game roster.

---
### How to Use the Command

To access the dashboard, simply type `/manage_games`. The bot will respond with an interactive message (likely an embed with buttons or a dropdown menu) that allows you to select a game and an action to perform.

Only members with the `Administrator` permission can use this command.

---
### Available Actions

The management dashboard allows you to perform several key actions on any game, whether it's active or archived.

#### **View Game Details**
* **Description:** Provides a complete overview of a specific game, including its name, the currently assigned GM, its status (active, archived, pending), the date it was created, and a link to its channel.
* **Use Case:** Quickly get all the relevant information about a game without having to find its channel manually.

#### **Edit Game Details**
* **Description:** Opens a form allowing you to edit the core details of a game after it has been created.
* **Editable Fields:**
    * `Game Name`
    * `Game System`
    * `Description`
* **Use Case:** This is perfect for correcting a typo in a game's name or updating the description without having to recreate the entire game.

#### **Re-assign GM**
* **Description:** Allows you to transfer ownership of a game from one user to another.
* **How it Works:** You will be prompted to select a new user who will be granted all Game Master permissions for that game's channels. The old GM's special permissions will be removed.
* **Use Case:** Indispensable for when a GM has to step down from their game and another user needs to take over.

#### **Force Archive**
* **Description:** Manually archives a game. This is the administrative equivalent of the `/archive_game` command.
* **Use Case:** Cleaning up games that a GM has abandoned but forgotten to archive themselves. This helps keep your active game count accurate.

#### **Delete Game**
* **Description:** Permanently and irreversibly deletes a game.
* **WARNING:** This action is destructive. It will delete the game's dedicated channels from your Discord server and remove its corresponding record from Scryarc's database. This action cannot be undone.
* **Use Case:** Completely removing a game that was created in error or is no longer needed for archival purposes.

---
### Where to Next?
* Need to understand the full configuration suite? See the **[[Detailed Guide: /config]]**.
* Want to know more about premium features? Check out our **[[Free vs. Premium Tiers]]** page.