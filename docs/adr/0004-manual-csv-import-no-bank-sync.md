# Transactions come from a manual monthly ING CSV export

There is no automatic bank sync. The user downloads a CSV from ING's website about once a month (around 30 seconds of work) and imports it. ING has no personal API, and the PSD2 open-banking route (GoCardless/Nordigen) no longer accepts new sign-ups, so there was no workable alternative. The app is built around keeping that manual step small. Supporting another bank means writing another CSV parser.
