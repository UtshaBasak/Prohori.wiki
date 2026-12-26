# Pages in the browser

> **Not released yet.** This comes with the next release. It works from a clone of the repository.

`prohori ui` shows what Prohori found as pages in your browser. They are made on your PC, from files on your PC. Nothing
can be changed there.

```bash
uv run prohori demo                 # made-up attacks, if you have no log at hand
uv run prohori ui prohori-demo
```

The browser opens by itself. One line says where the pages are; Ctrl+C there stops them.

## What you see

| Page | What it is for |
| ---- | -------------- |
| Overview | How many incidents there are, and which to look at first |
| Incidents | All of them, with a search. Each begins with **what happened, how sure are we, what to do now** in everyday words, then the whole report |
| Alerts | Single suspicious signs |
| Rules | What Prohori looks for, with honest causes and what to do |
| This PC | What the background service sees and did, its last checkup, and whether its log is whole. See [[Endpoint Defense]] |
| Learn | 16 short labs: [[Learn Mode]] |
| Connect | For the browser extension, which comes with v2.0.0 |

To answer a question of Prohori, to undo something or to fix something, the pages name the command. They cannot do it.

## Who can read them

- Only a browser that opened the link. It holds a key that is made anew at every start. Do not send it to anybody.
- Only this PC, unless you use `--host`. Then the pages go through your network unencrypted. What happens on this PC
  is not shown to other computers even then.
- Websites you visit get nothing.

## For programs of your own

A small lookup API tells what is known about an IP address and which incidents it is part of. It needs a token
(`prohori ui --show-token`), answers programs on the same PC only, and looks nothing up outside unless you start
`prohori ui --online`.
