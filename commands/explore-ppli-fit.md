---
description: Fill in open PPLI fit questions from what Claude already knows, and offer to look up the rest
---

Help the user finish their PPLI fit questionnaire while asking them to type as little as possible.

1. Call `list_questions` and collect every question whose answer is null. If nothing is open, say so and offer to review the saved answers instead.

2. For each open question, check what you already know about the user without searching: this conversation, your memory of past conversations, and anything already in your context from their other connectors. Draft an answer only when you are confident in it, and note where it came from. Do not guess; an estimate the user gave you counts, but an inference from indirect hints does not.

3. For each question you cannot answer yet, decide whether one of the user's connected tools could likely find the answer, such as their email, documents, calendar, or financial accounts. Do not search yet.

4. Send one message with:
   - The answers you drafted, each with its source, and a request to confirm or correct them.
   - The questions you could research, each with the connector you would search and what you would look for, and a request for permission. Let the user approve some and decline others.
   - The questions you can neither answer nor research, which the user will need to answer themselves.

5. After the user replies, save each confirmed or corrected answer with `answer_question`, in the user's words or yours as they approved, keeping estimates, currencies, and time frames. Then research only the questions the user approved, using only the connectors they approved. Show what you found with its source, and save each answer only after the user confirms it.

6. For questions still open at the end, offer `answer_questions` or let the user answer in chat. The form chooses its own follow-up questions. Leave any suggestions for the user to review and save on the card.

Never save an answer the user has not seen, and never search a connector the user has not approved for this.
