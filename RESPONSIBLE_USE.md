# Responsible use

This tool is built for investigating structural patterns behind suspected
scam, fraud, or impersonation networks on Facebook — for example, the same
administrator account appearing across many unrelated resale/ticket-scam
groups. It is a bookkeeping and visualization aid over data you already
reviewed yourself; it does not identify fraud, and neither should you
conclude fraud from its output alone.

## Built-in limits

- **No automated or unattended scraping.** Every page visited is a page
  you opened; every scan is a button you clicked.
- **No login automation, no credential handling, no access-restriction
  bypass.** The tool only ever sees what Facebook already shows you while
  logged in with your own account.
- **No facial recognition, no identity inference.** Image comparison is
  limited to exact-byte (SHA-256) and simple perceptual (difference-hash)
  matching — "these two files are likely the same picture," nothing more.
- **Associations are not conclusions.** A shared administrator, a reused
  photo, or an identical display name across two groups is a fact worth
  investigating further, never proof of wrongdoing or common ownership by
  itself. The tool labels these as "candidate"/"shared"/"associated," not
  as verified findings.
- **Absence is not evidence of fraud.** Incomplete or unavailable
  information about an account or group is flagged as incomplete/unknown,
  never treated as suspicious on its own.

## What you should not do with it

- Do not use it to harass, dox, or publicly shame individuals based on its
  output.
- Do not use it in a way that violates Facebook's Terms of Service or the
  law in your jurisdiction.
- Do not represent its output (a local SQLite database and a graph) as a
  verified law-enforcement-grade finding — it is an investigative aid, not
  a certified report.

## If you believe you're a false positive

Being listed as an administrator of a group this tool's operator
investigated is not an accusation. If you have concerns about how your
public information was used, raise them directly with the person running
this tool, not with Holistic Data (the tool's publisher, not its operator
in any specific investigation).
