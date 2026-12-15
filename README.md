# Vedic Healing for Pain Relief - Sanrakshan booking app

A free, single-page booking website. Clients choose a focus area and package, see prices and discounts, and send a ready-made booking message to your WhatsApp (+91 9220622005). There is no payment on the site: you share your payment QR code on WhatsApp after confirming the slot.

## Launch free on GitHub Pages (about 5 minutes)
1. Sign in to github.com (account: Trainer-Ajay).
2. Click **New repository**. Name it `vedic-healing`. Choose **Public**. Click **Create repository**.
3. Click **uploading an existing file**. Drag in ALL files from this folder: `index.html`, `sw.js`, `manifest.webmanifest`, `.nojekyll`, `README.md` and the whole `icons` folder. Click **Commit changes**.
   (If your computer hides `.nojekyll`, skip it. The site works without it.)
4. Go to **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**. Click **Save**.
5. Wait 1 to 2 minutes. Your link will be: `https://trainer-ajay.github.io/vedic-healing/`
6. Share the link on WhatsApp, Instagram and Google Business. On a phone, clients can use "Add to Home Screen" to install it like an app.

## Change prices, discounts, hours
Open `index.html` in GitHub (pencil icon) and edit the `CONFIG` block near the top of the script:
- `sessionPrice` : price of one 60-minute session (now 5000)
- `welcomeDiscountPct` : first-session discount (now 15)
- `packages` : sessions and `discountPct` for each pack (3-pack 10%, 6-pack 20%, monthly plan 4 sessions 10%)
- `firstHour` / `lastHour` : working hours (10 to 17, so the last session starts at 4 pm)
- `whatsapp` : number with country code, no + sign

All prices on the page update automatically.

## How a booking works
1. Client picks focus areas, package, and enters details.
2. They tap **Send booking on WhatsApp**. Your WhatsApp receives a complete message with a reference number.
3. You confirm the slot and send your payment QR code on WhatsApp. They pay after receiving it.
