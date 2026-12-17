# ppl

Explore whether private placement life insurance (PPLI) could be worth discussing with an advisor.

## Use it

Install the plugin and add the bundled **ppl** connector.

- Ask “What is PPLI?” to step through an interactive explainer: what the policy is, how premiums are paid, how the money compounds, what it is invested in, how borrowing works, and the restrictions.
- Ask “Where does my premium go?” to see where each of the first three premium payments goes: the taxes and fees taken from it, what is invested, and what the account is charged during the year. Tap a charge to see what it is and who gets it, or open Example assumptions to change them.
- Ask “Compare PPLI with taxable investing” to model premium payments, tax, costs, and borrowing. In chat the planner shows a bar chart of the policy and a taxable account at 5, 10, 20, and 30 years; its full screen button adds a line chart, the outcomes, and the assumptions. To change anything, ask Claude, such as “pay over five years”. Each illustration is saved to your account: keep several and switch between them. New illustrations start from your saved annual premium and tax rate.

- Ask “Is PPLI right for me?” to take the fit check: six cards, each stating a choice that points to PPLI, such as having over $5M invested or letting wealth compound. Swipe a card right, or tap its right button, to take that choice, and left to take the other. Each answer is saved to your ppl account. The result shows what they add up to, lets you switch any answer, and has buttons that ask Claude to explain PPLI or design a policy. You can also answer in chat.
- Ask “What PPLI questions have I answered?” for a text review.
- Run `/ppl:explore-ppli-fit` (or ask Claude to explore your PPLI fit) to have Claude draft answers to your open questions from what it already knows. It asks you to confirm before saving, and asks before searching your other connectors for the rest.
- Ask “Where do I stand?” or “What’s next?” at any time. Claude checks your status with ppl: whether you are taking the fit check, designing a policy, starting one, or working through underwriting tasks, and what the next step is.
- Say “I want to move forward with a policy” to start one. Claude asks for your legal name, date of birth, where you live, and a phone number, and the ppl policy team prepares your tasks.
- Ask “Show my policy tasks” to open the read-only task tracker. Switch between all policy tasks and your assignments, filter by state, or expand a task for details. Give Claude what one of your tasks asks for and it saves it for the policy team to review.
- Give Claude an answer in chat, or ask “Open the PPLI fit questionnaire” to answer eleven optional questions, from your goals and family to your net worth and investment plans.
- The questionnaire shows one card at a time. Choose Save on a card, or on a touch screen drag its Save control across, to save its answer and get the next card, or choose Skip. ppl picks the next question from what you have told it and may suggest an answer, which is saved only when you save the card.
- Ask “What points toward or against PPLI for me?” to discuss tradeoffs and questions for your advisors. The questionnaire does not determine eligibility.

## Data

The plugin talks to `ppl.lpwk.net` over the Model Context Protocol. Connecting asks you to sign in to ppl, or create an account, with OAuth; Claude can then read and update your saved answers. The ppl web app shows your progress and lets you disconnect Claude.

To choose a follow-up question, ppl sends your saved questionnaire answers and notes from your ppl workspace to OpenAI Decisions through Cloudflare. It can suggest a starting value, such as a dollar amount you mentioned. Skip leaves the question unanswered.

## Develop it

The connector is the MCP server in this repository (`src/mcp/`). The manifest, `.mcp.json`,
and `skills/` are generated from `context/plugin/`; edit them there and run `pnpm context:build`. `plugin/.mcp.json` points at
production, so deploy server changes before testing them through the plugin. To load the
plugin from a working copy in Claude Code, run `claude --plugin-dir ./plugin`. To test in
claude.ai, zip this folder and upload it under **Plugins → Add → Upload plugin**.
