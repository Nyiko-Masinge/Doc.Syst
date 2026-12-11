# Bud Agreement Builder

Open `index.html` in a modern browser to prepare an application. Keep `bud-agreement-logo.png` and `bud-credit-terms.js` beside it. PDF generation needs an internet connection because the browser loads the `pdf-lib` library from jsDelivr; application data and uploaded documents are processed in the browser and are not uploaded by this demo.

## Application and PDF behavior

- Choose a Bud entity, customer business structure, account type, and applicable equipment categories.
- The FICA evidence checklist changes to match the selected business structure. Credit-only questions appear only for 30-day credit applications; sole proprietor and partnership questions appear only for those structures.
- Generated PDFs contain the formatted application summary, attached PDF/image evidence, and applicable pages from the supplied legacy agreement. The original rental terms (source PDF pages 6–7) are appended for 30-day credit; they are also included when Forklifts are selected because the forklift schedule refers to them. The forklift schedule (source page 8) is included only when Forklifts is selected.
- The source agreement’s blank application pages are replaced by the interactive builder fields. Its terms are retained unchanged. The source is marked Rev. 04 (2021), so Bud should confirm the terms are current before using the generated PDF as a customer agreement.
- The supplied file contains no terms for Aerial Work Platforms, Air Compressors, Light Towers, or Scheduled Maintenance. Their terms must be added before those schedules can be included.

Invitations and customer e-signatures still require the planned Microsoft 365 and DocuSign integration and a backend service.
