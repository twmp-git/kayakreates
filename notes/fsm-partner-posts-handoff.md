# FSM partner announcement posts — ready to publish

Owner asked (1 Dec 2026, Malawi time) for these to go up **today**. This session's Facebook
connection is dead (same token failure as before — see `facebook-handoff.md`); a new session
with a freshly saved token should pick this up immediately.

Images are committed at `notes/assets/fsm-partner-posts/` so nothing needs re-uploading.

## Post today, in this order, as normal (not backdated) posts on Kaya Kreates

1. **`01_mzuzu_youth_office.webp`**
   > We are honoured to welcome the Mzuzu Youth Office as an official partner of The First Sunday Market. Its support strengthens our shared commitment to giving young people in Mzuzu a place to trade, showcase their talent and grow their businesses. We warmly thank the Office for walking with us, and we invite you to join us at Mood Café & Garden on Sunday, 6 December.
   >
   > #FSMMZ #UwunsoNdiMsika #Mzuzu

2. **`02_geniyanga.webp`**
   > We are pleased to welcome GeniYanga as an official partner of The First Sunday Market. GeniYanga is a Malawian platform for sales, ticketing and bookings, and its tools will help us serve our traders and visitors with greater order and care. We are proud to grow alongside a solution built here at home.
   >
   > #FSMMZ #UwunsoNdiMsika #Mzuzu

3. **`03_aluso_media.webp`**
   > Every market carries moments worth keeping, and we are delighted to have Aluso Media as an official partner to capture them. Through its photography, the traders, families and friends who bring The First Sunday Market to life will be seen and remembered. Thank you, Aluso Media, for helping us tell this story.
   >
   > #FSMMZ #UwunsoNdiMsika #Mzuzu

4. **`04_main_poster.webp`**
   > This festive season, we warmly invite you to The First Sunday Market for a day of shopping, food, music, games, children's activities and a raffle, shared with the people of Mzuzu.
   >
   > 📅 Sunday, 6 December, 9AM to 6PM
   > 📍 Mood Café & Garden (Old Samelda), Mzuzu
   > 🎟️ K5,000 in advance and K10,000 at the gate
   > Advance tickets are available at Kwithu, Bella's, Wall Street Cafe and Kaya Kula.
   >
   > If you would like to trade with us, stalls are available for clothes (K10,000), art and agro (K15,000), general goods (K25,000), food (K35,000) and drinks (K35,000).
   >
   > 📞 WhatsApp or call 0880 546 461 or 0997 475 436 to book your stall or ask for more information. We look forward to welcoming you.
   >
   > #FSMMZ #UwunsoNdiMsika #Mzuzu

## Then: daily main-poster post

Owner wants `04_main_poster.webp` (same caption as #4) posted **once a day** until the event.
Today is Tue 1 Dec; event is Sun 6 Dec. Scheduled posts already exist for some of those days
(see `events-log.md` — the swirl promo video on 1 Dec and 4 Dec, the map on 30 Nov, "Tomorrow"
on 5 Dec, "Today" on 6 Dec), so posting the main poster too on those same days would double up.
Planned approach, confirm with owner if they'd rather it run every single day regardless:
- Post it today (as #4 above) — done as part of the batch above.
- Schedule it again for Wed 2 Dec and Thu 3 Dec (the two days with nothing else scheduled yet).
- Skip Fri 4 Dec (swirl video already going out) and Sat 5 Dec ("Tomorrow" post already going
  out), unless the owner says otherwise.
- Don't add it to Sun 6 Dec (event day "Today" post already covers it).

## Facebook Groups — can't be done via the API

A Page access token cannot post into a Facebook Group; Meta removed that for apps. This has to be
done by a person from their own account, or the owner pastes the image + caption in by hand. Tell
the owner this plainly if they ask again — don't attempt it with the Graph API.

## Token check first

Before doing any of the above, confirm the new session's token actually works:
`GET /me?fields=id,name` should return "Kaya Klaude", not an OAuth error. If it still fails, stop
and tell the owner — don't retry blindly.
