# The Moderator Approval Queue

The Moderator Approval Queue is Scryarc's most secure and controlled game creation mode, designed specifically for large or public TTRPG communities. It creates a vital checkpoint, ensuring that server staff have the final say on all new campaigns created on the server. This prevents spam, maintains quality control, and gives administrators a complete overview of all new game requests.

---
### How It Works: An Overview

Instead of creating game channels instantly, this mode turns the `/new_game` command into a request system.

1.  A user submits a game request using the `/new_game` command.
2.  Scryarc logs the request and posts an interactive message with "Approve" and "Deny" buttons into a private moderator channel.
3.  A moderator reviews the request and clicks one of the buttons.
4.  Scryarc performs the required action (creating the game or denying it) and notifies the original user of the outcome.

---
### Setup Guide

To use this feature, an administrator must configure two settings.

#### **Step 1: Enable Approval Mode**
You must set the server's game creation mode to `approval`.
* **Command:** `/config mode type: Moderator Approval (Requires approval)`
* **Effect:** This tells Scryarc to stop creating games instantly and instead use the queue system.

#### **Step 2: Set the Moderator Channel**
You must designate a channel where the approval requests will be sent. This channel should only be visible to your moderation team.
* **Command:** `/config moderator_channel channel: <#your-mod-channel>`
* **Effect:** Scryarc will now post all new game requests to this channel for review.

---
### The Workflow in Detail

#### **For the User Requesting a Game**
1.  The user runs `/new_game` and fills out the form with their campaign details as usual.
2.  After submitting, they receive a private (ephemeral) confirmation message: "✅ Your game creation request has been submitted for moderator approval. You will be notified when a decision is made.".
3.  The user's request is saved to the `game_approval_requests` table in the database with a status of 'pending'.

#### **For the Moderation Team**
1.  A new message appears in the configured moderator channel. This message is an embed containing all the details from the user's request, with two buttons below it.
2.  A moderator with `Administrator` or `Manage Guild` permissions can click a button.

* **If a moderator clicks `✅ Approve`:**
    * Scryarc creates the game channels and roles as requested.
    * The original approval message is updated: the buttons are removed, the embed color turns green, and it is marked as "Approved by [Moderator's Name]".
    * The original requester receives a DM notifying them that their game was approved and includes a link to their new channel.
    * The request's status is updated to 'approved' in the database.
    * An audit event for the approval is logged.

* **If a moderator clicks `❌ Deny`:**
    * No channels are created.
    * The original approval message is updated: the buttons are removed, the embed color turns red, and it is marked as "Denied by [Moderator's Name]".
    * The original requester receives a DM notifying them that their game was denied.
    * The request's status is updated to 'denied' in the database.
    * An audit event for the denial is logged.

---
### Where to Next?
* For more details on the main command, see the **[[Detailed Guide: /new_game]]**.
* To learn about all admin commands, visit the **[[Detailed Guide: /config]]**.