# Canteen (canteen.3apes.club)

Formerly "Tiffin" (tiffin.3apes.club now forwards here). Firestore paths still use the names `tiffin/settings` and `days/...` so existing data keeps working.

Group canteen lunch ordering. The organiser adds a day's menu and cut-off time; everyone picks their name once, orders before the cut-off, and pays the organiser (UPI button if a UPI ID is set in Setup). The Orders tab shows per-dish totals to send the cook (Share on WhatsApp) and lets anyone mark who has paid.

- No sign-in; anyone with the link can read and write.
- Data: Firestore, same project as Shuttle Split. `tiffin/settings` {people, upi, cutoff, cur}; `days/{YYYY-MM-DD}` {items:{id:{name,desc,price,order}}, cutoff, closed}; `days/{date}/orders/{personId}` {person, items:{itemId:qty}, note, paid, at}.
- Rules for both apps: `firestore.rules`.
- With `config.js` empty it runs in demo mode with sample data in memory.

**Moved (2026-12-01):** this app now lives at https://3apes.club/canteen/ (source: dckumar/3apes-home, folder `canteen/`), so one sign-in covers every club app. This repo only serves a redirect for old links and home-screen icons.
