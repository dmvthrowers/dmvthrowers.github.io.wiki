# Event Management

How to post, update, and archive events on the DMV Throwers website.

---

## Monthly Meetup Updates

Meetup info lives in `events.html`. Each month has a card with:
- Date and time
- Location
- Flyer image (from `assets/images/events/`)

### To update for a new month:
1. Add the new flyer image to `assets/images/events/`
   - Naming convention: `DMV Throwers [Month] [Year].png`
2. Update the event card in `events.html` with the new date and image path
3. Archive past months by moving their cards below the current events or removing them

---

## Event Flyer Naming

```
assets/images/events/DMV Throwers April 2026.png
assets/images/events/DMV Throwers May 2026.png
assets/images/events/DMV Throwers June 2026.png
```

---

## VSYC-26 Updates

See [[VSYC-26]] for full documentation on the contest pages.

Common updates:
- **Pricing changes** — edit `vsyc26-register.html`
- **New sponsor confirmed** — update tier cards in `vsyc26-sponsors.html`
- **Schedule finalized** — update `vsyc26-schedule.html`
- **Registration opens** — update the "REGISTRATION OPENS" box in `vsyc26-register.html` with the actual link

---

## Posting a New Event (Non-Meetup)

If adding a special event (workshop, collab, etc.):

1. Add an event card to `events.html`
2. Include: title, date, time, location, description
3. Add a flyer image if available
4. If it's a major event, consider creating a dedicated page

---

## Social Media Coordination

When updating the site with new events:
- Post matching content on [@dmv_throwers](https://instagram.com/dmv_throwers)
- Update the [Linktree](https://linktr.ee/dmvthrowers) if links change
- For VSYC-26: also post on [@vastateyoyocontest](https://instagram.com/vastateyoyocontest)
