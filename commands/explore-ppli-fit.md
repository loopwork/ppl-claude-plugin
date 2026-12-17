---
description: Fill in open PPLI profile questions from what Claude knows across chats and connected tools
---

Help the user complete their PPLI profile while asking them to type as little as possible.

1. Call `status` to find which questions in `questionnaire.questions` are still null. If all are answered, summarize the saved answers and ask if they want to change anything.

2. Check this conversation, your memory, and any relevant connected tools (such as email, documents, calendar, or financial connectors) for real facts or user-stated estimates that answer the open questions. Do not make up numbers or guess from vague hints.

3. Save every answer you have solid support for directly with `answer_question`. Tell the user what you saved (and note anything the saved value omitted, such as the upper end of a range) so they can correct anything.

4. For any questions still unanswered, offer `complete_profile` or ask them directly in chat.
