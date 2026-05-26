---
description: Build an n8n workflow that receives TradingView alerts via webhook and forwards them to a Telegram chat.
contentType: tutorial
---

# Send TradingView alerts to Telegram

This tutorial walks you through building a workflow that listens for [TradingView](https://www.tradingview.com/){:target="_blank" .external-link} price alerts and instantly forwards them to a Telegram chat. You'll set up a webhook in n8n, configure TradingView to call it, and send a formatted message to Telegram every time an alert fires.

### What you'll need

- **n8n**: Use [n8n Cloud](/manage-cloud/overview.md) (free trial available) or a [self-hosted instance](/hosting/installation/docker.md) with a publicly accessible URL.
- **TradingView account**: A free account works. To use webhook alerts you need a [TradingView Essential plan or higher](https://www.tradingview.com/pricing/){:target="_blank" .external-link}.
- **Telegram bot token**: Create a bot with [BotFather](https://telegram.me/BotFather){:target="_blank" .external-link} and note the token. Refer to [Telegram credentials](/integrations/builtin/credentials/telegram.md) for step-by-step guidance.
- **Telegram chat ID**: The numeric ID of the chat, channel, or group where you want to receive messages.

### What you'll learn

- How to use the **Webhook** trigger node to receive external HTTP requests
- How to use the **Telegram** node to send formatted messages
- How to use expressions to pass dynamic data between nodes

---

## 1. Create a new workflow

1. Open n8n and select **Create Workflow** from the **Overview** page (or select **Start from Scratch** if it's your first time).
1. Give your workflow a name like `TradingView → Telegram`.

---

## 2. Add the Webhook trigger node

The Webhook trigger listens for incoming HTTP requests from TradingView.

1. Select **Add first step** or press ++tab++ to open the node menu.
1. Search for **Webhook** and select the **Webhook** trigger node to add it to the canvas.
1. In **HTTP Method**, select **POST**.
1. Leave **Path** as the default value (or set a custom path like `tradingview-alert`).
1. Copy the **Webhook URL** displayed at the top of the node — you'll paste this into TradingView later.

/// note | Test URL vs. production URL
n8n shows two URLs: a **Test URL** (active only when you click **Listen for test event**) and a **Production URL** (active when the workflow is activated). Use the test URL while building, then switch to the production URL in TradingView when you're ready to go live.
///

---

## 3. Set up Telegram credentials

Before adding the Telegram node, save your bot token as a credential in n8n.

1. In the left sidebar, select **Credentials**.
1. Select **Add credential** and search for **Telegram**.
1. Paste your bot **Access Token** and select **Save**.

---

## 4. Add the Telegram node

1. Select the **Add node** connector on the Webhook trigger node.
1. Search for **Telegram** and select the **Telegram** node.
1. For **Credential for Telegram API**, select the credential you created in step 3.
1. For **Resource**, select **Message**.
1. For **Operation**, select **Send Message**.
1. In **Chat ID**, enter your Telegram chat ID.

??? explanation "How to find your Telegram chat ID..."
    The easiest way is to forward any message to the [@userinfobot](https://telegram.me/userinfobot){:target="_blank" .external-link} bot, which replies with your user ID. For a group or channel, add [@RawDataBot](https://telegram.me/RawDataBot){:target="_blank" .external-link} to the chat — it will print the chat ID. Channel IDs are negative numbers that start with `-100`.

---

## 5. Build the message text

Format the Telegram message using data from the TradingView alert payload.

1. In the **Text** field of the Telegram node, select the **Expression** tab.
1. Enter an expression that reads fields from the incoming webhook body. TradingView sends alert data in the request body as plain text or JSON depending on your alert message template. A good starting point:

```
📈 TradingView Alert

Symbol: {{ $json.body.ticker }}
Price: {{ $json.body.price }}
Message: {{ $json.body.message }}
Time: {{ $now.toISO() }}
```

/// note | Match your TradingView alert message template
The field names above (`ticker`, `price`, `message`) must match what you send in the TradingView **Message** field. See step 6 for the recommended JSON template.
///

---

## 6. Configure the TradingView alert

Now point TradingView at your n8n webhook.

1. In TradingView, open a chart for any instrument.
1. Select the **Alert** icon (clock) in the right toolbar or press ++alt+a++.
1. Configure your alert conditions (for example: price crosses above a moving average).
1. Scroll to **Notifications**, enable **Webhook URL**, and paste your n8n webhook URL.
1. In the **Message** field, enter a JSON payload that matches the expression you built in step 5:

```json
{
	"ticker": "{{ticker}}",
	"price": "{{close}}",
	"message": "{{strategy.order.action}} triggered at {{close}}"
}
```

??? explanation "TradingView alert placeholders..."
    TradingView supports dynamic placeholders inside alert messages: `{{ticker}}` for the symbol, `{{close}}` for the closing price, `{{time}}` for the alert time, and more. Refer to the [TradingView alert message variables](https://www.tradingview.com/support/solutions/43000531021/){:target="_blank" .external-link} documentation for the full list.

1. Select **Create** to save the alert.

---

## 7. Test the workflow

1. Back in n8n, open the Webhook node and select **Listen for test event**.
1. Trigger the alert manually in TradingView (create a temporary alert with an immediate condition, or use **Test notification** in the Notifications settings if your plan includes it).
1. n8n receives the request and highlights the node green. Select the Webhook node to inspect the incoming data and confirm the field names match your expression.
1. Select **Execute workflow** to run the full workflow and verify that a message arrives in your Telegram chat.

---

## 8. Activate the workflow

Once everything works in testing, go live:

1. Close the node details view to return to the canvas.
1. Toggle the **Inactive** switch at the top of the page to **Active**.
1. In TradingView, update your alert's webhook URL to the **Production URL** from the Webhook node (if you used the test URL during development).

From now on, every time the TradingView alert fires, n8n receives the data and sends a Telegram message automatically.

---

## Congratulations!

You've built an automated workflow that bridges TradingView and Telegram. Whenever a price alert fires, you receive an instant notification. You've practiced using the Webhook trigger to accept external data, built dynamic message content with expressions, and sent formatted messages using the Telegram node.

## Next steps

- Add a [Filter node](/integrations/builtin/core-nodes/n8n-nodes-base.filter.md) to only forward alerts that meet additional conditions (for example, only bullish signals).
- Store alerts in a [Google Sheets](/integrations/builtin/app-nodes/n8n-nodes-base.googlesheets/index.md) or [Airtable](/integrations/builtin/app-nodes/n8n-nodes-base.airtable/index.md) log.
- Explore more [workflow templates](https://n8n.io/workflows/){:target="_blank" .external-link} for trading and notification automation.
- Learn more about [expressions](/code/expressions.md) to build richer, data-driven messages.
