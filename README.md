# AJITH Audit Studio

Free, open-source tools for Indian GST, tax and audit work.
The browser tools run entirely on your device. Your files are never uploaded.

**Live:** https://ajithap796.github.io/AJ-AUDIT-TOOL/

Open the dashboard, pick a tool, and it opens in a new tab. Every tool has a
"Back to Audit Studio" button. You can also drop a file on the dashboard and it
suggests the right tool from the file type (only the file name is looked at).

## Tools
- GSTR-2A/2B consolidator: reads R2A and GSTR-2B Excel files, works out the type and period from the file when the name is not enough, and builds one workbook per client GSTIN
- GST JSON to Excel converter
- GST reconciliation
- Multi-bank PDF statement converter (SBI and others)
- AIS / TIS extractor: detects AIS or TIS from each PDF and builds an Excel workbook (TIS saves page text only for now)
- PDF workspace: merge, split, organise, remove, rotate, compress and OCR, including searchable PDFs. OCR runs on your device with a bundled English engine
- PDF unlocker
- Audit Document Compiler: build one client file from a statutory checklist, attach PDFs and images, add a cover page and index, then compile and print (drafts stay in your browser)
- GST Portal Downloader: a Python script that downloads GSTR-1, 1A, 2A, 2B and 3B from the GST portal (see below)
- Voucher maker, sticker print, DSC box print sheet and other practice tools

## GST Portal Downloader
This one is different from the others: it is not a web page tool. The page gives
you a step-by-step guide, the script (`gst_downloader_full.py`) and a one-click
runner (`Run_GST_Downloader.bat`) for Windows.

- Runs on your own PC with Python and Playwright. A clean Chromium browser (about 150 MB) is installed once.
- You log in to the GST portal yourself, including the CAPTCHA and OTP. The script never reads your credentials.
- It uses only Python's standard library and Playwright, and visits only the GST portal. Read the source on the page before you run it.
- GSTR-1A (summary and consolidated summary PDFs) is downloaded only for months where it was filed.
- If a portal button is not found, the script pauses so you can do that one step by hand.
- If a run stops half way, run it again and choose Resume. It reads `download_log.csv` and skips what is already saved.
- Use it only for returns you are authorised to access.

## Why
Most GST and bank-statement tools are paid desktop software or cloud
services that need client data uploaded. These tools are free, work
offline and keep confidential data on your device.

## Privacy
No server, no database, no analytics. For the browser tools, libraries are
bundled locally in `vendor/`, and most pages use a Content Security Policy that
blocks outside network requests. See `CHANGES.txt` for exactly which pages are
covered and which older pages are still to be updated. A few dashboard cards
(GST reconciliation, JSON to Excel, the online unlocker, Sticker Print and DSC
Box Print Sheet) open tools hosted elsewhere. Check those separately.

## Contributing
Issues and pull requests are welcome, especially for new bank
statement formats and GST return types.

## License
MIT
