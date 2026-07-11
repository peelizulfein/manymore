# ManyMore — free appointment booking for solo tradespeople

**Meet [Wren](https://manymore.ca), your booking assistant.** ManyMore lets plumbers, appliance-repair techs, electricians, HVAC pros, and handymen take real appointments straight into their own Google Calendar — through a link you share or a widget you drop on your website. Wren asks the customer a couple of smart questions, books a genuinely open time slot, and keeps everyone in the loop when plans change.

No app to install. No new schedule to babysit. Your **Google Calendar stays the single source of truth** — ManyMore only ever books into the openings you already have.

> ### 💚 Free while we grow
> ManyMore is **free and unlimited** for our first 100 pros — no monthly fee, no per-booking charge, no credit card to start. We're focused on getting tradespeople booked, not on billing them. (Down the road there'll be a small per-appointment price; you'll know well before anything changes, and early pros are looked after.)

---

## What you get

- **A booking page of your own** — `manymore.ca/slotsmith/book/your-name` — share it in texts, on Google, in your email signature.
- **An embeddable widget** — drop your booking flow right into your existing website.
- **Real calendar slots only** — customers can only pick times you're actually free. Never double-booked.
- **Wren, the assistant** — greets the customer, figures out what the job is, and books it in under a minute.
- **Automatic notifications** — you and the customer both get confirmations by email (and text, where enabled).
- **Running late? One tap.** Tell Wren "I'm 20 minutes behind" or "let them pick a new time," and the customer is notified and can self-reschedule to another open slot — no phone tag.

---

## For service pros — get set up in a few minutes

1. **Sign up.** Go to **[manymore.ca/slotsmith/login](https://manymore.ca/slotsmith/login)** and sign in with your Google account (the one with your work calendar).
2. **Connect your calendar.** Give ManyMore permission to read your free/busy times and write bookings. This is how we make sure you're never double-booked.
3. **Add your services.** List what you do and how long each job takes (e.g. "Diagnostic visit — 60 min"). Wren uses these to book the right amount of time.
4. **Set your hours.** Tell us the days and times you take work.
5. **Share your link.** Your booking page is live at `manymore.ca/slotsmith/book/your-name`. Put it wherever customers find you — or embed it on your site (below).

That's it. When someone books, it lands on your calendar and you both get a confirmation.

---

## For web developers — embed the widget

Building or maintaining a site for a tradesperson? Add their ManyMore booking flow with a single iframe. No SDK, no build step, no API keys.

```html
<iframe
  src="https://manymore.ca/slotsmith/book/YOUR-SLUG?embed=1"
  title="Book an appointment"
  style="display:block; width:100%; height:760px; border:0;"
  loading="lazy">
</iframe>
```

- Replace `YOUR-SLUG` with the pro's booking handle (the last part of their booking-page URL).
- `?embed=1` renders a clean, light-mode widget with no ManyMore site chrome — it inherits the surrounding page.
- Set `width:100%` and let the iframe size to its container; `760px` is a good starting height for most flows.
- Works in any HTML page — plain sites, WordPress (Custom HTML block), Squarespace/Wix embed blocks, React/Vue (`<iframe>` as-is).

**We build *with* web developers, not against them.** If you look after a pro's website, you keep that relationship — ManyMore is just the booking engine behind it.

---

## How it works

1. A customer opens the booking page (yours or embedded) and tells Wren what they need.
2. Wren asks a couple of quick, trade-aware questions and finds the real open slots on your calendar.
3. The customer picks a time and leaves their contact details.
4. The appointment is written to your Google Calendar; you both get a confirmation.
5. If something changes, Wren proactively reaches the customer and offers new times — one tap for you.

Your calendar is always the source of truth. ManyMore reads and writes to it; it never keeps a competing schedule.

---

## FAQ

**Do my customers need an account or an app?**
No. They open a link, answer a couple of questions, and they're booked. Nothing to download.

**Which calendar do you support?**
Google Calendar today. It's the calendar we read your availability from and write bookings into.

**Is it really free?**
Yes — free and unlimited for our first 100 pros, no card required. A small per-appointment price comes later, with plenty of notice.

**What does Wren actually do?**
Wren handles the conversation: understands the request, books an open slot, and coordinates reschedules. It only ever acts through the same verified availability and booking checks the rest of the app uses — it can't double-book you.

**I'm not techy. Can I still use it?**
Yes. If you can sign in with Google, you can be set up in minutes. Stuck? Reach out via [manymore.ca](https://manymore.ca).

---

## Links

- **Website:** [manymore.ca](https://manymore.ca)
- **Sign up:** [manymore.ca/slotsmith/login](https://manymore.ca/slotsmith/login)
- **Privacy:** [manymore.ca/privacy](https://manymore.ca/privacy) · **Terms:** [manymore.ca/terms](https://manymore.ca/terms)

*Booking that runs itself, so you can get back to the job.*
