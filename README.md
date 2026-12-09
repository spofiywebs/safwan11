# Zaeem & Farah · Wedding Invitation

A single-page, mobile-friendly digital wedding invitation.

## Features
- Animated "doors" cover that opens on tap
- Background music with mute toggle
- Live countdown to the wedding
- Order of the evening
- Venue map with directions and copy-address button
- RSVP contacts with call and WhatsApp buttons
- "Save date" calendar link

## Project structure
```
index.html      # the whole invitation (HTML, CSS and JS in one file)
assets/
  photo.jpg     # couple photo
  map.jpg       # venue map image
  music.mp3     # background music
vercel.json     # Vercel config
```

## Run locally
Open `index.html` in a browser, or serve the folder:
```bash
npx serve .
```

## Deploy on Vercel
1. Push this repo to GitHub.
2. Go to https://vercel.com/new and import the repository.
3. Framework preset: **Other**. Build command and output directory can stay empty.
4. Click **Deploy**.

## Editing details
Search `index.html` for these to update the content:
- Names, parents' names: the `.script` and `.par` blocks
- Date and time: the `<script>` at the bottom (`new Date("2027-01-10T19:30:00+05:00")`) and the calendar link
- Schedule: the `.ev` blocks
- Venue and address: the `#venue` section and the "Copy address" script
- RSVP contacts: the `#rsvp` section

Replace `assets/music.mp3`, `assets/photo.jpg` or `assets/map.jpg` to change media.
