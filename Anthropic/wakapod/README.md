# Wakapod

Ask Claude about your podcasts: what is new, what is in your queue and how much you have been
listening. If you allow it, Claude can also search the podcast catalog and add to your account.

## Requirements

- A [Wakapod](https://wakapod.app) account with **Premium**.
- **AI assistants (MCP)** turned on in the Wakapod web app, under My Account.

## Setup

Install the plugin, connect the `wakapod` server, and sign in to Wakapod. The consent page lists
every permission. Read permissions are ticked; catalog and change permissions are off until you
tick them.

## Try

- "What's new in my podcast feed today?"
- "How much did I listen last week, compared with the week before?"
- "What's in my queue, and how long is it?"
- "Find podcasts about urban cycling and add the newest episode to my queue." (needs the
  catalog and queue permissions)

## What is included

- A connection to Wakapod's remote MCP server, `https://api.wakapod.app/mcp`.
- Three skills: `podcast-briefing`, `listening-report` and `podcast-curator`.

## Data and permissions

The plugin runs no local code or hooks. Claude sends tool arguments, such as search terms,
dates and episode ids, to Wakapod, and receives the parts of your account you approved. Changes
only add things: nothing is deleted. Filing a podcast in a folder can move it from another one.
Looking up a podcast that Wakapod does not know yet may add it to the shared catalog.

Revoke access at any time in Wakapod under My Account, AI assistants (MCP).

## Help

- [Documentation and troubleshooting](https://doc.wakapod.app/mcp/)
- Support: [contact@wakapod.app](mailto:contact@wakapod.app)
- [Privacy policy](https://wakapod.app/legal/privacy/)
- [Terms](https://wakapod.app/legal/terms/)
