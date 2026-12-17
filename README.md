# PPL Insurance

Learn how private placement life insurance (PPLI) works, check whether it fits your situation, complete your profile, and start a policy.

## Use it

Install the plugin and add the bundled **PPL Insurance** connector.

- Ask “Teach me about PPLI” to open Learn more: short interactive pages on the basics, two case studies, where the money goes, the steps to a policy, the rules, trusts and other structures, and advanced topics. Ask “Where does my premium go?” to open its page on the taxes and fees taken from each payment, what is invested, and what the account is charged during the year. Design your strategy asks Claude to start designing one.

- Ask “Is PPLI right for me?” to take the fit check: six cards, each stating a choice that points to PPLI, such as having over $5M invested or letting wealth compound. Swipe a card right, or tap its right button, to take that choice, and left to take the other. Each answer is saved to your PPL Insurance account. The result shows what they add up to, lets you switch any answer, and has two buttons that open right there, and Claude knows what you see: Learn more opens the Learn more pages, and Design your strategy opens Complete your profile, where you can ask Claude to fill it in. You can also answer in chat.
- Ask “Where did I leave off?” to see your next step and review answered and unanswered questions from the fit check and your profile.
- Run `/ppl-insurance:explore-ppli-fit` (or ask Claude to fill in your profile) to have Claude gather answers to open profile questions from your conversations and connected accounts, confirm what to share with PPL Insurance, and help you finish the rest.
- Say “I want to move forward with a policy” to start one. Claude asks for your legal name, date of birth, where you live, and a phone number, and the PPL Insurance policy team takes it from there.
- Give Claude a fit check or profile answer in chat and it saves just that answer. Ask “Complete my profile” to open the eleven optional profile questions, from your goals and family to your net worth and investment plans.
- Complete your profile shows one card at a time. Swipe a card right or choose Continue to save its answer, or swipe left or choose Skip. Its first card offers a faster way: Claude fills in what it knows from its memories and connected plugins, then asks you the rest.
- Ask “What points toward or against PPLI for me?” to walk through how PPLI fits your situation and tradeoffs to weigh.

## Data

The plugin talks to `ppl.lpwk.net` over the Model Context Protocol. Connecting asks you to sign in to PPL Insurance, or create an account, with OAuth; Claude can then read and update your saved answers. The PPL Insurance web app shows your progress and lets you disconnect Claude.

## Develop it

The connector is the MCP server in this repository (`src/mcp/`). The manifest, `.mcp.json`,
and `skills/` are generated from `context/plugin/`; edit them there and run `pnpm context:build`. `plugin/.mcp.json` points at
production, so deploy server changes before testing them through the plugin. To load the
plugin from a working copy in Claude Code, run `claude --plugin-dir ./plugin`. To test in
claude.ai, zip this folder and upload it under **Plugins → Add → Upload plugin**.
