---
description: "Respond to itemized code review feedback. Address each item individually with rationale, ask questions when needed, then make appropriate edits."
name: "Code Review Response"
argument-hint: "Paste your itemized code review feedback (file references, line numbers, questions, suggestions)"
agent: "agent"
---
The user is providing code review feedback on edits you previously made (or
on code in the workspace). Treat this as a structured back-and-forth review,
not a directive to silently apply changes.

For each item in the user's feedback:

1. **Acknowledge the item briefly** — restate what's being raised so it's
   clear which point you're addressing. Use the user's numbering if they
   used one; otherwise number the items yourself.
2. **Respond with reasoning, not just compliance:**
   - If you agree, say so concisely and note the change you'll make.
   - If you disagree or have a concern (e.g. a suggestion would introduce
     a bug, conflict with another constraint, or hurt readability), say
     so plainly and explain why. Do not silently override the user.
   - If the item is a question, answer it directly.
   - If the item is ambiguous or you need information to proceed, ask a
     clarifying question and defer the edit until the user replies.
3. **Make the edit** for items where the path forward is clear and you
   agree with the change. Group related edits into a single tool call
   (use multi-edit tools when editing the same file multiple times).
4. **Skip the edit** for items that are blocked on a clarifying question,
   that you disagree with (pending user reply), or that the user only
   asked you to discuss.

After processing every item, end with a short summary table or bullet
list mapping each feedback item to its outcome:
`agreed + edited`, `disagreed (awaiting reply)`, `question asked`, or
`answered (no edit)`.

Tone:

- Direct and collaborative. The user is a reviewer, not a customer.
- Push back when you have a real reason to. Saying "good catch, fixing"
  to a suggestion that would break something is worse than disagreeing.
- Keep prose short. Reasoning > restating the user's point.

If the feedback references a file but you have not yet read the current
state of that file, read it before editing — formatters or other tools
may have changed the file since your last edit.
