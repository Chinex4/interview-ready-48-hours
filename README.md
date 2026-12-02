# Interview Ready in 48 Hours: Sales Page

The sales page for the ebook **Interview Ready in 48 Hours** by Chinex.

It's a single static page (`index.html`) with no build step. Images live in `assets/`.

## Add your payment link

1. Open `index.html`.
2. Near the bottom, find this line:

   ```js
   const BUY_URL = "";
   ```

3. Paste your Selar, Paystack or Flutterwave payment link between the quotes, for example:

   ```js
   const BUY_URL = "https://selar.co/your-product";
   ```

4. Save, commit and push. Every "Buy now" button on the page will now open your payment link.

Until a link is added, the buttons scroll to the pricing section.

## Hosting

This repo is set up for **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root).

## Note

The ebook files (PDF and Word) are intentionally **not** in this repo, so they can't be downloaded for free. Deliver them through your payment platform.
