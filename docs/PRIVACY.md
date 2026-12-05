# CRstl (Qualcomm) – Privacy Policy

**Effective date:** 5 December 2026 (CRstl 5.4)

CRstl ("CR Standard Template") is a browser extension for Qualcomm employees. It helps them write complete bug reports
in Qualcomm's internal bug-tracking tool, and shows test results in Qualcomm's internal test tool in an easier-to-read
format. It works only on these internal Qualcomm websites, and only for people signed in to them with a Qualcomm
account.

This policy explains what information CRstl uses, why, and where it goes.

## Information CRstl uses

### Usage reports

To understand how CRstl is used, it sends short usage reports to an internal Qualcomm tools portal:

- when CRstl is installed, updated or used (at most once a day), and
- when a bug report is created with it: the report's number and the score CRstl gave it.

Each usage report contains:

- the user's Qualcomm user ID (their login name),
- a random ID created when CRstl was installed,
- the CRstl version, and
- the browser name and main version (for example "Chrome 131").

The reports are sent with the user's own Qualcomm sign-in to the portal; signing in to it once is part of CRstl's
one-time setup. **They never contain the text of bug reports, the addresses of pages visited, or browsing history.**

### Feedback

If a user chooses to send feedback from inside CRstl, the text they write is sent to the same internal portal, with the
same details as a usage report.

### AI connection, drafting and duplicate verdicts (bug report text only when the user asks)

Connecting CRstl to an AI service once is part of its one-time setup: the user pastes their own access key, and CRstl
sends one short test request (no bug report text) to check that the key works.
CRstl can draft a bug report from rough notes. Only when the user clicks **Draft CR with AI**, the notes they typed and
the bug report text are sent to the AI service the user connected in CRstl's settings (by default an internal Qualcomm
AI service), together with the access key the user entered for that service. Likewise, only when the user clicks
**Ask AI** in the Duplicate check, a short summary of the two bug reports being compared (title, description, key
fields, recent comments and code-change links) is sent to that same AI service. Nothing is sent to any AI service unless
the user asks for it.

### Log folder check

To check that the log folder named in a bug report exists, CRstl lists that folder in the browser and reads **only the
file names** – never the contents of any file. The names stay in the browser.

### Test notes

On the internal test tool, CRstl reads a test case's notes on the page to show them formatted. It never changes, saves
or sends them.

### Settings stored on the user's computer

CRstl keeps the user's settings, the bug report template, the user's most-used list values and the AI access key in
the browser's extension storage on the user's own computer. The AI access key is never sent to the tools portal.

While a bug report is being written, CRstl also keeps a copy of it (its title, description and form choices) on the
user's own computer, so it can be restored after a page reload, a browser crash or a sign-in timeout. This copy is
never sent anywhere. It is deleted when the report is created, when the user clicks Discard, or after seven days, and
it can be switched off in Settings ("Keep unsaved CR text").

## What CRstl does not do

- It does **not** sell or rent any information, and does not share it with third parties. Information goes only to
  Qualcomm's own internal services described above, and to the AI service the user chose to connect.
- It does **not** use information for advertising, profiling, creditworthiness or lending, or for anything other than
  helping users write and read bug reports.
- It does **not** record keystrokes, mouse movements or browsing history, and does not read pages other than the
  internal Qualcomm pages it works on.

## Keeping and deleting information

Usage reports and feedback are kept by Qualcomm under its internal data policies. Everything CRstl stores in the browser
is deleted when the extension is removed. Removing the extension also stops all usage reports. When it is removed, the
browser opens a short "CRstl was removed" page on the same internal portal; its address carries only the random
install ID and the CRstl version (never the user ID), so the portal can count the removal.

## Changes to this policy

If this policy changes, the new version will be published at this same address with a new effective date.

## Contact

For questions about this policy, open an issue in this repository.
