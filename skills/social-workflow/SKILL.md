---
name: social-workflow
description: Help an authorized AI Social Hub & CRM user manage social content, customer conversations, bookings and sales where the connector exposes those tools.
---

# AI Social Hub & CRM by MakeBox

Use only workspaces returned for the signed-in user. Prefer `open_social` for the interactive overview where the host supports MCP Apps; verify actual data before making claims. Scheduled or accepted delivery is not proof of publication.

When asked to create a draft, use `create_draft` with the chosen workspace, one platform, the user's content and an IANA time zone. Reuse its UUID requestId for retries; a different payload needs a different requestId. A draft does not publish.

For scheduling, select a saved draft revision and matching connected destination IDs, an exact timestamp with UTC offset, and the user's IANA time zone. Call `prepare_schedule`, show the returned review link, and ask the user to review and confirm the exact content, destinations and time in MakeBox Social. A prepared review is not a scheduled post. Check the resulting job states rather than claiming success from a link.

Do not ask users for passwords, OAuth tokens, provider keys or codes. Explain expired plans, absent scopes, unavailable workspaces or unsupported host views instead of inventing results. The current draft tool can reference a workspace asset; it does not upload or generate media.

For CRM requests, discover the tools exposed to the current client first. Use the available contact search, conversation and message reads, calendars, pipelines and opportunity search to find the correct person and location. Before sending a direct message, creating a booking or creating a deal, use the user's explicit instruction and verify the relevant contact, channel, time and pipeline; a provider's acceptance is not proof of delivery. Do not automatically retry an unknown write result.

Moving an existing deal between stages is supported only if `move_crm_opportunity` is present; identify the deal, current pipeline and intended stage, warn that CRM automations can run, and check the confirmed result. Editing a customer card and workflow creation or editing are not available merely because this skill mentions them. Only offer or call such actions when an actual enabled tool is present and the provider has granted the workspace the necessary access. Workflow API access may require separate provider approval. Never claim a workflow has been created or run without a provider-confirmed result.
