# Webfon for Google Tag Manager

A Google Tag Manager tag that adds [Webfon](https://webfon.io) to your site: your visitors call your team and
your AI agent from the browser by voice or video, and chat with them.

1. In Google Tag Manager, **Templates › Tag Templates › Search Gallery**, find **Webfon** and add it
   to your workspace.
2. **Tags › New › Tag Configuration › Webfon**. Enter your provider's ID, from the Webfon admin
   panel (**Providers**).
3. **Triggering:** **Initialization - All Pages**, or the pages you want it on.
4. **Submit** to publish.

In the Webfon admin panel, the provider's **Domain** must be your site's address.

## Events

The tag pushes the widget's events to the data layer. Use them with a **Custom Event** trigger and
**Data Layer Variables**, e.g. a GA4 conversion on `webfon_conversation_started`.

| Event | Fields |
|---|---|
| `webfon_open`, `webfon_close` | none |
| `webfon_login` | `method` |
| `webfon_logout` | none |
| `webfon_conversation_started` | `conversation_id` |
| `webfon_call_answered` | `call_id`, `initiator` |
| `webfon_call_ended` | `call_id`, `initiator`, `duration` |
| `webfon_message` | `message_id`, `sender_type` (never the message's text) |

When the page sets its own `window.WebfonConfig`, the tag keeps it, and the page's own callbacks run
instead of these.

Setup guide: [docs.webfon.io/integrations/gtm](https://docs.webfon.io/integrations/gtm). Questions and
bugs: this repository's Issues.
