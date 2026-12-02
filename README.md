# Free Invoice Generator

**Penqwin Invoice**: a free Windows desktop app for GST invoices. No browser, no server, no database, no subscription. Your invoices stay on your computer.

[**Download the latest installer**](https://github.com/irahulsarkar/free-invoice-generator/releases/latest) · `PenqwinInvoice-Setup-x.y.z.exe`

![The invoice editor](screenshots/invoice-editor.png)

## What it does

- **GST invoices, credit notes and debit notes** with automatic CGST/SGST or IGST, rounding, amount in words and a Bill of Supply when there is no GSTIN.
- **Masters** for companies, customers, items (HSN/SAC, unit, rate, GST) and units.
- **Print preview with every setting beside it**, as Tally's print configuration has them: template, paper, printer, copies, each column and each part of the bill. Click any text on the sheet to change it.
- **Two templates**, on A4 or A5, in black ink only: Classic Ledger and Smart Scan (with the invoice number as a barcode).
- **Indian registrations**: GSTIN, PAN, TAN, CIN/LLPIN, IEC, LUT, Udyam, FSSAI, drug licences, Shop Act, PT, EPF, ESIC, each printed only when switched on.
- **GST reports**: summary (GSTR-3B), sales register, B2B, B2C, HSN summary, documents issued; export as CSV.
- **e-Invoice and e-way bill files** (portal JSON) for upload. The app does not connect to either portal.
- **Barcode scanner** support: scan a product to add it to the bill.
- **Digital signature (DSC)** for saved PDFs, with the owner's name and signing time on the sheet.
- **Signed token** on every document, checked later with *Verify a signed token*.
- **Share** the PDF through Windows' share sheet, WhatsApp or email.
- **Financial years**, with a number series for each.
- Dark, Visual Studio Code style layout with tabs, a side bar and a command palette (Ctrl+K).

## Screenshots

| Print preview and settings | |
| --- | --- |
| ![Print preview](screenshots/print-preview.png) | |

| Classic Ledger | Smart Scan |
| --- | --- |
| ![Classic Ledger sheet](screenshots/sheet-classic-ledger.png) | ![Smart Scan sheet](screenshots/sheet-smart-scan.png) |

## Install

1. Open the [Releases page](https://github.com/irahulsarkar/free-invoice-generator/releases/latest) and download `PenqwinInvoice-Setup-x.y.z.exe`.
2. Run it. It installs for your own account and needs no administrator rights.
3. Open **Penqwin Invoice** from the Start menu.

Requires 64-bit Windows 10 (version 2004 or later) or Windows 11. The app carries its own .NET runtime.

> **Windows SmartScreen** may say "Windows protected your PC" because the installer is not code-signed yet. Choose **More info**, then **Run anyway**.
> To check your download, compare its SHA-256 with `SHA256SUMS.txt` on the release page:
> `Get-FileHash .\PenqwinInvoice-Setup-1.0.0.exe -Algorithm SHA256`

## Your data

Invoices, masters and settings are kept in `%APPDATA%\Penqwin Invoice\`. Back up that folder. Uninstalling removes the program only and leaves your data.

## Limits

- The reports are working figures from your saved invoices, to check before filing; they do not file anything.
- Signing has been tested with test certificates, not yet with a real DSC token or in Adobe Reader.
- PDF files use the standard PDF fonts: the rupee sign is written "Rs." and text outside Western European characters becomes "?".
- A4 and A5 only; no thermal receipts.

## Licence

MIT. Free to use, copy, change and distribute, for any purpose, with no warranty. Publisher: Rahul Sarkar (irahulsarkar@gmail.com).
