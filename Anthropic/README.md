# Wakapod for Claude: submission notes

Package: `wakapod/`. Status on 2026-12-08: **draft, not ready to submit** (see Blockers).

Submit at https://claude.ai/directory/manage (needs a paid Claude plan). Do not open a pull
request on `anthropics/claude-plugins-official`; it does not take submissions.

There are two submissions. Do the connector first, then the plugin.

## Blockers

1. **The repository is private.** It may stay private during review (install the Claude GitHub
   App on it) but must be public before the listing goes live. Everything in it, the OpenAI
   draft included, becomes public. Remove the tracked `OpenAI/wakapod-draft.zip` if unwanted.

## Possible review feedback

Anthropic's criteria ask for `destructiveHint: true` on tools that "modify or delete data".
Wakapod sends `false` on its write tools. This was left unchanged on purpose: OpenAI reserves
that flag for deleting, overwriting or irreversible actions, and ChatGPT sees the same value.
If Anthropic flags it, the candidates are `create_folder` and `add_podcast_to_folder`, which can
move a podcast.

## 1. MCP connector

| Field | Value |
| --- | --- |
| Server URL | `https://api.wakapod.app/mcp` |
| Auth | OAuth with Client ID Metadata Document, PKCE S256 |
| Name | Wakapod |
| One-liner | Explore your podcasts, queue and listening stats, and add to your library if you allow it. |
| Documentation | https://doc.wakapod.app/mcp/ |
| Privacy | https://wakapod.app/legal/privacy/ |
| Support | https://doc.wakapod.app/ and contact@wakapod.app (the address on the privacy page) |
| Icon | `wakapod/.claude-plugin/icon.png` (512 x 512) |

Description:

> Connect your Wakapod account to explore new episodes, your subscriptions, favourites and
> queue, and your listening history and statistics. With your permission, Claude can also search
> the podcast catalog, add episodes to your queue, subscribe you to podcasts and organise them
> in folders. Nothing can be deleted. Requires Wakapod Premium with AI assistants (MCP) turned
> on. You choose the permissions and can revoke access at any time.

Example prompts (at least three are required):

1. What's new in my podcast feed today?
2. How much did I listen last week, compared with the week before?
3. What's in my queue, and how long is it?
4. Find podcasts about urban cycling and add the newest episode to my queue.

## 2. Plugin bundle

| Field | Value |
| --- | --- |
| Repository | `jeremieb/wakapod-mcp-agents` |
| Plugin path | `Anthropic/wakapod` |
| Branch | `main` |

Raise `version` in `plugin.json` for every release.

The Claude Code sign-in fix is live in production (callback check run on 2026-12-08).

## Before submitting

- [ ] Resolve the blockers above.
- [ ] Reviewer account: Premium, MCP on, sample inbox, queue, history and stats. It has a
      password-free sign-in link; give it to Anthropic privately and never add it to this repo.
- [ ] `claude plugin validate ./wakapod --strict`
- [ ] `claude --plugin-dir ./wakapod`, then `/mcp` to sign in, and try each example prompt.
- [ ] Add the connector in claude.ai and call every tool once, with all permissions ticked.
- [ ] Check the privacy policy still describes what MCP sends and keeps.
- [ ] Confirm the MIT license in `wakapod/LICENSE` is what you want.
- [ ] No `.DS_Store` files committed.

## Sources

- https://claude.com/docs/directory/publish
- https://claude.com/docs/plugins/submit
- https://claude.com/docs/plugins/pre-submission-checklist
- https://claude.com/docs/connectors/building/review-criteria
- https://claude.com/docs/connectors/building/authentication
- https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy
