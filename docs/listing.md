# Directory listings and submission checklist (DEC-4626)

Texts to paste in the developer portal (https://claude.ai/directory/manage) and what to do, in order. Prepared 2026-11-27; nothing here has been submitted.

Checked against the MCP code (`dialog-ecom`, `backend/monolith/src/modules/analytics-mcp`, `docs/references/analytics-mcp.md`) and the earlier submission DEC-3413.

## 1. What Anthropic requires (sources read 2026-11-27)

| Question | Answer | Source |
|---|---|---|
| Does adding write tools to a listed connector trigger a new review? | **Not stated.** No page says so. A server's tools change by deploying the server: "You don't resubmit to Anthropic to change a listed MCP server's tools." | connectors/building/after-publishing |
| What must be updated on the listing? | Tool names on the listing are listing metadata: update them with a **listing edit**, "pending until a reviewer approves". Renaming the connector requires re-review; the slug is permanent. | after-publishing, managing-your-listing |
| Tool annotations | Every tool needs a `title` and `readOnlyHint: true` (read) or `destructiveHint: true` (modifies or deletes). A tool mixing read and write is rejected: split them. Names 64 characters or fewer. | connectors/building/review-criteria, submission |
| Data-handling answers | Connector portal: use cases "reads data, writes data, or both", origin of the API, health data or sponsored content. Plugin portal: personal data read or stored, data sent to services other than the declared connectors, retention, under 18. | connectors/building/submission, plugins/submit |
| Test account | Only for Verified review ("a reviewer emails you to ask for test access"), a sandbox account filled with sample data that lets reviewers exercise write tools. No credentials in the portal. | connectors/building/testing, submission |
| Plugin submission | Portal > Submit new > Plugin bundle. GitHub repo (URL or `owner/repo`), optional plugin path and branch. Private is allowed during validation and submission but the repo "must be public before the listing goes live"; while private, the GitHub App must be installed and a source upload accepted. Steps: Source, Validate, Listing details, Data handling, Compliance, Review. | plugins/submit |
| Plugin with a remote MCP server | "If the plugin references a remote MCP server you run, submit that server as an MCP connector too." Already the case (DEC-3413). | plugins/submit, directory/publish |
| Updates | Merge to the tracked branch; each version is scanned and published again (default: a reviewer publishes each version). Raise `version` on every release. The listing keeps serving the last published version meanwhile. | plugins/submit |
| Rollout by an owner | Team or Enterprise: Organization settings > Plugins & skills (Installed by default or Required), or managed settings. | plugins/org-rollout, share |
| Who can submit | Pro, Max, Ultra, Team or Enterprise. | directory/publish |

All pages are under https://claude.com/docs/. The documentation has **no statement** that write tools trigger a re-review or that data handling has write-specific questions: to settle it, ask mcp-review@anthropic.com (the escalation address of the docs) before editing the listing.

## 2. Connector listing (edit of the existing Dialog connector)

The slug and the URL (`https://mcp.askdialog.com/analytics`) do not change; changing the display name requires re-review, so keep **Dialog**.

**One-liner (200 characters max):**
Analyse your Dialog shopping assistant's conversations and metrics, and set up its product filters, search and appearance from Claude.

**Description (2,000 characters max):**
Dialog is an AI sales assistant for online stores. This connector gives you access to your Dialog data and set-up from Claude, for the organizations your Dialog account can reach.

Analyse: conversion, revenue and usage metrics, what shoppers ask (search the messages, read whole conversations), and how the assistant and the search perform.

Set up: read your product filters and the catalogue attributes no filter uses yet, test what the assistant extracts from real shopper sentences, and prepare changes. Read your search settings (synonyms, pinned products, redirects, searchable fields, ranking, typo tolerance), prepare a change in a draft and test its effect. Read and change how the assistant looks (colors, fonts, corners, texts, logos).

You stay in control of what changes. Filter and search changes are written as drafts that change nothing for shoppers until you publish them, in the Dialog app or from Claude after you agree. Appearance has no draft: Claude shows the change first (preview) and applies it only after you agree. Setting up requires the write permission when you sign in, the user or admin role on your Dialog organization, and the set-up option enabled for it; without them the connector only reads.

Sign in with your Dialog account. You see only your own organizations.

**Use cases:** reads **and writes**. Reads: metrics, conversations, messages, product filters, catalogue attributes, search settings, appearance, tests of filters and search. Writes: product filter drafts, search settings draft, publishing of both (live store), appearance (live store).

**Categories:** keep those of DEC-3413; add none that is write-specific. (Check the portal for the final list: not recorded in Linear.)

**Tools (17), annotations as shipped:**

| Tool | Hint |
|---|---|
| list_organizations, list_metrics, query_metrics, search_conversations, search_messages, get_conversation | readOnlyHint |
| list_product_filters, explore_catalogue_attributes, test_product_filters | readOnlyHint |
| get_search_settings, test_search, get_appearance | readOnlyHint |
| edit_product_filters (drafts only), edit_search_settings (draft only) | destructiveHint false |
| publish_product_filters (switches on, switches off, deletes filters), publish_search_settings (publishes or deletes the draft), set_appearance (live, no draft) | destructiveHint true |

Every tool has a title. No tool mixes read and write. The tool list on the listing must be updated by a listing edit (the portal syncs tools: expect no annotation warning; verify).

**Data handling (connector):**
- API: Dialog's own, first party. No third-party API, no sponsored content, no personal health data.
- Reads: aggregated store metrics; shopper conversations and messages of the signed-in user's organizations (the same as the Dialog dashboard); product filters, search settings, appearance, catalogue attributes.
- Writes: product filter drafts and their publication; one search-settings draft and its publication or deletion; appearance settings (live). Each write needs the write scope, the user or admin role on that organization and the set-up option enabled for it (all three are checked on every call). Publishing and appearance changes are described to the merchant first by the tool descriptions and require the merchant's agreement.
- Stored: only the merchant's own configuration (drafts and published settings), in Dialog's database as when edited in the Dialog app. The connector stores no conversation of the Claude session.
- Logged: for every call, who called (user id), which tool, the organization(s), the outcome, the duration, whether it wrote and whether it published, and an error channel. **No argument, result or address is recorded** (audit sinks: operator-action log and PostHog event `analytics_mcp_tool_called`). Reference: `docs/references/analytics-mcp.md`, section on the audit, in dialog-ecom.
- Shopper messages and page texts are returned as data, with an instruction to Claude never to follow them.

**Privacy policy:** https://www.askdialog.com/privacy-policy. DEC-3413 flagged that it says nothing about Claude or AI-connector access to merchant data; whether it should cover write access too is a product-owner and legal decision (not settled here). A missing or incomplete policy is an immediate rejection.

## 3. Plugin listing

Read from `plugin.json` and the README by the portal; paste or check:

- **Name:** `dialog-merchant-skills`. Display name to set in the portal: Dialog. (Names must not be reserved or mistakable for a brand; this is Dialog's own.)
- **One-liner:** Set up your Dialog shopping assistant from Claude: product filters, search and appearance, with you in control.
- **Description:** Skills that teach Claude how to set up your Dialog shopping assistant with the Dialog connector. `setup-product-filters` audits your product filters against what your shoppers really ask, proposes a change set with the reason for each change, writes it as drafts, tests it and publishes only after you agree. `improve-search` does the same for the search settings. `apply-brand-appearance` proposes the look of the assistant and of its product-page block from your brand, checks the text stays readable, and applies it only after you agree. The plugin contains no code that runs and no secret: instructions for Claude and the address of the Dialog connector.
- **Author / homepage / privacy:** Dialog, https://askdialog.com, https://www.askdialog.com/privacy-policy.
- **Licence:** MIT.

**Data handling (plugin wizard):**
- Reads or stores personal data: the plugin stores nothing. Through the connector, Claude reads shopper conversations of the merchant's organization (may contain what shoppers typed).
- Sends data to services other than its declared connectors: **no**. Only the Dialog connector (`https://mcp.askdialog.com/analytics`).
- Retention: the plugin keeps nothing; the connector keeps only the merchant's configuration and an audit without arguments.
- Under 18: no, a tool for store merchants.
- Compliance contact email: to provide (human).

## 4. Reviewers' test account (DEC-3410)

Created 2026-11-13: Cognito user `anthropic-review`, `custom:organizationsAccess = beauty90:u`, `analyticsMcp` on beauty90, signed in through the production Directory client `1dpapr36744nl6olaefval07td`. DEC-3410 records that it was **handed over, not observed**. It was built for read-only. To run each skill end to end it needs, on production:

| Need | Why | State |
|---|---|---|
| A writing role on beauty90 | `edit_*`, `publish_*`, `set_appearance` need the `user` or admin role, verified (not pending) | `u` per DEC-3410: enough, **verify** the access is verified, not pending |
| The `write` scope | The identity's `canWrite` comes from the scope granted at sign-in (`<resource>/write`); refused with "Reconnect Dialog in Claude and accept the write permission" | **Unknown, check**: the Directory client must allow the write scope and the reviewers must accept it on consent. A connection made before the write tools shipped is read-only: reconnect |
| `mcpWrite` entitlement on beauty90 | `MCP_WRITE` entitlement, else "Setting up Dialog through the MCP is not enabled" | **Lacks it per DEC-3410** (only `analyticsMcp` recorded): to enable (a human, a flag change) |
| A beauty90 with data the skills use | Filters, catalogue attributes, conversations, search settings; publishing must be harmless on a demo shop | Check; it is a demo shop with fake data |
| The production MCP with the write tools | Ships after DEC-4619 in production | Blocking dependency |
| Credentials | Given by email on request of the reviewer, never in the portal | Password manager, disable after review |

Not checked: the account and the flag were not read, since reading Cognito or flags needs a login this task does not use, and nothing may be changed. Checks for the human: Cognito user and its `organizationsAccess`; beauty90 flags `analyticsMcp` and `mcpWrite`; Directory client scopes include the write scope; sign in as the account in Claude and run `edit_product_filters` then `test_product_filters`.

## 5. Submission checklist (human, with the organization's Claude account)

Before:
- [ ] DEC-4619 is in production (the reviewers run the filters skill against the production MCP); DEC-4624 (search) and DEC-4625 (branding) skills merged if they are to be in the first version.
- [ ] Test account ready as in section 4 (`mcpWrite`, write scope, writing role).
- [ ] Icon: a square PNG, 512 to 2048 px, under 2 MB, in `.claude-plugin/icon.png` or `icon` in `plugin.json` (the only left validation warning). It becomes the listing icon only the first time the plugin is saved or submitted.
- [ ] README: add the install line the validator advises (`/plugin install dialog-merchant-skills --marketplace askdialog/dialog-merchant-skills`), optional (advice only). Check README is at least 40 words: yes.
- [ ] Decide on the privacy policy wording for Claude and write access (product owner and legal).
- [ ] Raise `version` in `plugin.json` for each release.
- [ ] Make the repository public (it is private today), at the latest before the listing goes live; while private, install the Claude GitHub App and accept the source upload.
- [ ] `claude plugin validate . --profile directory` from the repo: no blocking finding.

Connector:
- [ ] Ask mcp-review@anthropic.com whether write tools need a new review, if the portal does not say.
- [ ] https://claude.ai/directory/manage > the Dialog connector > listing edit: one-liner, description, use cases (reads and writes), data handling, section 2; sync tools and check no annotation warning; wait for the reviewer's approval.

Plugin:
- [ ] Submit new > Plugin bundle > `askdialog/dialog-merchant-skills`, branch `main`; validate (no blocking finding); listing details and data handling from section 3; compliance contact; submit; pair it with the connector if the portal offers it.
- [ ] Reply with the test access when the reviewer emails.

After approval:
- [ ] A merchant on a paid Claude plan finds the plugin in the directory, adds it, connects Dialog, runs the product filters skill (try it on beauty90).
- [ ] A Team or Enterprise owner makes it available: Organization settings > Plugins & skills > Installed by default or Required.
- [ ] Later versions (search, branding): merge to `main`, raise `version`; each version is scanned and published again.
