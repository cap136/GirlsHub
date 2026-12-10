# Girls Hub

A shared hub where invited people write letters to each other, post photos, react and reply, and decorate their own page. Pick the **Friends**, **Kids** or **Family** version in Settings.

- Site: `index.html` (GitHub Pages)
- Data: a Google Sheet with the Apps Script in `apps-script/Code.gs`
- Photos: saved to a "Girls Hub Photos" folder in Google Drive, shared by link only

## Setup

1. Make a Google Sheet named **Girls Hub**. Open Extensions → Apps Script, paste in `apps-script/Code.gs`, and run `setup()` once.
2. In the sheet's **Members** tab, change the Owner PIN from 1234.
3. Deploy → New deployment → Web app. Execute as: **Me**. Who has access: **Anyone**. Copy the URL.
4. Open the site and paste the URL on the setup screen, or put it in `API_URL` at the top of the script in `index.html`.
5. Add people in Settings → People, or in the Members tab: Name, PIN and Role (owner, grownup or member).

Everyone signed in can see every post, including letters addressed to one person.
