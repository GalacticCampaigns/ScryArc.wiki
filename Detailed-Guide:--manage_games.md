# Detailed Guide: /manage_games

The `/manage_games` command is a powerful dashboard for viewing and managing all games created by Scryarc on your server. It includes a suite of commands for server administrators and specific tools for Game Masters to manage their own campaigns.

---
### GM Commands (Available to GMs for their own games)

#### **`/game players`**
This command allows a GM to manage the player roster for their games after creation.

* **`add`**: Opens a prompt to select one of your games and a user to add. Scryarc automatically handles the permissions, either by assigning the game's specific role or by granting the user individual channel permissions, depending on how the server is configured.
* **`remove`**: Opens a prompt to select one of your games and a user to remove. The command is "smart" and will automatically either remove the game's role from the user or remove their individual permission overwrites from all game channels.

#### **`/game link_external`**
* **Description:** This command allows you to create a link between your Scryarc-managed game and a game in another service (like RPG Sage).
* **Usage:** You first select your Scryarc game from a dropdown list. You will then be prompted to select the external bot from a second dropdown list that is automatically populated with all the bots on your server. Finally, a form will ask you to provide the unique ID of your game on that platform. This is crucial for enabling future cross-bot integrations.

---
### Administrator Dashboard

Only members with the `Administrator` permission can use these commands on any game on the server.

#### **View Game Details**
* **Description:** Provides a complete overview of a specific game, including its name, the currently assigned GM(s), its status, and a link to its channel.

#### **Edit Game Details**
* **Description:** Opens a form allowing you to edit the core details of a game after it has been created (e.g., to fix a typo in the name).

#### **Re-assign GM**
* **Description:** Allows you to transfer ownership or add/remove GMs from a game.

#### **Force Archive**
* **Description:** Manually archives any game on the server.

#### **Delete Game**
* **Description:** Permanently and irreversibly deletes a game's channels and its database record. **This action cannot be undone.**

---
### Where to Next?
* Need to understand the full configuration suite? See the [[Detailed Guide: /config|Detailed Guide: /config]].
* Want to know more about premium features? Check out our [[Free vs. Premium Tiers|Free vs. Premium Tiers]].