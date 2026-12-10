# Girls Hub

A shared hub where invited people write letters to each other, post photos, react and reply, and decorate their own page. Pick the **Friends**, **Kids** or **Family** version in Settings.

- Site: `index.html` (GitHub Pages)
- Data: a Google Sheet with the Apps Script in `apps-script/Code.gs`
- Photos: saved to a "Girls Hub Photos" folder in Google Drive, shared by link only

## Files

- `index.html`: the hub members use.
- `admin.html`: the admin page. ⭐ Quick start checklist, 👥 People and join requests, ⏳ Approvals, 🎨 Design (opens ✏️ Customize: look, 🔷 shape and size, layout, 👋 Welcome and 🔗 Links cards, 🚪 sign-in message, stickers, packs, 💾 saved looks, 📋 look codes), 📋 Hub rules, 🔗 Share links. Only owners and grown-ups can use it.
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
5. Add people in Settings → People, or in the Members tab: Name, PIN and Role (owner, grownup or member).

## Making it yours

It looks and works like [Visuals Studio](https://cap136.github.io/VisualsStudio/): chunky outlines, emoji buttons, yellow for whatever is picked, and you change things by tapping them.

- **✏️ Customize** (owner and grown-ups, top right): the page goes into tap-to-edit. Tap the hub name, tagline, announcement or countdown to change them right there. Each Home card gets a yellow bar to move it up or down, to the other column, or hide it. The side panel has:
  - **🎨 Look**: theme (Bubblegum, Studio, Lavender, Garden, Ocean, Sunshine, Sleepover), your own colours, font, header pattern or picture, logo, wallpaper, reaction stickers, 🎲 Surprise me.
  - **🧩 Layout**: tab emojis, names and order, what a letter is called, Home cards, 🌟 Quote of the day and 💡 journal prompts (each can be a new one each day, a surprise every visit, or kept on the first one).
  - **🖼️ Stickers**: turn your own pictures into stickers for pages, posts and reactions.
  - **📦 Packs**: ready-made starts (Girls' night, Little girls, Family, Book club, Sleepover, Visuals Studio).
  Nothing changes for anyone else until you tap **💾 Save for everyone**.
- **⚙️ Settings**: People (join requests, PINs) and Hub rules (version, sections, join code, approvals).
- **🏠 My home feed** (everyone, on My page): their own master settings for the hub: which tab it opens on, letters/photos/own posts, everyone or picked people, hide letters to other people, newest or oldest first, how many at a time, full or compact posts, replies shown or tucked away, ✨ New marks since their last visit, and which Home cards they see. Saved to their account, so it follows them to any device.
- **My page** (everyone): colour, banner pattern or picture, stickers, page font, favourites, feeling, about me, profile picture, light or dark on their own device.
- **🎥 Videos and 🎤 voice messages**: record right in the browser (camera or microphone) or pick a file. Videos up to 1 minute, voice messages up to 3 minutes. They are kept private in the Drive folder (not shared by link) and only play for people signed in to the hub. Turn each on or off in Hub rules.
- **Writing a letter**: pick the paper, add up to 3 stickers, or tap 💡 Need an idea? Letters have a 🖨️ Print button.

Everyone signed in can see every post, including letters addressed to one person.
