# Private API Documentation

This document outlines the private, backend-to-backend REST API for Scryarc. This API allows other trusted, authenticated applications to programmatically interact with Scryarc's features, such as creating games, managing players, and retrieving server information.

---
### **Authentication**

All requests to the Scryarc API must be authenticated using a secret API Key. The key must be included in the `Authorization` header of every request, prefixed with `Bearer `.

Requests made without a valid API key will be rejected with a `401 Unauthorized` status code.

```http
GET /api/v1/games HTTP/1.1
Host: your-scryarc-api-domain.com
Authorization: Bearer YOUR_SECRET_API_KEY_HERE
```

---
### **Base URL**

All API endpoints are relative to the following base URL:
`https://your-scryarc-api-domain.com/api/v1`

---
### **Data Objects**

All data is sent and received in **JSON** format. Below are the primary data objects used in the API.

#### The Game Object
Represents a single TTRPG campaign managed by Scryarc.

| Field | Type | Description |
| :--- | :--- | :--- |
| `gameId` | integer | The unique identifier for the game. |
| `guildId` | string | The Discord Guild (Server) ID where the game exists. |
| `gameName`| string | The user-provided name of the campaign. |
| `status` | string | The current status of the game. Can be `active`, `archived`, or `pending_approval`. |
| `access` | string | The visibility of the game. Can be `Public` or `Private`. |
| `templateId`| integer | The ID of the Game Template used to create this game. |
| `channels`| array | An array of Channel objects associated with this game. |
| `gms` | array | An array of Discord User IDs for the Game Masters. |
| `players` | array | An array of Discord User IDs for the players. |
| `createdAt` | ISO 8601 string | The timestamp when the game was created. |

#### The ServerConfig Object
Represents the configuration for a specific Discord server.

| Field | Type | Description |
| :--- | :--- | :--- |
| `guildId` | string | The Discord Guild (Server) ID. |
| `tierLevel` | integer | The premium tier level of the server (e.g., `0` for Free, `1` for Premium). |
| `gameCreationMode` | string | The configured mode for game creation (`open`, `role_restricted`, or `approval`). |
| `moderatorChannelId`| string | The ID of the channel for moderator notifications, if configured. |

---
## **Endpoints**

### **Games**

The Games resource allows you to manage the lifecycle of campaigns.

#### `POST /games`
Creates a new game on a server. The request body must contain all the necessary information to create the game. This endpoint triggers the full game creation logic, including the moderator approval workflow if the server is configured for it.

* **Request Body:**
    ```json
    {
      "guildId": "876543210987654321",
      "templateId": 1,
      "gameName": "The Sunless Citadel",
      "access": "Private",
      "gms": ["123456789012345678", "234567890123456789"],
      "players": ["345678901234567890"],
      "options": {
        "system": "D&D 5e",
        "description": "A classic adventure into a ruined fortress."
      }
    }
    ```
* **Successful Response (201 Created):**
    ```json
    {
      "status": "success",
      "message": "Game 'The Sunless Citadel' is being created.",
      "gameId": 118
    }
    ```

#### `GET /games/{gameId}`
Retrieves detailed information about a specific game.

* **Successful Response (200 OK):**
    ```json
    {
      "gameId": 118,
      "gameName": "The Sunless Citadel",
      "status": "active",
      "access": "Private",
      "templateId": 1,
      "guildId": "876543210987654321",
      "channels": [
        {
          "id": "987654321098765432",
          "name": "ooc-chat",
          "type": "Text"
        },
        {
          "id": "987654321098765433",
          "name": "character-sheets",
          "type": "Forum"
        }
      ],
      "gms": ["123456789012345678", "234567890123456789"],
      "players": ["345678901234567890"],
      "createdAt": "2025-08-07T18:40:00.000Z"
    }
    ```

#### `PATCH /games/{gameId}/archive`
Archives a specific game, changing its status to `archived`.

* **Request Body:** (Empty)
* **Successful Response (200 OK):**
    ```json
    {
      "status": "success",
      "message": "Game ID 118 has been successfully archived."
    }
    ```

### **Channels**

The Channels resource allows for dynamic creation and deletion of channels within an existing game.

#### `POST /games/{gameId}/channels`
Creates a new, temporary channel within a game's category. This is ideal for creating private scene channels on the fly.

* **Request Body:**
    ```json
    {
      "name": "private-scene-with-the-king",
      "type": "Text",
      "topic": "A secret meeting in the throne room.",
      "usersWithAccess": ["123456789012345678", "345678901234567890"]
    }
    ```
* **Successful Response (201 Created):**
    ```json
    {
      "status": "success",
      "channelId": "987654321098765434",
      "message": "Channel 'private-scene-with-the-king' created successfully."
    }
    ```

#### `DELETE /channels/{channelId}`
Deletes a channel. For security, this endpoint is restricted to only deleting channels that were previously created via the API.

* **Request Body:** (Empty)
* **Successful Response (204 No Content):** (No response body)