# dialog-merchant-skills

Claude plugin for Dialog merchants. It bundles the Dialog connector with skills that teach Claude how to set your Dialog shopping assistant up. The first skill, `setup-product-filters`, audits your product filters against what your shoppers really ask, proposes a change set with the reason for each change, writes it as drafts, tests it, and publishes only after you agree.

The `improve-search` skill starts from the searches your shoppers type and do not find, proposes the smallest search setting that fixes each one (synonym, pinned product, redirection, searchable field, typo tolerance), tests it on a draft against your published settings, and publishes only after you agree. Ask: "help me improve my search".

The `apply-brand-appearance` skill proposes the look of your assistant and of its product-page block from your brand (colours, fonts, a brand guide or a screenshot of your store), checks the text stays readable, and applies it only after you agree.

The `dialog-setup-basics` skill holds what the three share (access check, reading what shoppers ask, agreement before publishing, refused writes); they load it themselves.

## Install

1. In Claude, open Customize > Plugins and upload this repository as a zip.
2. Open the plugin's Connectors tab and sign in to Dialog with your Dialog account.
3. Ask: "help me set up my product filters".

## What data it sends

The plugin contains no code that runs and no secret: only instructions for Claude and the address of the Dialog connector (`https://mcp.askdialog.com/analytics`). When you use it, Claude calls the connector with your Dialog account. It reads your organization's product filters, search settings, search queries, catalogue attributes, conversations and metrics, and, only if you approve, writes filter or search-setting drafts and publishes them. The data goes to Dialog and to Claude in your conversation, under the terms of your Dialog and Claude accounts. Nothing goes anywhere else.

## Access needed

Changing filters or search settings needs the write permission when you sign in, the user or admin role on your Dialog organization, and the MCP setup option enabled for it (ask Dialog). Without them, Claude tells you what is missing and still audits your filters and search.

## Licence

MIT, see `LICENSE`.

## Privacy

[Dialog privacy policy](https://www.askdialog.com/privacy-policy)
