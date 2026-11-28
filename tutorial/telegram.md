# Telegram setup

Connect a Telegram group you administer and choose which conversations appear on your website.

## Connect your group

1. Open [Connect Telegram in the dashboard](https://dash.widgetbot.io/connect/telegram) and sign in. Link the Telegram account that administers your group if it is not already linked.
2. Choose an available plan: **Free**, **Emerald**, or **Business** when launched, then enter your project name, HTTPS website address and billing email. Each tier uses a separate bot. The dashboard shows current availability and available billing intervals; paid prices are confirmed at checkout. Business is coming soon. Enterprise customers use their assigned bot through support.
3. Check the selected plan and the **@bot username** shown in the dashboard, then select **Open Telegram**. Use Telegram's group chooser to add that bot to your group, granting administrator access with permission to delete messages. Return to the dashboard and wait for verification, or select **Check connection**.
4. Confirm the group, choose read-only or interactive chat, and select every topic or only the topics you want to show. Choose whether to show a link to join the Telegram group.
5. Read the publication consent. Selected conversations can become visible to visitors even when the Telegram group is private.
6. Select **Activate Free** to publish on Free, or **Continue with Emerald** / **Continue with Business** to reserve the selected paid connection unpublished for one hour and open checkout. Paid setup stays unpublished with Free limits and no history service until payment is confirmed. After checkout, finish any bot verification or transfer shown in the connection card, then select **Publish widget** when ready. Choose another plan before adding a bot by starting again.
7. Copy the **Embed code** from the overview into your website. Use the generated URL so the widget connects to the instance assigned to your group.

You can select **Unpublish widget** in the group's overview to stop public access. If a setup link expires, select **Start again** to get a new one.


## Change between Free, Emerald and Business

Your project, widget settings and installed embed URL stay the same when the Telegram service changes. The connection card appears in the overview, billing and payment-success pages. These self-service moves apply between Free, Emerald and Business when available. Enterprise and assigned-instance changes are arranged by the WidgetBot team through support.

1. To upgrade from Free, choose an available paid plan and complete checkout. To change an existing paid plan, select **Manage paid plan** to open Stripe in another tab. Return to the dashboard after Stripe confirms the change. To return to Free, cancel the paid subscription; cancellation takes effect at period end. Contact support for externally managed billing. Then, select **Prepare bot transfer** if prompted. The card shows the target plan and its **@bot username**.
2. Select **Add target bot in Telegram**, add it to the same group and grant the requested administrator permissions. Select **Verify target bot** in the dashboard. Keep the current bot until the transfer is complete.
3. After the target bot is verified, a move to Business also shows its assigned full-sync service account. Select **Open target history service**, invite that account to the same group, then select **Check target service**. Free and Emerald do not require that account. Once the target is ready, review the destination and select **Confirm move**. Follow the copy progress. If an invitation expires, select **Get a new invite link**. If the move pauses with an error, select **Retry transfer**.
4. Once complete, check the connection card for the committed service and its history controls. An account invited for the previous service does not automatically join the new one.

The lower-tier connection can keep serving during an upgrade while the new bot awaits verification. The final copy and switch can briefly pause the widget. An effective downgrade pauses the higher-tier service until the target bot is verified. Cancellation takes effect at the end of the paid period; Free then shows the newest 30 messages and disables the paid history service.

Installed widgets resume on the committed service without replacing their iframe URL. Visitors may need to sign in again on that service. If a paid reservation expires without payment, the dashboard guides you through verification of the Free bot before it can be published.

## Free and Emerald history

Emerald stores live and imported message history without the Free 30-message limit. It does not include MTProto full sync or automatic observation of deletions by Telegram users or other bots. Business and Enterprise provide that capability through their assigned history service.

### Free limits

Free keeps the newest **30 messages**, regardless of age. Live messages and imported messages share this limit. Free includes WidgetBot branding.

Deletions made by Telegram users or other bots sync through the paid history service described below. Free and Emerald cannot observe those deletions, so a message deleted in Telegram can remain in the widget until it is removed from the stored history (or leaves the newest 30 messages on Free).

## Import Telegram Desktop history

For a group **without topics**, export that chat from Telegram Desktop as JSON. In the dashboard's **Telegram connection** card, choose the chat's `result.json` file and select **Import history**. The dashboard shows the import's progress and any error.

Each file may contain up to **5,000 messages** and be at most **5 MiB**. The export must belong to the connected group. Free still keeps only the newest 30 messages across live and imported history. JSON import brings message history, not the local media files included in a Desktop export.

Telegram Desktop exports do not reliably preserve forum topic attribution. JSON import is unavailable for groups with topics; use the paid history service for topic history.

## Optional paid history service

Business and Enterprise include an optional history service for extended history and synchronization through Telegram's MTProto API. The regular bot continues to provide live chat.

In **Telegram connection**, find the assigned service account and select **Open history service**. Invite that account to your Telegram group, then return to the dashboard and wait for its status to show connected. Select **Sync recent history (up to 1,000)** to import the most recent 1,000 messages. Repeating this action refreshes that recent window; it does not step backward through the full archive.

You invite WidgetBot's assigned service account; you do not provide a personal Telegram session, login code or password. If no service account is available, or verification continues to fail, use the dashboard's support page.
