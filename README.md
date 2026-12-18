# PPL Insurance

PPL Insurance connects Claude to your PPL Insurance account, so Claude can help you find out whether private placement life insurance (PPLI) fits your situation, learn how it works, and request a consultation with the PPL Insurance team, all without leaving Claude.

**Not insurance advice.** PPL Insurance and Claude give general educational information, not insurance, investment, tax, or legal advice. The fit check and Learn more pages use published ranges and examples, not quotes. Talk to a licensed insurance professional and your own advisers before you decide anything.

PPLI is a life insurance policy that holds investments such as hedge funds and private credit. Their growth is not taxed while it stays in the policy, and it can pass to heirs as a tax-free death benefit. It is often a fit for people with over $5M invested, such as after an exit or other liquidity event, yet few have heard of it.

With PPL Insurance, Claude can:

- Open the fit check, six cards you swipe to see whether PPLI suits you. Its result can open Learn more or Complete your profile in place.
- Open Learn more, short interactive pages on the basics, case studies, where each premium dollar goes, the steps to a policy, the rules, trusts and other structures, and advanced topics.
- Open Complete your profile, your goals, family, and finances, or fill in what it already knows from its memories and your connected accounts and confirm it with you first.
- Save any answer you give in chat, and tell you where you are and what to do next.
- Ask the PPL Insurance team to get in touch for a consultation once your profile is complete. No tool quotes, applies for, or binds a policy.

None of this deletes anything or reaches a service outside PPL Insurance. You sign in with OAuth, and your answers stay in your PPL Insurance account, where you can review them and disconnect Claude at any time. PPL Insurance gives general educational information, not insurance, investment, tax, or legal advice.

## Set it up

You need a Claude plan that allows connectors, and a PPL Insurance account, which you can create when you first connect.

1. In Claude, open the Connectors directory, find PPL Insurance, and choose Connect. To add it by URL instead, add a custom connector with `https://ppl.insure/mcp`.
2. Sign in to PPL Insurance, or create an account, and choose Allow.
3. Turn PPL Insurance on in a conversation and ask one of the things to ask below.

In Claude Code or Cowork, install the PPL Insurance plugin instead. It includes the connector and the `/ppl-insurance:get-started` command, which walks you through the fit check, Learn more, and your profile.

## Things to ask

- “Is PPLI right for me?” opens the fit check, six cards you swipe to see whether PPLI suits you.
- “Teach me about PPLI” opens Learn more, short interactive pages from the basics to trusts and advanced topics.
- “Complete my profile” opens your profile questions, from your goals and family to your finances. Claude can fill in what it already knows and checks with you before it saves anything.
- “Where did I leave off?” shows your next step and what you have answered so far.
- “I'd like a consultation about PPLI” asks the PPL Insurance team to get in touch, once you have answered every profile question. It does not quote, apply for, or bind a policy.

## Links

[Docs](https://ppl.insure/docs) · [MCP server reference](https://ppl.insure/docs/mcp) · [Support](https://ppl.insure/support) · [Privacy](https://ppl.insure/privacy) · [Terms](https://ppl.insure/terms)

## This repository

This is the Claude plugin for PPL Insurance: its manifest, its connector (`.mcp.json`, which points at https://ppl.insure/mcp), its skills, and its commands. Each release is generated from the PPL Insurance source, so edits made here are overwritten. To load it from a clone in Claude Code, run `claude --plugin-dir <path to the clone>`.
