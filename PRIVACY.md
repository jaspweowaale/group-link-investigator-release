# Privacy

**This tool has no telemetry, no cloud component, and no account.**
Everything it collects or computes stays in one SQLite file on your own
machine, in a project you create and name yourself.

- The desktop application and the browser extension talk to each other
  only over `127.0.0.1` (your own computer) — nothing is sent to any
  server operated by Holistic Data or anyone else.
- The browser extension never requests, reads, or stores your Facebook
  password, session cookie, or any authentication token. It reuses
  whatever Facebook session is already open in your own browser, exactly
  as if you were looking at the page yourself.
- Data only enters your project when you explicitly click **Scan this
  page** and then **Send** (or use the one-click "Open, Scan & Import" on
  a target you selected) — nothing is collected in the background.
- You control retention entirely: **Reset** inside a project erases all
  records while keeping the project file; **Delete** removes the file.
- The only outbound network request either side ever makes to a server
  Holistic Data doesn't control is **Check for Updates**, in the desktop
  app's header and the browser extension's popup — and only when you
  click it. It asks GitHub for this project's latest release number;
  nothing else is sent or read.

## What this tool collects

Only what is already publicly displayed on a Facebook page you chose to
open: group names/links, and the names/links of accounts shown in a
visible "Admins and moderators" list. It does not collect private posts,
messages, friend lists, or anything behind a login wall you don't already
have access to.

## Your responsibility as the operator

You are the one deciding which pages to visit and what to send. Using
this tool to investigate accounts or groups you have no legitimate reason
to examine, or in a way that violates Facebook's terms of service or
applicable law in your jurisdiction, is outside the scope of what this
tool is designed or intended for. See `RESPONSIBLE_USE.md`.
