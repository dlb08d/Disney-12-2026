# Disney New Year 2026 — Family itinerary

Mobile-first website for December 28, 2026–January 1, 2027, modeled on the Amelia Island 2026 itinerary.

## Publish with GitHub Pages
Go to repository **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, set **main** and **/(root)**, and save.

Expected address: https://dlb08d.github.io/Disney-12-2026/

The site is currently in a public repository. No private confirmation numbers, ticket IDs, access codes, or email addresses are included in the site.

## User workflow
- **Itinerary**: day selector, time-stamped activities, confirmation labels, Apple Maps, completion/skipped, per-activity notes, reset day, next stop.
- **Explore**: festival food highlights, dining and backups, park reminders, trip checklist, save choices.
- Device-local states are saved in browser localStorage. They **do not sync** across family devices.
- On reopen, the site attempts to scroll to the first unfinished activity on the previously selected day.
- iPhone: open in Safari → Share → Add to Home Screen.

## Updates
Send a new reservation screenshot or itinerary change in the ChatGPT Disney project; the site's schedule data is stored as the `DAYS` and `EXPLORE` arrays within `index.html`.

## Known tentative items
Grand Floridian Café arrival dinner, Summer House on the Lake lunch, early Magic Kingdom quick-service meal targets, and some showtimes. Coral Reef may remain booked in Disney and must be canceled separately if the family selects festival-booth dinner. Disney reservations and showtimes should be rechecked in the official app.

## Version update blurb
Initial Disney New Year's 2026 site: responsive two-tab family guide; five-day itinerary with confirmed EPCOT Biergarten Candlelight package, Hollywood & Vine and Oga's; mapped festival dinner stroll, 6:30 PM Magic Kingdom fireworks, 8 PM Fantasmic! with 7:15 PM line-up, local completion/skip/notes and automatic return to next unfinished activity.
