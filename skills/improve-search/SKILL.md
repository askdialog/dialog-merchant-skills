---
name: improve-search
description: Improve the search of a merchant's Dialog store from what shoppers search and do not find. Use when the merchant wants to improve, fix or set up their search, when shoppers search for something and get nothing or the wrong products, when they ask for synonyms, pinned products, redirections, searchable fields or typo tolerance, or when they ask which searches fail on their store.
---

# Improve the search

Shoppers type searches on the store; some find nothing, some find products nobody clicks. This skill starts from those searches, finds the smallest search setting that fixes each one, prepares the change in a draft, tests it against what is published today, and publishes only after the merchant agrees.

## 0. Access

Read and follow the `dialog-setup-basics` skill first: terms, organization and access, reading what shoppers ask, agreement before publishing. The first read call is `get_search_settings`.

**When a write is refused**, stop at the proposal: give the change set as a report to apply in the Dialog app (Search settings page), and say that nothing was drafted or published.

## 1. Collect

1. `get_search_settings`: the published settings (synonyms, pinned products, redirections, searchable fields with their weight, ranking, typo tolerance) and the draft beside them, if one exists. Keep the published settings as the "before" state. A draft that already exists was prepared by someone: show it to the merchant and ask whether to build on it or start again before writing over it.
2. `list_metrics` with `cube: lexical_searches`, then `query_metrics` on that cube, by `normalized_query`, over the last 30 days (a shorter period when the store is small), each with `limit` 50:
   - the most frequent searches: measures `search_count`, `ctr`, order by `search_count` descending;
   - the searches without result: measures `search_count`, `no_result_search_count`, order by `no_result_search_count` descending;
   - the searches with results nobody clicks: measures `search_count`, `unclicked_result_search_count`, `ctr`, order by `unclicked_result_search_count` descending.
   If a query fails or the cube is missing for the organization, ask the merchant for the queries that bother them instead.
3. Say the period and how many queries you read.

## 2. Pick the queries worth fixing

A query is worth fixing when it is frequent enough to matter and its result is bad: no result, or results nobody clicks while similar searches get clicks. Rank by the volume a fix would win (searches without result, unclicked searches), not by the raw count. Take 5 to 10 queries, more only if the merchant asks. Leave out the queries that are not product searches (an order number, a question about delivery) and say you did.

## 3. Test each query before proposing anything

`test_search` runs the query through the storefront search, with `version: published`, and returns up to 20 products in order, why a product is pinned, and the redirection a query triggers. A test is not counted in the search analytics.

Test every picked query with the language and country of the shoppers who typed it (`language`, `country`), as written in the data. Read the results as a shopper would:

- Nothing comes back, or the products are unrelated: look for the product in the catalogue under another name (try the words the store uses, the singular, the plural, the English or local word).
- Products come back but not the right ones first: note what is first and what should be.
- The query triggers a redirection or a pin: it is a rule of the published settings, read it.

## 4. Propose the smallest setting that fixes each query

Go from the least to the most invasive and stop at the first that fixes the query:

- **Typo tolerance.** The query is a misspelling of a word the store uses, and typo tolerance is off, or the word is too short for it (minimum word length for one or two typos), or the word is in the list of words without typos. Change the typo tolerance, not a synonym.
- **Synonym.** Shoppers use another word for a product the store names differently ("sneakers" and "trainers", a brand nickname, a plural the store does not use). Two or more terms that mean the same, both ways; one way (a `searchedTerm`) when only one direction is right, such as a general word that must not match a specific product.
- **Searchable field.** The words shoppers use are in a field the search does not read (tags, product type, a metafield, the description, the SKU), or a field weighs too little or too much. Add or reorder the field; put the most useful field first. A field added for one query affects every query: say which others it touches.
- **Pinned product.** The right product exists and matches, but is not first for an important search. Pin it for that search, by the exact product title. Pins are for a few searches that matter, not a way to hide a bad setting.
- **Redirection.** The search is not for a product but for a page (a collection, a size guide, delivery, a brand page): redirect the terms to it.
- **Ranking.** The order of equally relevant products (best sellers, newest, price) or out-of-stock products is what makes many queries disappointing. Only when several picked queries show the same cause.

Say when **the cause is the catalogue and no setting fixes it**: the product does not exist, its title and attributes do not hold the word shoppers use, it is out of stock, or it is not published. Give the merchant that finding with the query, its volume and what to add to the catalogue. Do not paper over it with a synonym or a pin.

Present the change set as a table: query, volume (searches, without result, unclicked), what the test showed, the setting proposed with its exact values, why this one and not a bigger one. Add the catalogue findings separately. Say what stays to confirm with the merchant. Wait for the merchant's go before writing anything.

## 5. Write the draft

Call `edit_search_settings` with the blocks to change: `synonyms`, `pinnedProducts`, `redirects`, `searchableFields`, `ranking`, `typoTolerance`.

- **A block given replaces the whole block of the draft**, and a block left out is untouched. To add one synonym to the ten that exist, give all eleven: start from `get_search_settings` and send the full list. The same goes for pins, redirections, fields and typo tolerance (a setting left out of `ranking` or `typoTolerance` goes back to its default, so give those in full too).
- Products are given by their exact title. A title that matches none or several products comes back as a problem with candidates: pick the right one with the merchant.
- All the blocks of a call are applied or none (`problems` says why).
- The draft changes nothing for shoppers. The answer gives the differences from the published settings.

## 6. Test the draft against the published settings

For each picked query, call `test_search` with `version: both`: it returns the results of the published settings and of the draft, and the products that moved, appeared or left. Show the merchant, query by query, what the first results were and what they are now. A query the draft does not fix is reported as such: adjust the draft (step 5) once or twice, then report it as not fixed rather than stacking settings.

**Then check that nothing that worked got worse.** Take the 10 to 15 most frequent searches from step 1 (those not already picked), call `test_search` with `version: both` on each, and report every one whose first results changed (the first 5 products), with what moved. A changed result is not always bad: say which look better, which look worse, and propose to drop the setting that causes a regression (usually a synonym that is too broad, a field that is too weighty or a pin on a shared term). A draft with a regression the merchant did not accept is not published.

## 7. Publish

Show the summary of `dialog-setup-basics` (section 3): the differences of the draft (`differencesFromPublished`), the queries it fixes, the frequent queries whose first results change. Then call `publish_search_settings` with `action: publish`. To drop the draft instead, call it with `action: abandon`: the published settings stay as they were.

- It is refused when there is no draft, or when the published settings changed after the draft was created (for example from the Dialog app): the answer gives the published settings and the draft with their differences. Show them and prepare the draft again if the merchant still wants it.
- When applied, the answer gives `differencesApplied` and `previousSettings`. **Tell the merchant how to go back:** write the previous settings into a new draft with `edit_search_settings` and publish it, or edit each setting on the Search settings page of the Dialog app.

## 8. Verify and report

1. `get_search_settings` again: the published settings are those the merchant agreed to, and there is no draft left.
2. `test_search` (published) on the picked queries and on the frequent queries: the results are those shown in step 6.
3. Report: what changed (table), the queries fixed and not fixed, the frequent queries whose first results changed, the catalogue findings, the previous settings and how to go back, and what to watch: the queries without result and the queries nobody clicks, to read again in a few weeks with the same `query_metrics` calls.
