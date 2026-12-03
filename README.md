# Konkan Tours & Travels — homepage redesign

A single-file homepage concept (`index.html`) for konkanbus.net: light blue design, English / Marathi toggle, timetable, festival banner, WhatsApp quote form and seat alerts, plus motion (the hero bus drives Mumbai → Goa).

## Edit before going live

Everything the owner needs to change is in the `CONFIG` block at the top of the `<script>` in `index.html`:

- `whatsapp` — confirm the WhatsApp business number.
- `fares` — lowest fare per route. `null` shows "Check seats".
- `seatsLeft` — "Only N seats left" tags. Only use real numbers from TicketSimply.
- `festivals` — banner text in English and Marathi.

The Marathi strings (`MR`) should be proofread by a native speaker.

## Booking engine

The live booking runs on TicketSimply. Their search state is not in the URL, so **Find buses** currently opens the existing booking homepage. To book directly from this page, apply the design inside TicketSimply's theme or ask TicketSimply for an embeddable search widget.
