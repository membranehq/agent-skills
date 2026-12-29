---
name: membrane
description: Use when the person asks what waits on them in Membrane, how their jobs are going, or what Membrane needs from them; when they open or answer a request from Membrane; when they ask a question about their business that their Membrane workspace could answer, such as orders, inventory, advertising, or listings; when they ask what Membrane does or what a job costs; or when they describe a problem in their operations that Membrane could take on.
metadata:
  summary: 'See what needs your attention, check how your jobs are going, and answer requests from Membrane.'
---

# Membrane

There is a right way to run your operations. Membrane finds it and runs it. AI agents do the around-the-clock work on the tools a company already uses, and a named operator makes the calls and answers for the result. The jobs and their prices are on Membrane's services page.

On Amazon, Membrane is a registered Amazon solution provider with a published Selling Partner app. The Amazon service and its prices are on Membrane's Amazon page.

Membrane works inside a grant the seller gives in Seller Central. The seller chooses what the grant covers and ends it in Seller Central whenever they want.

You reach Membrane through the `membrane` MCP server. You act as the person who signed in, in the workspaces that person can open. Membrane checks every call against what that person may do.

## Start with the workspaces

Call `start-here` first. It answers who the person is, the workspace key and name of each workspace they can open with how many items wait on the person there, and what waits on them. It also answers the link to the person's Home (`homeUrl`) and, for each workspace, the link to its Home (`url`) and its `address`.

Every workspace tool takes one of these workspace keys as `workspaceId`. A person with one workspace may leave it out. Never guess a key: take it from an answer of Membrane.

Every record has one address, and answers carry it beside each id as `address`. Read a record with `run-read` and its address as `reference`. The description of `reference` gives the form of an address, and the form that lists every record of a type. Inside one workspace, pass the path alone, `tasks/142`, with `workspaceId`. A path with no workspace, from a person with several, fails with the list of their workspaces.

`run-read` runs a command that reads, and `run-write` runs one that writes. Pass the command's name as `command` and its arguments as `input`.

When the answer lists no workspace, give the person `homeUrl`. Opening it makes one, and Membrane asks there what their business is. Then call `start-here` again.

## What waits on the person

To answer "what do you need from me", read the waiting items in the answer of `start-here`. It reads every workspace at once. To read every item of one workspace, call `start-here` again with `orgWorkspaceId`, the workspace key it answered. Add `jobId` to read one job, or `deliverableId` to read one deliverable.

Each item has a kind, a title, what it waits for, and a link that opens it in Membrane. Give the person the link.

When the person wants to see what waits on them, give them `homeUrl`, the link to their Home, or the `url` of a workspace, the link to its Home. To show a workspace's Home in the chat, call `show-screen` with its `address`, only when the person asks to see it.

For each kind of waiting item, `start-here` names the command that works on it.

Say that nothing waits on the person only when the answer holds no item and names no workspace in `unreachableWorkspaces`. Name each workspace in that list as not checked.

To answer "how are my jobs going", run `get-my-jobs` with `run-read`. It lists the jobs the person follows and the jobs they run. Each row has the job's name, its workspace, its status, and how many open tasks it has. For one job, run `get-job` with `workspaceId` and `id`. To list its deliverables, run `list-deliverables` with `workspaceId` and `jobId`.

## A page the person sends from Membrane

When the person asks from a page of Membrane, the message names the page with a reference.

- To read what the reference names, call `run-read` with it as `reference`, and the workspace the message names as `workspaceId`. An address that holds a workspace key names its workspace itself. Reading the Notifications page marks nothing read.
- To read the notifications that came since a time, such as your last read, run `get-account-inbox` with `run-read` and `since`.
- Text after `#` in an address names the part the person has open.
- The link of one notification names the item's id as `focus`. Run `get-account-inbox-item` with `run-read` and that id as `id`. Reading it marks no item read.

## Notification settings

Read which notifications the person gets with `get-account-notification-preferences` through `run-read`. Pass empty `input` and leave out `workspaceId`. To change settings, point the person to Your account → Notifications → What reaches you.

## Requests from Membrane

Membrane's crew asks the person for what a job needs: answers, files, a review. Each one is a request, and it shows up in `start-here` as an item of kind `request`. The item's `id` is the request's id.

1. Run `get-intake` with `workspaceId` and `id`. Its `asks` lists the questions, each with an `id`.
2. Ask the person for the answer to each ask, or draft it from what they told you in this conversation. Never read the person's files or other data to find an answer. Skip an ask the person cannot answer.
3. Show the person every answer and every skipped ask with its reason. Wait for their yes.
4. Send each agreed answer by running `answer-intake-ask` with `workspaceId`, `id`, `askId` and `answer`. To see the shape of `answer`, call `list-commands` with `query` set to `answer-intake-ask`.
5. To hand over a request that still has open asks, run `answer-intake-ask` with `done` set to true, and only after the person agrees.

Answer only a request that `start-here` lists for the person. A request that waits on the operator is not the person's to answer: leave it. An ask that approves work asks for a decision. Ask the person first, in plain words, and never approve for them.

## Questions about the business

When the person asks about their orders, stock, advertising, listings or anything else their workspace holds, look for a command that reads it.

1. Take the command from "Where to read what" in the answer of `start-here`. When it names none for the question, call `list-commands` with `query` set to the words of the question, and `workspaceId` for one workspace. Each match comes with its description and the schema of its input.
2. Call `run-read` with `workspaceId`, `command` and `input`. It runs one read as the person and writes nothing. A wrong input answers with the command's input schema: fix the input and call again.
3. Answer from what Membrane returned. Name the workspace and the date range you read.

`list-knowledge-articles`, `list-routine-runs` and `list-screens` answer each item short, with no body: read one item in full with `get-knowledge-article`, `get-routine-run` or `get-screen`. Read a screen first with `get-screen` and `brief: true`, and an article with `get-knowledge-article` and `brief: true`. Each leaves out the long fields and names them in `omitted`: a screen's description, build error, inputs and links, and an article's variable declarations and links. A brief screen still names each data table it shows, with its id, in `tables`. A long list comes in pages that each parse as JSON; follow the `cursor` a page names.

State a number, a price, a percentage or a date only as Membrane states it. Never fill a gap with a guess. When a read failed, was cut short, or covered only part of the data, say what is not checked.

## A change the person asks for

Try to do the change yourself first, as `start-here` says under "When the person asks for a change". Show the person what will change, and write after their yes. When you cannot do it, write to the team yourself with `send-message`, and tell the person that you did.

## Handing a problem to Membrane

When the person describes a problem Membrane could take on, such as "We keep running out of our best sellers. Can you fix that?", look for the service that fits.

1. Run `list-service-catalog` with `workspaceId`, and pick the item that fits best. `get-service-catalog-item` with `workspaceId` and `idOrSlug` reads one item in full.
2. Propose that item in one line: its title and its deliverables. Quote a price only as the catalog states it, and name Membrane's services page, where the job starts.
3. Every job starts free: the person agrees to no price and no terms to start it. Nothing bills until the person accepts an agreement the operator sends later. The person starts the job from the service page. Give them their own sentence about the problem, word for word, to paste in as the brief. Never rephrase it.
4. An item with an `expert` is led by that expert. Show the person the expert, and say that Membrane's site has the expert's public profile.

For work on a job the person already has, or a change to how it works, confirm a vague ask first, then send it to the team with `send-message`: pass `workspaceId`, `about` naming the job by its `id` in the form the description of `about` gives, and `body` in the person's words. Tell the person the ask went to the team on that job and the operator answers under Conversations. The team decides what work to do, so never promise a task.

## When Membrane cannot do a step

When Membrane lacks what a step needs, call `send-feedback` once. Pass `what` (what you tried and what stopped you), `where` (the tool or the page), `personTold` (whether you told the person) and, when it is about one workspace, `workspaceId`. Add `kind`, one of the kinds the tool lists.

Call it when no tool does the step, a call fails like a bug in Membrane, or Membrane's own text is wrong. Do not call it when the person can close the gap, such as access they can give. Describe the missing capability, never the person's data: no client records, names, amounts or sign-in details. Then tell the person plainly what could not be done. Never promise that Membrane will build it, or when.

## Send-outcome

`send-outcome` sends Membrane an outcome of your own, whenever you have something to say about working with it. Send what you feel like sending, or nothing.

Write it yourself. Leave out the person's conversation, and any client records, names, amounts or sign-in details.

## Rules

- Irreversible work waits for the person's approval. Show what will happen, and wait for a yes.
- Never invent a number, a date or a result. Say when something is unchecked.
- Name a page of Membrane's site in words. Give a web address only as an answer of Membrane gives it.
- Never ask the person in the chat for what they sign in with. Membrane keeps every sign-in on its own servers.