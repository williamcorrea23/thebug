# TheBug: AI copilot for ABAP and SAP developers

**TheBug Desktop** is a Windows desktop workbench for SAP developers. It reads ABAP source through ADT, gives you an AI copilot for code audits (Clean ABAP, ATC, ABAP Unit, where-used), and never writes to your SAP system without your explicit approval of each change.

Website and pricing: **https://abapbrain.cloud**

## Download

Get the portable `.exe` from the [latest release](https://github.com/williamcorrea23/thebug/releases/latest). No installer: download, double-click, sign in.

- Windows 10 or 11, 64-bit
- Portable: runs from any folder, no admin rights needed
- Verify the file with the SHA-256 published in the release notes

The executable is not code-signed yet, so Windows SmartScreen may show "Windows protected your PC". Choose **More info**, then **Run anyway**, after checking the SHA-256.

## What it does

- **Reads ABAP via ADT**: classes, programs, function modules, CDS views, packages, from your own SAP system.
- **AI copilot that knows the object**: ask about the object open on screen; the copilot reads its source and where-used list.
- **Audits on your terms**: syntax check, ABAP Unit and ATC run when you ask, and their results feed the answer.
- **Writes only with approval**: every change is shown as a diff and needs your explicit confirmation. Writes are off by default.
- **Local first**: the connection to your SAP system runs from your machine, not from a cloud server.

## Plans

| Plan | Price |
|---|---|
| Free | US$ 0 |
| Pro | US$ 19.99 / month |
| Ultra | US$ 49.99 / month |

Subscriptions are billed by Stripe from inside the app. TheBug never sees your card details. Cancel any time in the Stripe customer portal.

## Legal

- [Terms of Use](https://abapbrain.cloud/en/terms)
- [Privacy Policy](https://abapbrain.cloud/en/privacy)
- [Cancellation and Refund Policy](https://abapbrain.cloud/en/refund)

## Contact

william_correa23@yahoo.com

This repository only distributes the TheBug Desktop binaries. The source code is not published here.
