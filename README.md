# Group & Link Investigator for Facebook

**v0.7.7**

A local Windows desktop tool for investigating possible scam/fraud
networks on Facebook: it maps relationships between public groups and
their administrators/moderators, built from data you explicitly collect
yourself via a companion browser extension.

It does **not** log into Facebook on its own, does not automate browsing,
and does not bypass any Facebook access restriction. Every page it learns
about was a page you opened and reviewed yourself; the extension only ever
transfers what you explicitly chose to send.

## What's in this repo

- `desktop/` — the Go source for the Windows desktop application
  (SQLite-backed local database, relationship graph/matrix, investigation
  queue, dashboard).
- `extension/` — the Chrome/Brave browser companion (Manifest V3) that
  performs a single, user-initiated scan of the Facebook page you're
  currently viewing and sends the result to the desktop app over an
  authenticated local connection (`127.0.0.1` only — nothing leaves your
  machine).

## Installing

1. Download `GroupLinkInvestigator-vX.Y.Z-win64.zip` from the
   [latest release](../../releases/latest), extract it anywhere, and run
   `resalereview.exe`. Requires the Microsoft Edge WebView2 Runtime
   (already present on most Windows 10/11 machines).
2. Download `browser-companion-vX.Y.Z.zip`, extract it, open
   `chrome://extensions` (or `brave://extensions`), enable **Developer
   mode**, click **Load unpacked**, and select the extracted folder.
3. In the desktop app, open **Investigation** (default tab). In the
   browser, click the extension's icon and **Connect to desktop app** —
   the desktop app will come to the foreground; click **Approve**.
   This pairing is remembered; you only do it once.
4. To record something: open a Facebook profile's Groups tab, or a
   group's Members/About page, in your browser, click the extension icon,
   **Scan this page**, review what it found, and **Send**.

## Verify your download

```powershell
Get-FileHash GroupLinkInvestigator-vX.Y.Z-win64.zip -Algorithm SHA256
```

Compare against `SHA256SUMS.txt` in the release.

## Checking for updates

Both the desktop app (header) and the browser extension (popup) have a
**Check for Updates** link. It only runs when you click it — never on
launch, never in the background — and only ever asks GitHub for this
project's latest release number. See `PRIVACY.md`.

## Known limitations

- The live activity status line can occasionally get stuck showing an
  in-progress stage (the "spinner issue") if the browser extension's
  background worker was never acknowledged — use the **Cancel**/**Retry**
  buttons, or reload the extension. Fix tracked for a future release.
- The browser companion requires the extension's background worker to be
  registered (reload the extension after any update).
- Analysis (name-collision, shared-admin, image-reuse detection) only
  covers what you've actually collected — it cannot discover anything on
  its own.

See `PRIVACY.md` and `RESPONSIBLE_USE.md` before using this tool on real
data.

## License

MIT — see `LICENSE`.

## Support development

If this is useful to you: https://ko-fi.com/holisticdataprojects
