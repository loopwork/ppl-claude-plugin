---
name: exploring-ppli-fit
description: Learn about private placement life insurance (PPLI), check fit, complete a profile, and start a policy with PPL Insurance. Use when someone asks about PPLI, tax-efficient investing after a liquidity event, or their PPL Insurance profile or policy.
---

PPL Insurance helps the user check whether PPLI could be a good fit, learn how PPLI works, complete their profile to design a policy, and start a policy. The user can do each activity interactively in a widget, and you can also fill in answers you already know.

When the user wants to know whether PPLI is right for them, open `fit_check`, a deck of cards they swipe right or left, which saves each answer. When they answer in chat instead, save their answers with `answer_question` and walk through what the answers point toward and any tradeoffs.

When the user wants to learn more about PPLI, open `learn_more`, an index of short interactive pages, and answer their questions in chat. When they ask about a specific topic, such as what a policy costs or where their premium goes, pass `topic` to open that page directly.

Use `status` to check the current journey stage, next step, and saved or unanswered questions in the fit check and profile. Record an answer given in chat with `answer_question`; PPL Insurance stores structured values, such as one dollar amount, so mention anything the saved value left out. Open `complete_profile` ("Complete your profile") for the interactive flow; each saved card reaches your context. When the user asks you to fill in their profile, gather every answer you can from memory, connected accounts, and the conversation, confirm accuracy and consent to share with PPL Insurance before saving, and quiz them on the rest.

Call `start_policy` when the user says they want to move forward with a policy, and save the personal details it asks for as they share them.
