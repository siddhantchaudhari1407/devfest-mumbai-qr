# DevFest Mumbai · Visitor-Gated Connect QR

Pre-configured for **Siddhant Chaudhari** (`@ukdichee_modak_`, LinkedIn `siddhantchaudhari1407`, WhatsApp `+91 9833573852`).

## Save Every Visitor's Phone Number (Google Sheets — Free, 2 mins)

A static HTML page cannot store other people's phone numbers on its own. To save every visitor's name and phone number to your own Google Sheet:

1. Open [sheets.new](https://sheets.new) and name row 1: `Timestamp | Name | Phone | Event`.
2. Go to **Extensions → Apps Script**, paste this, and click **Deploy → New deployment → Web app** (Execute as: **Me**, Who has access: **Anyone**):
   ```js
   function doPost(e) {
     const data = JSON.parse(e.postData.contents);
     SpreadsheetApp.getActiveSpreadsheet().getActiveSheet().appendRow([
       data.timestamp, data.name, data.phone, data.event
     ]);
     return ContentService.createTextOutput("ok");
   }
   ```
3. Copy the Web App URL and paste it into `webhookUrl` in `index.html`.

*(Alternatively, paste a free Formspree form endpoint into `webhookUrl`.)*

## Deploy & Get QR

1. Upload this folder to **Netlify Drop** (`app.netlify.com/drop`), **GitHub Pages**, or **Cloudflare Pages**.
2. Open `qr.html`, paste your live URL, and click **Download QR Badge (PNG)**.
