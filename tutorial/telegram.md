# Telegram setup

Connect a Telegram group you administer and choose which conversations appear on your website.

## Connect your group

1. Open [Connect Telegram in the dashboard](https://dash.widgetbot.io/connect/telegram) and sign in. Link the Telegram account that administers your group if it is not already linked.
2. Enter your project name, HTTPS website address and billing email.
3. Select **Open Telegram**. Use Telegram's group chooser to add the shared WidgetBot bot to your group, granting administrator access with permission to delete messages. Return to the dashboard and wait for verification, or select **Check connection**.
4. Confirm the group, choose read-only or interactive chat, and select every topic or only the topics you want to show. Choose whether to show a link to join the Telegram group.
5. Read the publication consent. Selected conversations can become visible to visitors even when the Telegram group is private.
6. Select **Activate Free** to publish on Free, or **Continue with Business** to save the group unpublished and open checkout. After checkout, return to the group's overview and select **Publish widget** when ready.
7. Copy the **Embed code** from the overview into your website. Use the generated URL so the widget connects to the instance assigned to your group.

You can select **Unpublish widget** in the group's overview to stop public access. If a setup link expires, select **Start again** to get a new one.

## Free history

Free keeps the newest **30 messages**, regardless of age. Live messages and imported messages share this limit. Free includes WidgetBot branding.

Deletions made by Telegram users or other bots sync through the paid history service described below. Free cannot observe those deletions, so a message deleted in Telegram can remain in the widget until it leaves the newest 30 messages.

## Import Telegram Desktop history

For a group **without topics**, export that chat from Telegram Desktop as JSON. In the dashboard's **Telegram connection** card, choose the chat's `result.json` file and select **Import history**. The dashboard shows the import's progress and any error.

Each file may contain up to **5,000 messages** and be at most **5 MiB**. The export must belong to the connected group. Free still keeps only the newest 30 messages across live and imported history. JSON import brings message history, not the local media files included in a Desktop export.

Telegram Desktop exports do not reliably preserve forum topic attribution. JSON import is unavailable for groups with topics; use the paid history service for topic history.

## Optional paid history service

Business and Enterprise include an optional history service for extended history and synchronization through Telegram's MTProto API. The regular bot continues to provide live chat.

In **Telegram connection**, find the assigned service account and select **Open history service**. Invite that account to your Telegram group, then return to the dashboard and wait for its status to show connected. Select **Sync recent history (up to 1,000)** to import the most recent 1,000 messages. Repeating this action refreshes that recent window; it does not step backward through the full archive.

You invite WidgetBot's assigned service account; you do not provide a personal Telegram session, login code or password. If no service account is available, or verification continues to fail, use the dashboard's support page.
