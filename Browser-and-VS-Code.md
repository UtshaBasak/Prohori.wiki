# Prohori in the browser and in VS Code

> **Not released yet.** Both extensions come with v2.0.0.

## In the browser

Mark an address or a link on any page, click it with the right mouse button, choose **Check with Prohori**. A small card
says whether it is dangerous, why, and what to do. For Chrome, Edge, Brave and Firefox.

- It asks the Prohori on your own computer and nobody else.
- It reads no page by itself, only what you marked. A link is not opened to check it.
- It is connected once, with six digits from Prohori's page **Connect**.

## In VS Code

Open a log and click the shield at the top right. What looks like an attack is marked and listed, the most serious first,
and explained. Rest the mouse on an address to read what is known about it. The extension makes no network calls.

## Limits

- English only for now.
- "Nothing found" is no proof that nothing happened.
- Firefox takes only what Mozilla has signed; that is still to be done.

The lookup API behind the browser extension is described in [[Pages in the Browser]].
