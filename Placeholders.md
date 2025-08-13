# Available Placeholders

Placeholders are special tags you can use in certain configuration fields, like the **Channel Naming Template** (set via `/config modify naming_template:`), to have Scryarc dynamically insert information about a game when it's created. This allows you to create highly organized and informative channel names, channel topics, and other dynamic content.

Here is the complete list of all available placeholders.

---
### **Game Information**

| Placeholder | Example Output | Description |
| :--- | :--- | :--- |
| `{GameName}` | `the-dragon-heist` | The name of the game, provided by the user. |
| `{GamePrefix}` | `tdh` | The 2-4 character prefix for the game, derived from the game name. |
| `{GameSystem}` | `dnd-5e` | The TTRPG system being used (e.g., "D&D 5e"). |
| `{GameID}` | `117` | The unique, auto-incrementing ID for the game from Scryarc's database. |
| `{Privacy}` | `private` | Indicates if the game was created as `public` or `private`. |

---
### **User Information**

| Placeholder | Example Output | Description |
| :--- | :--- | :--- |
| `{GMName}` | `Dave` | The server display name of the user who created the game. Can contain special characters. |
| `{GMUsername}` | `dave` | The GM's Discord username (before the discriminator). More consistent for naming. |
| `{GMUserID}` | `123456789012345678` | The GM's unique Discord ID. |

---
### **Date & Time**
*(Based on the game's creation date or current date if not applicable)*

| Placeholder | Example Output | Description |
| :--- | :--- | :--- |
| `{YYYY}` | `2025` | The full 4-digit year. |
| `{YY}` | `25` | The 2-digit year. |
| `{MM}` | `08` | The 2-digit month (01-12). |
| `{DD}` | `06` | The 2-digit day of the month. |

---
### **Where to Next?**
* Learn how to use these placeholders to configure your server: [[Detailed Guide: /config|Detailed Guide: /config]]