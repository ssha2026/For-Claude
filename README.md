# 調整壞習慣

A private journal for two habits: procrastinating and complaining.

- `index.html` is the whole app, hosted with GitHub Pages.
- Entries are stored in a Supabase table (`entries`), not in this repository. Row-level security limits each account to its own rows.
- The key in `index.html` is a Supabase publishable key, which is meant to be public. Never add a secret or service-role key here.

Links: `#complain` and `#procrastinate` open a new entry, `#records` opens all records.
