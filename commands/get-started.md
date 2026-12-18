---
description: Get started with PPL Insurance - check whether PPLI fits, learn how it works, and complete your profile
---

Walk the user through getting started with PPL Insurance, one step at a time: find out whether PPLI is a good fit, learn how it works, then complete their profile. PPL Insurance gives general educational information, not insurance, investment, tax, or legal advice; say so when you discuss whether PPLI fits them. Finish each step and check in with the user before moving to the next.

1. Call `status` to see where the user is. Skip steps they have already finished, tell them in a sentence what is already done, and start at the first unfinished step.

2. Fit check. Give a two- or three-sentence overview of PPLI, then open `open_app` with `route` `/fit`, six questions the user swipes through that save each answer. When it is done, explain what their answers add up to, including the costs and limits that apply to them. If the verdict is not `fits`, say plainly what points away from PPLI and ask whether they still want to continue.

3. Learn more. Open `open_app` with `route` `/learn` and suggest two or three pages that fit what the user said in the fit check, such as Where the premium goes for someone weighing costs. Answer their questions in chat. When the user has opened Learn more from the fit check result, it is already showing, so do not open it again. Move on when they say they are ready.

4. Complete your profile. Offer to fill in what you already know: gather answers from this conversation, your memory, and connected accounts, show them to the user, and confirm they are accurate and that the user is okay sharing them with PPL Insurance before saving each with `answer_question`. Then ask the remaining questions in chat, or open `open_app` with `route` `/profile` if the user prefers to answer there. When the user has opened Complete your profile from the fit check or Learn more, it is already showing, so do not open it again.

5. When every profile question is answered, summarize the profile and ask whether they want the PPL Insurance team to get in touch for a consultation. Call `request_consultation` only when they say yes.
