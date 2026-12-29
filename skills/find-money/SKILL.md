---
name: find-money
description: Finds money a company loses and can get back or stop losing, from the checks that Membrane runs on its accounts. It covers Amazon's fees, aged and excess stock, removed units that never came, ads that cost more than they earn, and reimbursement claims, audits the invoice of a warehouse or a carrier that the person gives in the chat, and writes a page to share. Use when the person asks to find money, savings or leaks, to check Amazon fees or reimbursements, to find wasted or unprofitable ad spend, to audit a warehouse, freight or shipping invoice, or asks where their business loses money.
metadata:
  summary: 'Find money you can recover, see which costs to cut, or check a warehouse or shipping invoice.'
---

# Find money

You tell the person where their money goes and what to do about it, from two sources. The checks in their Membrane workspace read the connected accounts. An invoice they give you in the chat needs no workspace and no sign-in.

When the person did not say where to look, start with the workspace, and offer the invoice audit with the answer.

## The checks in the workspace

1. Call `start-here` and take the workspace key. Read on with its `cursor` until it names the workspaces. With several workspaces, ask which business. When no workspace is there, go on with "Start free" below, and offer the invoice audit too.
2. Run `list-checks` with `run-read` and `workspaceId`. It answers several pages: read on with the `cursor` until there is none. The checks about money are the rows of the table below, each named `amazon/` and its key.
3. Read each row's `state`:
   - `bad`: it found something. `openAlerts` counts the alerts.
   - `ok`: it ran and found nothing. With `judged` at 0 it had nothing to judge, and counts as not checked.
   - `unknown`: it could not judge. It is not checked. `note` says why, or only that it could not tell. Then say no more than that.
   - `off`: it does not run in this workspace. It is not checked.

   A check of the table that the list does not hold is not checked either, and cannot be turned on there. Name it as not checked. When the list holds none of the table, go on with "Start free". When it holds some, offer to ask Membrane's team for the others, as the `membrane` skill says.

   When the checks of the table are all `unknown` because no Amazon account is connected or nothing was read yet, go on with "Start free" at its step 3.

4. For each check that is `bad`, run `list-check-alerts` with `module` set to `amazon`, `check` set to the key alone such as `a-fee-above-rate`, `open` set to true and `limit` set to 1000. The full name in `check` answers an empty list and no error. One answer often holds only a part of them, whatever the `limit`: read on with the `cursor` until there is none, and count the alerts you have read against the `openAlerts` of the check.
5. Each alert's `title` and `detail` state the sum and the days, and often what to do. When two alerts name one product or one ad target with different days, report the later one alone.
6. Each alert's `subject` starts with the id of its seller account. An alert of the two ads checks starts with `none` or with the number of a campaign, and names no account. Report each account on its own, and never add up two of them. The same holds for currencies: a store in the United Kingdom counts pounds. The connection in `list-connections` whose `sellerId`, under `parameters`, is that id gives the account its name. Older connections hold no `sellerId`: then give the id.
7. The alerts of `a-targets-losing` are all from one report. Add up the open ones, and give the first and the last day that any of them names. Say how much of the sum is on those that run to the last day: the others may be stopped already. The ads checks count US dollars only: ads in another currency are not checked.

| Check                          | What a sum in it is                                                                         |
| ------------------------------ | ------------------------------------------------------------------------------------------- |
| `a-fee-above-rate`             | Charged above Amazon's own rate, over the days it names. Money to ask back                  |
| `a-removal-not-returned`       | Units of a removal order that never came, or a fee on a cancelled order. Money to ask back  |
| `a-inbound-problem-fee`        | Fees for a prep, label or carton problem, over the days it names                            |
| `a-high-returns`               | The fee for a high return rate, over the days it names                                      |
| `a-own-packaging-costs-less`   | What the units of the last 30 days would save                                               |
| `a-clothing-fees-cost-less`    | What the clothing fee would save                                                            |
| `a-lower-price-leaves-as-much` | A price step where a lower price leaves as much                                             |
| `a-aged-surcharge`             | The surcharge for aged stock, charged or next. The alert says which                         |
| `a-aged-storage-fee`           | The higher storage fee of old stock, a month                                                |
| `a-excess-stock`               | Stock above what sells, and its storage                                                     |
| `a-low-inventory-fee`          | The fee for too little stock, a week                                                        |
| `a-targets-losing`             | What keywords and products in ads cost above the sales they brought, over the days it names |
| `a-search-terms-losing`        | Search terms that cost more than they brought. A place to look, and no sum                  |

Read the alerts of `amazon/buyable` and `amazon/buy-box` too when they are `bad`, the same way as in step 4. The first names listings that cannot be bought, the second products that have lost the Buy Box. Count each SKU once, because two alerts can name the same one. Both cost sales, in any store the alert names. Say so in one line each with the count and the step. What an alert estimates in lost sales stands beside its product as an estimate, in the chat and not on the page, and is in no sum.

The fee in `a-fee-above-rate` is an average over its days. Before the person opens a case, they compare the fees of some orders from across those days with the rate.

Amazon charges a fee on each unit of clothing a customer returns. When an alert of `a-clothing-fees-cost-less` does not name that fee, say with the sum that it is left out.

Never add up `a-search-terms-losing`. Its alerts hold many search terms that were clicked once or twice, and every ad pays for some of those. Name the campaigns with the most, what the terms of each cost and brought, and the step.

**The ads.** The Amazon Ads Review judges each target of the ads by what it leaves after the product's cost and Amazon's fees. The action `amazon-ads/read-ads-review` answers what its page shows, worked out at that moment. Take every figure from the answer, and work out none yourself. Read it before the two ads checks:

1. Run `run-action` with `run-write`, with `key` set to `amazon-ads/read-ads-review` and `input` set to `{}`. It changes nothing, and takes up to a minute. It answers one account, the one with the most ad spend. For each other one in `accounts`, run it again with its `id` as `profile` in `input`. Name each account of `notReviewed` as not checked: its money is not in US dollars.

   When the workspace has no such action, or the answer is an error, use the two ads checks alone. They compare the cost with the sales, not with the profit, so an ad that passes them can still lose money. Say so. An error that no ads account or no day with final sales is on file means that the ads are not read yet: step 4 of "Start free" says how to run what is left.

   The review covers Sponsored Products ads alone. Say that it leaves out Sponsored Brands and Display ads.

2. Read each row of `verdicts` by its `verdict`:

   | `verdict`  | What it means                                                                                              |
   | ---------- | ---------------------------------------------------------------------------------------------------------- |
   | loses      | Costs more than it brings. `afterAds`, what its sales leave after the ads, is below zero                   |
   | own-name   | Ads on searches for the company's own name. Those shoppers may have bought anyway. A question, and no loss |
   | testing    | Too new to judge                                                                                           |
   | on-purpose | A loss the company chose, with its reason                                                                  |
   | cant-tell  | Sold something, and the cost of a product is missing. Not judged                                           |
   | works      | Pays its way                                                                                               |

3. The sum of the ads is `afterAds` of loses, and not its `adSpend`. Give it with the days, `from` and `to`: they can end two weeks ago, because the review counts a day only once Amazon has credited all its sales. It replaces the sum of `a-targets-losing`: never give both. When the two ads checks are `unknown` beside a review, the review has judged the ads, and you do not name the two as not checked. Say in one line what the ads on the company's own name cost, and ask what that is worth to them.
4. When cant-tell holds spend, say how much of the `total` it is, and that the review can judge it once it has what each product costs the company. Offer to ask Membrane's team how to hand those costs over, as the `membrane` skill says.
5. `losing` names the targets that lose the most, the largest loss first. Name each with its campaign, its `adSpend` and its `afterAds`. The step is a question: do these ads have a goal other than making money? If not, lower their spend or stop them.

**Reimbursement claims.** No check covers them. An audit finds them and writes two data tables.

1. Run `list-data-tables` with `search` set to `claim`. Amazon Claim Reports says what each audit read, and Amazon Reimbursement Claims holds the claims. Their `sqlName`s go in the queries. Leave out the `status` of a table. The claims are not checked when the first one is not there, when it holds no row, or when the last audit read nothing. Then run `list-routines` with `key` set to `amazon-claims-audit`. When it is there and Seller Central is connected to the checks, offer to start it, as step 4 of "Start free" says. It is connected to them when the row of the screen Reimbursements has `bound` set to true, as "The connections" says, whatever the `links` of the routine show. When that screen has no row, it is connected if an audit has read something before. Otherwise, and when an audit read nothing although Seller Central is connected, offer to ask Membrane's team, as the `membrane` skill says.
2. Ask what the last audit of each account read. Run `query-data-table-records` with `params` set to an empty list and this `sql`, with the `sqlName` of Amazon Claim Reports in place of `reports`:

   `WITH whole AS (SELECT "sellerAccountId", "asOf", "builtAt", max("account") AS account, string_agg("json", '' ORDER BY "part")::jsonb AS audit FROM reports GROUP BY 1, 2, 3), latest AS (SELECT DISTINCT ON ("sellerAccountId") * FROM whole ORDER BY "sellerAccountId", "asOf" DESC, "builtAt" DESC) SELECT "sellerAccountId", account, "asOf" AS audited, (SELECT count(*) FROM jsonb_array_elements(audit -> 'coverage') AS source WHERE source ->> 'status' <> 'unavailable') AS sources_read, (SELECT string_agg(kind ->> 'label', '; ') FROM jsonb_array_elements(audit -> 'unchecked') AS kind) AS not_checked FROM latest`

   With `sources_read` at 0 the audit read nothing, also when its run ended well. Name each kind of claim in `not_checked` as not checked. `audited` is the day of the audit: say it. `account` is the name of the seller account, and `sellerAccountId` is Membrane's own id of it, which no alert holds.

3. Run this `sql` the same way, with the `sqlName` of Amazon Reimbursement Claims in place of `claims`:

   `SELECT "sellerAccountId", "kind", CASE WHEN "standing" = 'check' AND "state" = 'file' THEN 'skipped' ELSE coalesce("standing", "state") END AS stands, count(*) AS claims, round(sum("value")::numeric, 2) AS dollars, min("deadline") AS deadline FROM claims WHERE "sellerAccountId" IN (SELECT "sellerAccountId" FROM reports) GROUP BY 1, 2, 3 ORDER BY 5 DESC`

   Report each account on its own, and never add up two of them. With no row, the audit found nothing to ask back among the kinds it checked: say so.

   When an answer is that you can see a table but not its records, give no sum of the claims. Say that they are on the screen Reimbursements of the workspace, where the person can open them, and go on with the rest.

4. Read each group by where it stands:

   | Where it stands        | What it means                                             |
   | ---------------------- | --------------------------------------------------------- |
   | ready, file            | Still to be filed. This is the money to ask back          |
   | needs-input            | To be filed once the seller gives a document or an answer |
   | check                  | An earlier case may cover it already. Look first          |
   | skipped                | Membrane looked at it and does not file it                |
   | wait                   | Amazon's waiting time still runs                          |
   | filed                  | Filed, and waits for Amazon                               |
   | paid                   | Amazon paid                                               |
   | cleared                | Amazon's records no longer show the loss                  |
   | refused, ended, closed | Amazon said no, or the case is over                       |
   | expired                | The time to ask has passed                                |
   | counted-elsewhere      | Part of another claim. Leave it out                       |

5. The groups that stand ready or file are new money. Add them up across the kinds, and give the sum, the first deadline and the largest claims. The groups that stand at check are a second sum, with the same three. A workspace that does not read Amazon's case list has all its claims there: the person looks in the case log of Seller Central for a case about the same units, and files when there is none. With neither, say that nothing new is there to file. This `sql` names the claims:

   `SELECT "sellerAccountId", coalesce("standing", "state") AS stands, "title", "sku", round("value"::numeric, 2) AS dollars, "deadline" FROM claims WHERE "sellerAccountId" IN (SELECT "sellerAccountId" FROM reports) AND coalesce("standing", "state") IN ('ready', 'file', 'check') AND NOT (coalesce("standing", '') = 'check' AND "state" = 'file') ORDER BY "value" DESC LIMIT 10`

   Every sum of this table is an estimate, because Amazon sets the price of a unit. Only a paid claim is exact.

6. Say in one line each what is filed and waits, with its sum, and how many claims are over: refused, ended, closed or expired. Neither is money to ask back. Leave out what is paid, cleared or skipped, unless the person asks.

A workspace with the deliverable Amazon Reimbursements has the claims of this table filed and followed by Membrane's team. Look for it with `list-deliverables`, which answers several pages. It counts only when its stage is production. Then the person has nothing to file. Say what is ready and that the team files it, what is filed and waits, and what the claims that need input wait on from them. When the deliverable states what filing costs, say it beside the sum.

**A check that is `off`.** Offer the ones that fit what the person asked. Membrane's team turns a check on: ask them for it after the person's yes, as the `membrane` skill says. The check judges the account on its next run, so its answer is not there in this conversation.

**The connections.** Run `list-connections` once, always: it tells what the checks cannot read. A connection works when its `state` is READY.

- Seller Central: the connection that lists its stores in `marketplaces`, under `parameters`. Others of that name do not count here. Membrane reads one store of each account: the one in `marketplaceId`, and without it the store of the United States when the account sells there. Name the other stores as not checked. In a store outside the United States, of the table only `a-removal-not-returned`, `a-inbound-problem-fee`, `a-high-returns`, `a-aged-surcharge`, `a-excess-stock` and `a-low-inventory-fee` judge. The others count US dollars only: name them as not checked for that account.
- Amazon Ads: the connection with an `advertiser` under `parameters`. Without a working one nothing new about the ads comes in. What the two ads checks say then comes from what was read before: say so. Another connection with the same `connectorId` is an ads connection too. When it does not work, name it: its ads are not checked, and you offer to connect it again.

When one of them is missing, does not work, or is not connected to the checks, offer to connect it. The person does that in Membrane, at a link you give them:

1. Look for the screen that connects it. Run `list-screens` with `search` set to `Reimbursements` for Seller Central, or to `Amazon Ads Review` for Amazon Ads. Then run `get-screen-controls` with the `id` of that screen as `screenId`. When a row of its `connections` has `bound` set to false, the screen shows a button that connects the account and hands it to the checks. The link is the `url` of the workspace's Home, as `start-here` gives it, with `/screens/` and the `number` of the screen after it. Say which button to press: Connect Amazon Seller Central, or Connect Amazon Ads. The person uses it even when a connection works already, and signs in once more there, because the checks do not have the other one.
2. With no such row, call `start-here` with `orgWorkspaceId` set to the workspace key. A connection that waits on the person is an item of kind `connection`, with a `url`. Give them that `url`.
3. When `list-connections` holds no such connection at all, make one after the person's yes: run `create-connection` with `run-write` and `connectorKey` set to `amazon/amazon-seller-central`, or `amazon/amazon-advertising` for the ads. Then do step 2 again. Never make a second one beside a connection that is there.
4. When the connection is there and `start-here` does not name it, it waits on Membrane's team. Ask them, as the `membrane` skill says.

## Start free

A person without these checks can have them for free, in their own workspace.

1. Take the workspace from `start-here`. Signing in to Membrane gave the person one, and it may still be empty. When the answer names none, give them `homeUrl`: opening it makes one, and Membrane asks there what their business is. Then call `start-here` again.

   Say what starts, and ask for one yes: to the start of the checks, and to their first read as soon as an account is connected. The checks run in their workspace, with no job, no agreement and no charge. The person connects Seller Central, and Amazon Ads when they advertise. Membrane reads their fees, stock, orders, returns and ads into their own workspace, and changes nothing on Amazon. It reads one store of each account. About half of the checks about money, and all that judge ads, count US dollars only: say so when they sell in another country. Say how long the first read takes, from the table in step 4, and how they can have their data deleted, as `start-here` states it.

2. After their yes, start the three deliverables of this table. Run `start-deliverable` with `run-write`, `workspaceId`, and the `offer` and the `deliverableKey` of a row. Wait for each answer before you start the next:

   | `deliverableKey`                     | `offer`                                                                 | What it does                   |
   | ------------------------------------ | ----------------------------------------------------------------------- | ------------------------------ |
   | `amazon/amazon-management`           | `offers/amazon-seller-central-management-the-whole-console-run-for-you` | Checks fees, stock and returns |
   | `amazon/amazon-reimbursement-claims` | `offers/amazon-inventory-inbound`                                       | Looks for what Amazon owes     |
   | `amazon-ads/amazon-ads-review`       | `offers/amazon-ads`                                                     | Judges the ads                 |

   When a start is refused, its part is not checked. Say what the answer names, and ask Membrane's team, as the `membrane` skill says. When `list-screens`, `list-connections` or `list-checks` answers an empty list after the starts, the workspace still fills up. Read it again, and make no connection while it is empty.

3. Connecting an account already starts a part of the first read, so give no link before the person's yes to that read. When you skipped step 1, say now what it says about the first read, ask for their yes, and wait for it. Then do "The connections" above. Give them the link of the screen Reimbursements, and that of the screen Amazon Ads Review when they advertise. Ask them to say when an account is connected. An account is connected when the row of its screen has `bound` set to true and `list-connections` shows it as READY. Amazon Ads can follow later.
4. Membrane reads Seller Central and judges the account each night. It looks for claims and reads the ads only when somebody starts that. Run the routines below only after the person's yes to the first read: ask for it when they have not given it in this conversation. Then start all of them, so that the person need not wait. The button Connect Amazon Seller Central starts `amazon-claims-audit` by itself, and Connect Amazon Ads starts `amazon-ads-structure-pull`. Each line of this table is a routine. `amazon-checks` needs what `watch-pull` wrote, and `amazon-ads-reports-pull` needs what `amazon-ads-structure-pull` wrote. `amazon-claims-audit` needs none of them. Leave out the first two when any check already says ok or bad, the third when the last audit read something, and the last two when `amazon-ads/read-ads-review` answers:

   | Routine                     | What it does                     | How long                                              |
   | --------------------------- | -------------------------------- | ----------------------------------------------------- |
   | `watch-pull`                | Reads Seller Central             | Half an hour, and some hours for a large account      |
   | `amazon-checks`             | Judges the account               | A few minutes                                         |
   | `amazon-claims-audit`       | Looks for what Amazon owes       | Half an hour. Only when Seller Central is connected   |
   | `amazon-ads-structure-pull` | Reads the campaigns              | Half an hour. Only when Amazon Ads is connected       |
   | `amazon-ads-reports-pull`   | Reads what the ads cost and sold | An hour or more. Its `input` holds `lookbackDays`: 60 |

   No routine judges the ads: the action `amazon-ads/read-ads-review` does it when you run it, from what the last two read.

   To run one, get its `id` from `list-routines` with its `key`. Run `run-routine` with `run-write` and that `id`: it answers the `id` of a run at once. When it answers `started` as false, a run is on its way already, and you wait for that one. Then run `get-routine-run` with the `id` of the run, `wait` set to true and `timeout` set to 60, until its status is no longer `running`.

   `amazon-checks` ends at once and starts another run, which judges the account. It starts one for each deliverable that holds the checks. Run `list-routine-runs` with `routineId` set to its `id`, and wait in the same way for each run newer than the one you started before you read the checks.

   So Seller Central, the claims and the ads can run side by side. A run that has started goes on without this conversation. The next one in the table does not start by itself: you start it when the one before it has ended. When one takes longer than the person wants to wait, say what is running and what is still to start, and that they can ask you again later today.

   When they come back, go on where it stopped. Run `list-routine-runs` with the `routineId` of each routine that is left. Wait for a run that is still `running`. For the ads, leave out a routine whose newest run is a `success`. In a new conversation you cannot see the yes they gave before: answer first with what is there, say what is still to run and how long it takes, and ask for their yes once for all of it.

5. Then read the checks, the claims and the ads as above. When a routine is not there, or its run is refused or fails, its part is not checked. Say what the answer names as missing. When it names nothing and the connection shows as READY, do not send the person to sign in again on a guess: ask Membrane's team, as the `membrane` skill says.

The checks find the money. The person asks for it back and changes the ads themselves, with your help. When they want Membrane's team to do that for them, follow the `membrane` skill.

## An invoice of a warehouse, a freight company or a carrier

The person gives you the invoice, and the contract or the rate card when they have it. Read every line: the invoice's number, the date, the service, what it is about (an order, a tracking number, a pallet), the quantity, the rate and the amount. Compare the number of lines and their sum with the invoice before you go on. When the session can run code, do the arithmetic with code.

Give each line at most one of these, in this order:

1. **Charged twice.** The same service, the same reference, the same date or period and the same amount as an earlier line, on this invoice or another one. A line with no reference is never a duplicate. The amount is the money. When the date or the period differs, a service that comes back, such as the storage of a pallet each week, is charged right. A service that happens once, such as the pick and pack of an order, is then a question for the warehouse and in no sum. When the lines state no date and no period, the repeat of a service that happens once is charged twice, and the repeat of one that comes back is a question.
2. **Above the rate card.** The rate is above the card's rate for the same service. The difference times the quantity is the money.
3. **Wrong sum.** The quantity times the rate is less than the amount, by more than a cent. The difference is the money.

A line that states no reference, or neither a quantity nor a rate, cannot be judged by the rule that needs it. Count such lines and say what was not checked on them.

A credit is a line with a negative amount. Take it off the money of the line it pays back.

Then add to the sum of the lines what the invoice states beside them, such as tax, a minimum fee, a discount, a payment or an earlier balance, and compare that with the total it asks for. When the total is higher, the difference that nothing on the invoice explains is the money: that is a finding, and no sign that you misread a line. A fee stated beside the lines that is not on the rate card is a question, as below.

A service that is not on the rate card is a question for the warehouse. State what it charges apart from the money to ask back. When a service has several rates and you cannot tell which one a line falls under, ask the person.

The amounts of the findings of an invoice add up to one sum to ask back. Without code, write out each multiplication and the running sum, and tell the person that the sums are worked out by hand.

Without a rate card, say that the rates are not checked. The invoice alone never tells whether the warehouse did what it charges for. Say so.

## Tell the person

First leave out what is too small to act on: every finding under $100, or under 100 in the currency of its account. A finding is one check of one seller account with its alerts added up, or the claims of one account that are ready, that are to be looked at first, or that are filed. Measure a fee that is stated for a week over four weeks. A lost Buy Box has no sum of its own: measure it by the sales its alerts say are at stake, added up. A finding with no sum to measure stays, such as listings that cannot be bought or the search terms, because its size is unknown. When only some of the listings that cannot be bought state the sales at stake, the finding stays with all of them, because the size of the rest is unknown. What the person asked about by name, such as one fee or one invoice, you tell whatever its sum.

Then answer from what stays:

1. Say in one or two sentences what there is to get, each sum with what it is and the days it covers.
2. Name the one thing to do first, and how. When the time to file a claim or to pay an invoice ends within 30 days, it is that. A charge that is coming is no such deadline. Otherwise it is the largest sum they can act on themselves, whether money to ask back or a cost to stop. The cost of excess or aged stock is not it, as the rules below say. What Membrane's team files for them is not their step. With no such sum, it is the step of an alert of `amazon/buyable` or `amazon/buy-box`, when there is one: of several, the listing that sold last. Otherwise it is the first of these that is missing, and you offer it: the connection to Seller Central, the checks that are off for a connection that works, then Amazon Ads together with its two checks.
3. List the rest, largest first, one line each, with the step the alert states. When it states none, say what to look at first, and never make up a rule of Amazon.
4. Say what is not checked, in one line and in the person's words: every check of the table, and `amazon/buyable` and `amazon/buy-box`, that is `unknown`, `off` or not in the list, and Seller Central, Amazon Ads or an invoice when it was not there. The table covers Amazon alone. When the list holds other checks that are `bad`, of Amazon or of another store, name them in one line. They are not on the page. When you left out findings under $100, say in one line how many, and name them when the person asks. When you left out none, do not mention it. When `list-connections` shows a store that no check reads, say that its sales were not looked at. When you read an invoice alone, one line does: Amazon and the ads were not looked at.

Rules:

- State a sum, a date or a count only as Membrane or the invoice states it, or as worked out exactly from such figures.
- Add up only alerts of one check that name the same days, or the alerts of one ads check as step 7 says. Never add up two checks: a fee already paid, a monthly cost and a loss on ads are different money.
- A fee that was charged right is not money to ask back. It only stops from now on.
- What `a-excess-stock`, `a-aged-surcharge` and `a-aged-storage-fee` state is no saving: selling or removing the stock has a cost of its own. Name it apart.
- Never turn 30 days into a year.
- Not checked is unknown. Never call it fine, and never count it as zero.
- Amazon and the warehouse decide on a claim. Say "you can ask for", never "you will get".

Change nothing in the person's accounts from this skill. When they want a claim filed, an ad changed or a warehouse asked, show the step and wait for their yes. For work Membrane's team does, follow the `membrane` skill.

## A page to share

After the answer, offer one page with the findings, and write it at once when the person asked for a report. Write it as one HTML page in the form this session offers, such as an artifact, a document or a file. It names their products and amounts, so ask before you put it anywhere others can open it.

Use the style and the parts below as they stand. Put the sums and the words in place of the brackets, repeat a part for each finding or item, and leave out a part that has nothing to say. Load nothing from another place: no font, no picture and no script. Escape the names of products for HTML. Write a sum with the cents only when it is stated with them. A finding on the page is one check of one seller account with its alerts added up, the claims that are ready, or one invoice with its errors added up. What was too small for the answer is not on the page either: no card, no ticket and no step. Claims that are filed and wait have a ticket of their own and no card. The company is the name of the workspace. With several seller accounts, each ticket, step and card names its account. They can belong to two companies: say which accounts are on the page, and ask whether they go together before anyone else sees it.

```html
<!doctype html>
<html lang="en">
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>[Company]: where the money goes</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }
    body {
      background: #f2ede3;
      color: #17171b;
      overflow-wrap: anywhere;
      font:
        16px/1.5 system-ui,
        sans-serif;
    }
    main {
      max-width: 1040px;
      margin: 0 auto;
      padding: 28px 24px 56px;
    }
    h1,
    h2,
    .sum {
      font-family: 'Iowan Old Style', Palatino, Georgia, serif;
      font-weight: 600;
      letter-spacing: -0.015em;
      line-height: 1.08;
    }
    h1 {
      font-size: clamp(38px, 8vw, 76px);
      max-width: 15ch;
      margin-top: 44px;
      text-wrap: balance;
    }
    h2 {
      font-size: clamp(28px, 5vw, 42px);
      margin: 72px 0 20px;
    }
    h3 {
      font-size: 20px;
      line-height: 1.25;
    }
    mark {
      background: linear-gradient(transparent 16%, #f2cf5b 16%, #f2cf5b 88%, transparent 88%);
      color: inherit;
      padding: 0 0.1em;
    }
    small,
    .soft {
      color: #4a4843;
    }
    small {
      display: block;
      font-size: 14px;
    }
    ul {
      list-style: none;
    }
    .top,
    .row {
      display: flex;
      justify-content: space-between;
      gap: 4px 18px;
    }
    .row > * + * {
      flex-shrink: 0;
      min-width: min-content;
      max-width: 45%;
      text-align: right;
    }
    .lead {
      font-size: 18px;
      margin-top: 20px;
      max-width: 60ch;
    }
    .tickets {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 18px;
      margin-top: 40px;
    }
    .ticket {
      background: #fbf8f1;
      border: 1.5px solid #17171b;
      box-shadow: 6px 6px 0 #17171b;
      padding: 20px;
      container-type: inline-size;
    }
    .ticket .sum {
      font-size: clamp(28px, 17cqi, 44px);
      margin: 6px 0;
    }
    .late {
      border-left: 4px solid #b8321f;
      margin-top: 32px;
      padding-left: 16px;
      max-width: 70ch;
    }
    .steps {
      border-top: 1.5px solid #17171b;
    }
    .steps li {
      border-bottom: 1px solid #c9bfab;
      padding: 16px 0;
    }
    .steps .sum,
    .card .sum {
      font-size: 28px;
      white-space: nowrap;
    }
    .card {
      background: #fbf8f1;
      border: 1.5px solid #17171b;
      margin-top: 22px;
      padding: 26px 24px;
    }
    .items {
      margin: 18px 0;
    }
    .items li {
      border-top: 1px solid #c9bfab;
      padding: 12px 0;
    }
    .bar {
      background: #b8321f;
      border-radius: 0 4px 4px 0;
      height: 8px;
      margin: 7px 0;
      min-width: 2px;
    }
    .back .bar {
      background: #5f9a63;
    }
    .do {
      border-top: 1.5px solid #17171b;
      padding-top: 14px;
    }
    .open li {
      border-bottom: 1px dashed #17171b;
      padding: 10px 0;
    }
  </style>
  <main>
    <div class="top soft"><b>[Company]</b><span>[Day of the report]</span></div>

    <h1>
      [One short sentence with the sum to act on first, such as: You can ask Amazon for <mark>up to [sum]</mark>.]
    </h1>
    <p class="lead soft">
      [How many checks of the table judged, how many of them found something, and how many could not judge or do not
      run. When findings under $100 are left out, how many.]
    </p>

    <div class="tickets">
      <div class="ticket">
        <b>[Ask for it back, Lost on ads, Costs you can cut, or Filed with Amazon]</b>
        <p class="sum">[Sum]</p>
        <small
          >[What it is and its days, "at the most" or "by estimate" where that is so, and how many more are
          below]</small
        >
      </div>
    </div>

    <p class="late"><b>[How many claims are over.]</b> [How many of them expired, with their sum.]</p>

    <h2>Start with these</h2>
    <ul class="steps">
      <li class="row">
        <div>
          <h3>[Finding]</h3>
          <p class="soft">[The step to take, and its deadline]</p>
        </div>
        <div>
          <p class="sum">[Sum]</p>
          <small>[Days]</small>
        </div>
      </li>
    </ul>

    <h2>What we found</h2>
    <div class="card back">
      <div class="row">
        <h3>[Finding]</h3>
        <div>
          <p class="sum">[Sum]</p>
          <small>[Days]</small>
        </div>
      </div>
      <p class="soft">[What happened, in one or two sentences]</p>
      <ul class="items">
        <li>
          <div class="row"><b>[Product, ad or invoice line]</b><b>[Sum]</b></div>
          <div class="bar" style="width: 100%"></div>
          <small>[Why it counts]</small>
        </li>
        <li class="soft">[How many more there are, and their sum]</li>
      </ul>
      <p class="do"><b>What to do:</b> [the step]</p>
    </div>

    <h2>What we did not check</h2>
    <ul class="open">
      <li><b>[Check or source]</b> <span class="soft">[what it needs]</span></li>
    </ul>

    <p class="lead soft">Found with Membrane.</p>
  </main>
</html>
```

- **The first sentence.** With no sum to act on, it says what waits, such as: <mark>[Sum]</mark> is filed and waits for Amazon. With nothing filed either, it says how many listings cannot be bought or have lost the Buy Box. With none of these, it says that the money checks that ran found nothing, or nothing of $100 or more when you left something out, or that none of them runs yet, and never that no money is lost.
- **The line under it.** When `amazon/buyable` or `amazon/buy-box` ran, it says so too, because the table does not hold them. For an invoice alone, it says how many lines you read and how many errors they hold, and the last line of the page says: Found with the Find money skill of Membrane.
- **The figures on top.** At most four tickets, one for each kind of money: what to ask back, what ads lost, what costs can be cut, and what is filed and waits. A ticket holds the largest finding of its kind, never a sum of two findings, and its last line says how many more cards of that kind are below. The days of claims are the day of their audit. When Membrane's team files the claims, it says that too. What excess or aged stock costs goes in a card only: in no ticket, not in its count of cards, and in no step.
- **The cards.** One for each finding, the largest first within its kind, with at most five items, and a last line for the rest. The items of an invoice are its errors. A question for the warehouse is the last line of its card, with what it charges, and is in no sum. The width of a bar is the item's share of the largest item of its card, in percent. A card about money to ask back has the class `back`, which makes its bars green. The bars of a loss or a cost stay red. Listings that cannot be bought, or that have lost the Buy Box, get a card with their count and their names, with no sum and no bar. When there are more than five, its items are the causes, each with its count and its names. Search terms get a card with the campaigns that hold the most, each with what its terms cost and brought in words, and with no sum and no bar. An item with no sum has no bar.
- **The steps.** At most four: the one thing to do first, then the others in the order of the answer. What Membrane's team does is not in them. A step with no sum, such as a check to turn on, leaves out the sum and its days.
- **What was not checked** is always there when anything was not. What needs the same thing stands on one line together.

When they want to post it in public, write a second page from the same style: the heading "We went looking for lost money. Here is what we found.", the tickets, and nothing else. It names no company, no product and no person. Show it to them before anyone else sees it.