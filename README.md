# letsgo

A group trip planner that settles the arguments. Everyone answers a 3-minute form
(dates, budget, 100 points across activities, where they'd stay, deal-breakers),
and letsgo picks the plan that's fairest to the least happy person: which route,
how many nights in each stop, and where to stay. Then it builds the day-by-day.

Live at https://seylalalken.com/letsgo

## How it works
- One static page (`index.html`), no build step. Served by GitHub Pages.
- Trips are private by link, like When2meet: `/letsgo` creates a trip, and each
  trip lives at `/letsgo/?trip=<random id>`.
- Data lives in Supabase. The browser can only call the functions in `setup.sql`,
  each of which needs the exact trip id, so trips can't be listed.
- Without keys in `config.js`, the page runs in preview mode (answers stay in the
  browser).

## Set up the database
1. Create a Supabase project.
2. Run `setup.sql` in the SQL editor.
3. Put the project URL and publishable key (`sb_publishable_...`) in `config.js`.

Prices other than ones the group enters are rough prototype estimates.

## Security
- No secrets live in this repo. `config.js` holds only the Supabase project URL and
  publishable key, which are public by design; the secret key is never used here.
- The browser can only call the functions in `setup.sql`, and each needs a trip's
  exact random id, so trips can't be listed or read without their link.
- Everything loaded from the database is cleaned (types, lengths, allowed values,
  https-only links) and escaped before display, so saved text can't run as code.
- A Content-Security-Policy limits the page to talking to this Supabase project,
  the page sends no referrer (trip links don't leak to outside sites), and it
  refuses to be embedded in other sites.
