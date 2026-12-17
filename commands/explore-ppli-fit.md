---
description: Fill in open PPLI profile questions from what Claude knows across chats and connected tools
---

Help the user complete their PPLI profile quickly while asking them to type as little as possible.

1. Call `status` to find which questions in `questionnaire.questions` are still null. If all are answered, summarize the saved answers and ask if they want to change anything.

2. Check this conversation, your memory, and any relevant connected accounts or integrations (such as email, documents, calendar, or financial connectors) for facts or user-stated estimates that answer the open questions. Do not guess from vague hints.

3. Present the answers you found and confirm with the user that they are accurate and that they are okay sharing them with PPL Insurance, then save the confirmed answers with `answer_question` (noting if structured storage omitted any detail).

4. Quiz the user on any remaining open questions, or offer `complete_profile`.
