# DevFest Mumbai · Visitor-Gated Connect QR

A lightweight, zero-backend link-in-bio page themed for **Google DevFest Mumbai**. Visitors who scan your QR code enter their **name** and **phone number** first to unlock your social links—and optionally log their details straight to your Google Sheet.

## Features

- **Visitor Gate:** Collects visitor name and phone number (`7–15` digits validated, remembered in `localStorage`).
- **Google DevFest Theme:** Clean Material-inspired card with Google's 4-color accent bar.
- **Popular Socials:** Supports **Instagram**, **LinkedIn**, **WhatsApp** (pre-filled with the visitor's name & phone), **GitHub**, **X (Twitter)**, and **Website/Portfolio**.
- **Google Sheets Lead Capture:** Non-blocking `POST` to a Google Apps Script Web App (`Asia/Kolkata` IST timestamps).
- **Dynamic Profile URLs:** Works out of the box with `DEFAULT_CONFIG` or per-user query parameters (`?n=...&ig=...&li=...&wa=...&gh=...&x=...&web=...&w=...`).
- **Badge QR Generator:** Includes `qr.html` to generate a downloadable `720×900` DevFest Mumbai PNG badge.

## Quick Setup

1. **Fork or clone** this repository.
2. Edit `DEFAULT_CONFIG` in `index.html` with your name, socials, and optional `webhookUrl`.
3. Enable **GitHub Pages** (`Settings → Pages → Deploy from branch: main`).
4. Open `/qr.html` on your deployed site to download your QR badge PNG.

## Saving Visitor Leads to Google Sheets (Optional)

1. Open [sheets.new](https://sheets.new) and add `Timestamp | Name | Phone | Event` in Row 1.
2. Go to **Extensions → Apps Script**, paste the snippet below, and click **Deploy → New deployment → Web app** (*Execute as: Me*, *Who has access: Anyone*):
   ```js
   function doPost(e) {
     const data = JSON.parse(e.postData.contents);
     SpreadsheetApp.getActiveSpreadsheet().getActiveSheet().appendRow([
       data.timestamp, data.name, data.phone, data.event
     ]);
     return ContentService.createTextOutput("ok");
   }
   ```
3. Paste the Web App URL into `webhookUrl` in `index.html`.
