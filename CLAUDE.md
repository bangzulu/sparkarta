# sparkarta: interaktiv spårtrafikkarta med fordon i realtid

- Webbversion av SL:s spårtrafikkarta: zoom, panorering, markera en linje, fordon som rör sig i realtid.
- Data: GTFS Regional, statisk och realtid. Hämtas via navet: statisk från navets datarelease, realtid från `navet-api.fly.dev/v1/rt` (`server.py`, STATIC_URL/RT_BASE). Direkt från Trafiklab bara med egna nycklar i `.env`.
- Allt på Fly: `server.py` serverar kartan och realtiden på `sparkarta.fly.dev`. Gamla GitHub Pages-adressen skickar bara vidare (`vidarekoppling/`).
- Realtidsnyckeln får aldrig synas i webbläsaren. Inga externa triggertjänster (t.ex. cron-job.org).
- Hämta realtid bara när någon använder kartan, inte i ett ständigt schemalagt jobb (servern slutar hämta efter IDLE_AFTER_SECONDS utan besökare).
- Secret: FLY_API_TOKEN.
