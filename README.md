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
