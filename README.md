# Local Books — reserve online, collect in store

Website for the Local Books 12-week trial: 20 staff-picked graphic novels with price, availability and a staff review, 48-hour reservations paid at the counter, a "Help me choose" recommender, weekly staff review links and a free email membership.

**Live site:** https://byt3kn8.github.io/local-bookstore/

No server, database or API keys. It runs on GitHub Pages.

## Update the shelf
Edit `books.json` on GitHub (pencil icon) and commit:
- `stock` — copies on the shelf (0 shows "On order", 1–2 shows "Only N left")
- `price`, `review`, `staff` — shown on each book
- `store.lastStockCheck` — date shown above the shelf
- `store.weeklyPick` — the `id` of this week's video pick
- `store.email` — **set this to the real reservations inbox**; reservation and membership requests are sent there by email

Covers load automatically from Open Library. To use your own photo of a cover, add `"cover": "covers/name.jpg"` to a book and upload the image to a `covers` folder.

## Track channels
Share links with a source so each reservation email says where the customer came from:
- Instagram: `https://byt3kn8.github.io/local-bookstore/?src=instagram`
- TikTok: `https://byt3kn8.github.io/local-bookstore/?src=tiktok`
- Newsletter: `https://byt3kn8.github.io/local-bookstore/?src=email`

Photos: Unsplash (Katelyn Warner, Rahul Mishra, Tom Juggins). Covers: Open Library. Prices are examples for the trial.
