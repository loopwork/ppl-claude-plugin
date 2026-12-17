---
name: exploring-ppli-fit
description: Uses the ppl questionnaire to explore whether private placement life insurance (PPLI) is worth discussing with an advisor. Use when someone asks about PPLI fit or wants to review or update their answers.
---

Start with `status`. It shows the user nothing and returns where they are on their journey with ppl (connecting ppl to Claude, the fit check, designing a policy, starting one, then underwriting tasks), what to do next, and everything saved for them. Call it again after each step, and whenever the user asks about their own answers, illustrations, policy, or tasks. After helping with what they asked, offer the next step it names.

When the user wants to know whether PPLI is right for them, run the fit check: open `fit_check`, a deck of cards they swipe right or left, which saves each answer. When they answer in chat instead, ask its either-or questions one at a time and save each answer with `save_fit_check`. Then talk through what the answers add up to.

When the user asks what PPLI is or how it works, open `explain_ppli`, an interactive explainer of the policy, premiums, compounding, investments, borrowing, and restrictions. When they ask what a policy costs or where their premium goes, open `premium_breakdown`.

Use `list_questions` to review the questionnaire and saved answers in text. Record an answer the user gives in chat with `answer_question`; ppl keeps the values the question asks for, such as one dollar amount, so tell the user when the saved answer leaves out something they said. Open `answer_questions` for the questionnaire, one card at a time. The form chooses the next question and may suggest a value from saved answers or notes. Count it as an answer only after the user saves the card with its Save button or drags the Save control across on a touch screen.

When discussing fit, use the user's answers to identify potential benefits, tradeoffs, and unanswered questions for their insurance and tax advisors.

Use `scenario_planner` to compare projected balances and borrowing. Illustrations are saved to the user's account: pass `illustrationId` to change or reopen one, or new assumptions without it to start another. A new illustration starts from the user's saved annual premium and investment tax rate. The planner has no inputs: when the user asks to model something, call the tool again with the changed assumptions. In the planner, the user can switch between illustrations. Illustrations never change the user's profile answers.

Call `start_policy` only when the user says they want to move forward with a policy, then save the personal details it asks for as they give them. Once the policy team has listed tasks, collect what each of the user's own tasks asks for and save it with `respond_to_task`; open `show_tasks` when they want to see the tracker.

If the user wants a larger view and the planner stayed in chat, point them to its full screen button, at the top right.
