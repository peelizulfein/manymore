# ManyMore — the front desk for solo tradespeople

**Meet [Wren](https://manymore.ca), your assistant.** ManyMore gives plumbers, appliance-repair techs, electricians, HVAC pros, detailers, and handymen a front desk that never steps away from the phone. Wren **answers your calls**, chats with customers on your booking page or website, books real openings straight into your Google Calendar, sends quotes and invoices, and keeps everyone in the loop when plans change.

No app to install. No new schedule to babysit. Your **Google Calendar stays the single source of truth** — ManyMore only ever books into the openings you already have.

> ### 💚 Your first 20 bookings are free
> After that it's **$2 per confirmed booking, never more than $50 a month.** No monthly fee, no contract, no card to sign up. You only pay when Wren actually puts work on your calendar — a missed call costs more than that.

---

## What you get

- **Wren answers your phone.** You get a local number for Wren; forward your line to it (or put it on your van). Wren picks up in seconds, day or night, finds out what the job is, books a real opening, and texts the customer a confirmation. Emergencies and anything she can't handle get passed straight to you.
- **A booking page of your own** — `manymore.ca/slotsmith/book/your-name` — share it in texts, on Google, in your email signature.
- **An embeddable widget** — drop the same assistant into your existing website.
- **Real calendar slots only** — customers can only pick times you're actually free. Never double-booked.
- **You stay in control.** New requests land on your dashboard and your phone; accept with one tap, or decline with a reason and Wren tells the customer.
- **Quotes and invoices.** Jobs that need a quote come to you with the details and photos; invoices go out by text and email when the work is done.
- **Automatic notifications** — you and the customer both get confirmations by text and email.
- **Running late? One tap.** Tell Wren "I'm 20 minutes behind" or "let them pick a new time," and the customer is notified and can self-reschedule to another open slot — no phone tag.

---

## For service pros — get set up in a few minutes

1. **Sign up.** Go to **[manymore.ca/slotsmith/login](https://manymore.ca/slotsmith/login)** and sign in with your Google account (the one with your work calendar).
2. **Connect your calendar.** Give ManyMore permission to read your free/busy times and write bookings. This is how we make sure you're never double-booked.
3. **Add your services.** List what you do and how long each job takes (e.g. "Diagnostic visit — 60 min"). Wren uses these to book the right amount of time.
4. **Set your hours and area.** Tell us the days and times you take work and where you go. Wren won't book outside either.
5. **Share your link — and forward your phone.** Your booking page is live at `manymore.ca/slotsmith/book/your-name`. Ask us for your Wren number and forward your business line to it when you're on a job (or all the time).

That's it. When someone books, it lands on your calendar and you both get a confirmation.

---

## For web developers — embed the widget

Building or maintaining a site for a tradesperson? Add their ManyMore assistant with a single iframe. No SDK, no build step, no API keys.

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
- Put it where a visitor who wants to book will see it — a "Book now" page or section, not the footer.

**We build *with* web developers, not against them.** If you look after a pro's website, you keep that relationship — ManyMore is just the front desk behind it.

---

## How it works

1. A customer calls the pro's number, or opens the booking page (hosted or embedded), and tells Wren what they need.
2. Wren asks a couple of quick, trade-aware questions, checks the pro's area and hours, and finds the real open slots on the calendar.
3. The customer picks a time and confirms their details. Phone callers get a text to check what Wren heard and add an email.
4. The pro accepts from the dashboard (or the appointment is confirmed straight away, if they've set it that way). The appointment is written to Google Calendar; both sides get a confirmation.
5. If something changes, Wren proactively reaches the customer and offers new times — one tap for the pro.

Your calendar is always the source of truth. ManyMore reads and writes to it; it never keeps a competing schedule.

---

## FAQ

**Do my customers need an account or an app?**
No. They call, or open a link, answer a couple of questions, and they're booked. Nothing to download.

**What happens when Wren answers a call?**
She introduces herself as your assistant (and as an AI), finds out what the job is and where, offers real openings, and books it. If it's an emergency, or the caller asks for you, she passes the call to you. After the call the customer gets a text with what was booked and a link to check their details.

**Which calendar do you support?**
Google Calendar today. It's the calendar we read your availability from and write bookings into.

**What does it cost?**
Your first 20 bookings are free. Then $2 per confirmed booking, capped at $50 a month. No monthly fee, no contract, and we only ask for a card once you've used your free bookings.

**Where does it work?**
Canada today; US pros are welcome and texting there is rolling out.

**What does Wren actually do?**
Wren handles the conversation — on the phone or in chat: understands the request, books an open slot, sends quotes and reschedules. It only ever acts through the same verified availability and booking checks the rest of the app uses — it can't double-book you.

**I'm not techy. Can I still use it?**
Yes. If you can sign in with Google, you can be set up in minutes. Stuck? Reach out via [manymore.ca](https://manymore.ca).

---

## Links

- **Website:** [manymore.ca](https://manymore.ca)
- **Sign up:** [manymore.ca/slotsmith/login](https://manymore.ca/slotsmith/login)
- **Privacy:** [manymore.ca/privacy](https://manymore.ca/privacy) · **Terms:** [manymore.ca/terms](https://manymore.ca/terms)

*A front desk that runs itself, so you can get back to the job.*
