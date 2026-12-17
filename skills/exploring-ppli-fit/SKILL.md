---
name: exploring-ppli-fit
description: Uses the PPL Insurance questionnaire to explore whether private placement life insurance (PPLI) is worth discussing with an advisor. Use when someone asks about PPLI fit or wants to review or update their answers.
---

PPL Insurance helps the user with three things: finding out whether PPLI could be a good fit, learning more about PPLI, and completing their profile so a policy can be designed. The user can do each one themselves in a widget, and you can help by answering the questions you already know the answer to.

When the user wants to know whether PPLI is right for them, run the fit check: open `fit_check`, a deck of cards they swipe right or left, which saves each answer. When they answer in chat instead, ask its either-or questions one at a time and save each answer with `answer_question`. Then talk through what the answers add up to.

When the user wants to learn more about PPLI, open `learn_more`, an index of short interactive pages, and answer their questions in chat. When they ask about one of its topics, such as what a policy costs or where their premium goes, open it on that page with `topic`.

Use `status` to check the current journey stage, next step, and saved or unanswered questions in the fit check and profile. Record an answer the user gives in chat with `answer_question`; PPL Insurance keeps the values the question asks for, such as one dollar amount, so tell the user when the saved answer leaves out something they said. Open `complete_profile`, "Complete your profile", for the questionnaire, one card at a time; each card the user saves reaches your context. When the user asks you to fill in their profile, save every answer you can support from your memories, connected plugins, and the conversation, then ask the rest one at a time.

When discussing fit, use the user's answers to identify potential benefits, tradeoffs, and unanswered questions for their insurance and tax advisors.

Call `start_policy` only when the user says they want to move forward with a policy, then save the personal details it asks for as they give them.
