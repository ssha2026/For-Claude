# Journaling

A private journal with seven kinds of entry, including a daily gratitude list (感恩/小幸運日記).

- `index.html` is the whole app, hosted with GitHub Pages.
- Entries are stored in a Supabase table (`entries`), not in this repository. Row-level security limits each account to its own rows.
- The key in `index.html` is a Supabase publishable key, which is meant to be public. Never add a secret or service-role key here.

Links: `#procrastinate`, `#complain`, `#needs`, `#reply`, `#gratitude`, `#words` and `#strengths` open that journal; `#records` opens all records.

Export saves all entries as a CSV file. Upload reads that file back and skips entries that are already there.
