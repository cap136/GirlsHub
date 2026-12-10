# Girls Hub

A shared hub where invited people write letters to each other, post photos, react and reply, and decorate their own page. Pick the **Friends**, **Kids** or **Family** version in Settings.

- Site: `index.html` (GitHub Pages)
- Data: a Google Sheet with the Apps Script in `apps-script/Code.gs`
- Photos: saved to a "Girls Hub Photos" folder in Google Drive, shared by link only

## Files

- `index.html`: the hub members use.
- `admin.html`: the admin console. Only owners and grown-ups can use it.
- `hub.js` and `hub.css`: the code and styles both pages share.
- `config.js`: this copy's settings (the web app link, and the member, main and admin links).
- `apps-script/Code.gs`: the Google Sheet side.

## Copies

- **The main folder** (https://cap136.github.io/GirlsHub/) is the main copy. New changes go here first.
- **`share/`** (https://cap136.github.io/GirlsHub/share/) is a frozen copy for members, with the same people and posts. It only gets updated when Caitlin asks.

## Setup

1. Make a Google Sheet named **Girls Hub**. Open Extensions → Apps Script, paste in `apps-script/Code.gs`, and run `setup()` once.
2. In the sheet's **Members** tab, change the Owner PIN from 1234.
3. Deploy → New deployment → Web app. Execute as: **Me**. Who has access: **Anyone**. Copy the URL.
4. Open the site and paste the URL on the setup screen, or put it in `API_URL` at the top of the script in `index.html`.
5. Add people in the admin console, People, or in the Members tab: Name, PIN and Role (owner, grownup or member).

## Making it yours

- **Admin console** (`admin.html`, owners and grown-ups): side navigation with
  - **Overview**: counts, what needs attention, posts by type, recent activity, most active people.
  - **People**: join requests, a sortable and searchable table (role, status, joined, posts, replies, reactions, last active), role changes, New PIN, Remove, and a detail panel per person (their stats, recent posts and custom code, with a switch to turn their code off).
  - **Posts** and **Approvals**: filter by type, author and status, sort any column, open a post as members see it, approve or remove one at a time or in bulk.
  - **Replies**: every reply with search and remove.
  - **Design**: opens Customize on the live hub: look, shape and size (corners, outlines, text size, header layout and height), layout, Welcome and Links cards, sign-in message, stickers, packs, saved looks, look codes and the hub's reaction set.
  - **Quick start** checklist on Overview until the hub is set up.
  - **Settings**: name, version, features, join code and approval.
  - **Share links**: member link, main hub, invite message.
- **Reactions per post**: when someone posts, they pick which reactions their post allows (it starts with the hub's set). They can change it later from the post. Turn this off in Settings, Features.
- **Custom code on member pages**: on My page, people who code can write HTML, CSS and JavaScript for their own section of their page, with a live preview. It runs in a sandboxed frame with a blank origin and a content security policy, so it cannot read sign-ins, PINs, other people's posts or the rest of the page, and cannot send data out. It can read `GH.page` (their name, about me, feeling, colour, favourites) and `GH.posts` (their own posts). Pictures from other websites only load if "Outside pictures in custom code" is on. Turn the whole feature off in Settings, Features.
- **Emoji are optional**: the interface uses plain text. To put emoji on the tabs, open Customize, Layout, Tabs and pick "Emoji on tabs".
- **My home feed** (everyone, on My page): which tab the hub opens on, what types and people show, order, how many, full or compact, replies open or tucked away, New marks, and which Home cards they see.
- **My page**: colour, banner, stickers, font, favourites, feeling, about me, profile picture, light or dark on their own device.
- **Videos and voice messages**: recorded in the browser or picked from a file, kept private in Drive and only played inside the hub.

## Updating the Apps Script

After a new version of `apps-script/Code.gs`: paste the whole file over Code.gs, then Deploy, Manage deployments, edit (pencil), Version: New version, Deploy. The link stays the same, and new sheet columns are added by themselves.

Everyone signed in can see every post, including letters addressed to one person.


## 📚 Cookbooks (v2.6)
The 📚 Cookbooks tab brings the Home Hub cookbook look (themes, papers, fonts, page-by-page reading, printing) into the hub, plus your hub stickers.
- Anyone signed in can start a cookbook. **New books are 🔒 private** (only the person who made it sees them, not even the hub owner).
- The maker picks who sees each book: 🔒 Just me, 👯 Me + people I pick (they can add and change recipes too), or 🌍 Published to the hub (everyone can read it; picked people can still help).
- Anyone who can read a book can tap 📋 Make my own copy to get a private copy to change.
- If the hub has "approve posts first" on, a member's published book waits in ⏳ Approvals on the admin page.
- Leaving the hub deletes that person's books and the recipes they added.
- Data: the Books and Recipes tabs in the Girls Hub sheet (made automatically). Turn the tab off in 📋 Hub rules.
