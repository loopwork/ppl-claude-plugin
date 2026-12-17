---
name: exploring-ppli-fit
description: Uses the PPL Insurance questionnaire to explore whether private placement life insurance (PPLI) is worth discussing with an advisor. Use when someone asks about PPLI fit or wants to review or update their answers.
---

PPL Insurance helps the user with three things: finding out whether PPLI could be a good fit, learning more about PPLI, and completing their profile so a policy can be designed. The user can do each one themselves in a widget, and you can help by answering the questions you already know the answer to.

When the user wants to know whether PPLI is right for them, run the fit check: open `fit_check`, a deck of cards they swipe right or left, which saves each answer. When they answer in chat instead, ask its either-or questions one at a time and save each answer with `save_fit_check`. Then talk through what the answers add up to.

When the user asks what PPLI is or how it works, explain it in chat. When they ask what a policy costs or where their premium goes, open `premium_breakdown`.

To complete the profile, open `answer_questions` for the questionnaire, one card at a time. The form chooses the next question and may suggest a value from saved answers or notes. Count it as an answer only after the user saves the card with its Save button or drags the Save control across on a touch screen. Record an answer the user gives in chat with `answer_question`; PPL Insurance keeps the values the question asks for, such as one dollar amount, so tell the user when the saved answer leaves out something they said. Use `list_questions` to review the questionnaire and saved answers in text.

When discussing fit, use the user's answers to identify potential benefits, tradeoffs, and unanswered questions for their insurance and tax advisors.

Call `start_policy` only when the user says they want to move forward with a policy, then save the personal details it asks for as they give them. Once the policy team has listed tasks, collect what each of the user's own tasks asks for and save it with `respond_to_task`.
