# Wakapod for ChatGPT

This directory prepares a public OpenAI directory plugin around Wakapod's existing remote MCP server. The server and OAuth implementation remain in the backend; this package does not deploy or duplicate them. Source package: `wakapod/`. The package is a **draft, not ready to submit** until the gaps below are resolved and the real service is tested.

## How it works

The production endpoint is `https://api.wakapod.app/mcp` (Streamable HTTP). OAuth uses authorization code + PKCE and Client ID Metadata Documents (CIMD); see `mcp.json`. The backend accepts only specific ChatGPT and Claude client IDs and redirect URLs. OpenAI's portal connection must be tested against that allowlist; do not assume the portal uses an allowed client or callback. No Dynamic Client Registration endpoint exists. OAuth discovery advertises four account read scopes; the user explicitly opts into catalog and write access in Wakapod's consent screen or later in connection settings. Tools available to the client vary with its scopes and the host may cache the tool list. Premium and enabled MCP access are required. The server supports reads of inbox, library, history and stats; catalog search; and optional additive queue, subscription and folder changes. Folder assignment can move an existing subscription between folders. No deletion, playback control or other users' data access is offered. Third-party feed text must be treated as untrusted.

Read `wakapod-doc/mcp.md` for user setup and `kastapod-backend/docs/MCP.md` for the backend contract. The source server declares readOnlyHint, destructiveHint and openWorldHint for each tool; verify the live scan, especially tools with external lookup or side effects. `get_podcast_episodes` may add a previously unknown podcast to the shared catalog and is marked non-read-only in the updated backend; verify that the deployed version passes OpenAI’s scan.

## Work remaining before submission

1. Verify the Wakapod business identity in OpenAI and confirm the portal displays the selected verified publisher name.
2. Website, support, privacy-policy and terms URLs are included in the manifest. The public pages were reachable and the privacy policy and terms explicitly cover MCP; check the portal imports them and accepts the support destination. Verify the policy remains accurate as data flows change.
3. Confirm the imported commerce declaration: Premium is available through the authenticated Wakapod account; the MCP plugin does not initiate or process purchases. Country availability is unrestricted (all countries where OpenAI makes the plugin available); confirm the imported setting in the portal.
4. Provision a dedicated Premium reviewer account with MCP enabled, representative sample data, catalog permission, and any write permissions needed for demonstrated write workflows. Use secure portal fields for credentials, never the package. Ensure reviewers can sign in without relying on the developer's mailbox or device. Review and test the five positive and three negative cases in `plugin.json`; all are currently **not run**. Add a write case if write behavior will be demonstrated, with an isolated account and explicit approval.
5. Create a real video using the walkthrough below, host it where reviewers can access playback, verify the link and set `review.demo_recording_url`. The script is not a recording.
6. Connect and test the draft plugin in ChatGPT using the production URL, including OAuth consent, scope-dependent tool discovery, revocation and each review case. Test OpenAI portal CIMD client and callback against the backend allowlist. Check the server scan and tool annotations. Verify the copied branding icon is appropriate and legible at listing and composer sizes.
7. Domain verification has succeeded. Confirm identity verification, resolve scan findings, supply reviewer access, finish the policy attestations and submit for review. Approval and publication are distinct steps.

## Walkthrough to record

Use a dedicated sample account, hide credentials and personal information. Show a development connection and consent, then run: today's inbox, queue, last week's listening time, subscriptions, and a catalog search. Show an unsupported queue-clear request being handled without deletion. If showcasing queue additions, explicitly enable `write:queue`, show the approval and result, and use sample data. Record real results in ChatGPT with a screen recorder, play back to inspect for secrets, upload to reviewer-accessible hosting and verify the link. A working development connection and account are prerequisites; no recording has been made.

## Package

After completing the missing metadata, create an archive with `plugin.json`, `mcp.json`, and `assets/` at its root, for example:

```sh
cd wakapod
zip -r ../wakapod-openai.zip plugin.json mcp.json assets
unzip -l ../wakapod-openai.zip
```

Do not include credentials, personal tokens, `.app.json`, app references, lifecycle hooks or unrelated files. Inspect the final archive. Uploading a ZIP creates a draft; it does not deploy Wakapod or publish a plugin.

## References

- https://developers.openai.com/plugins/deploy/submission
- https://developers.openai.com/plugins/deploy/app-review
- https://developers.openai.com/api/docs/guides/custom-mcp-server
