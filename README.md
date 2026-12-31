# MTL Live QR Inventory Scanner

Static top-level HTTPS frontend for the Mountain Technologies Limited (MTL) Inventory Relocation Google Sheet.

- Contains **zero** inventory data, spreadsheet IDs, or endpoint credentials.
- Connects directly to an authorized Google Apps Script Web App endpoint passed via URL hash fragment (`#id=...`), which never leaves the browser.
