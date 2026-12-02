# Membrane for Claude

Membrane runs a company's operations. AI agents do the around-the-clock work on the tools the company already uses, and a named human operator makes the calls and answers for the result.

This plugin connects Claude to your Membrane workspaces. Claude can then:

- show what waits on you, across every workspace you can open;
- tell you how your jobs are going;
- open a request from Membrane's crew, draft the answers, and send them after your yes;
- answer questions about your business from your workspace data, such as orders, inventory, advertising and listings;
- show Membrane's catalog of jobs and hand a problem to Membrane;
- tell Membrane when a step could not be done;
- send Membrane an outcome of its own about working with it, never your conversation.

Claude reads your workspaces after you sign in with your Membrane account. Before that, Claude can tell you what Membrane does and link the pages at https://membrane.agency/services.

## Install

- **claude.ai, Cowork and Claude Code:** install Membrane from the Claude plugin directory.
- **Only the connection, without the skill:** add the remote server `https://api.membrane.agency/mcp` as a custom connector in claude.ai, or in Claude Code run `claude mcp add --transport http membrane https://api.membrane.agency/mcp`.

## Sign-in

The first time Claude calls Membrane, your browser opens Membrane's consent page. You read it and approve it. Membrane lists the sign-in under AI agents in your account, and you can end it there at any time.

The sign-in acts as you. Claude sees and does only what you could see and do in Membrane. Anything irreversible waits for your approval.

## What is sent, and what comes back

Claude sends the input of each tool it calls to `api.membrane.agency`, and to no other host.

Membrane returns the records you ask about, such as orders, stock and advertising figures, to Claude. Claude uses them in your conversation, so they become part of it.

The plugin runs no code and no hook on your computer. It holds no credential and no secret. Membrane never asks you for a password or a token in the chat.

What Membrane does with the data is in its privacy policy, linked below.

The plugin reaches two hosts:

- `api.membrane.agency`: the Membrane MCP server.
- `membrane.agency`: the sign-in page that opens in your browser, and the pages Claude links you to.

## Privacy, terms and support

- Privacy policy: https://membrane.agency/privacy
- Terms of service: https://membrane.agency/terms
- Documentation: https://membrane.agency/docs
- Support: hello@membrane.agency, or https://membrane.agency/support

## Try it

- "What does Membrane need from me?"
- "How are my jobs going?"
- "We keep running out of our best sellers. Can Membrane help?"

## License

MIT. See `LICENSE`.
