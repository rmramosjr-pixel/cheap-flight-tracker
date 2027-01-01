# n8n Flight Price Tracker

Daily MNL–IAD round-trip flight price tracker with Slack alerts.

## How it works
1. Runs every day at 8:00 AM (Asia/Manila)
2. Searches round-trip fares using the Parallel API
3. Parses the results with a Code node
4. Saves the results to Supabase, skipping duplicates
5. Sends a Slack alert for fares between PHP 60,000 and 70,000

## Tech stack
n8n, JavaScript, Parallel API, Supabase, Slack

## Workflow
![Workflow](Flight%20Tracker.png)

## Saved results (sample)
![Supabase table](supabase.png)

## Setup
1. Import `mnl-iad-flight-tracker.json` into n8n
2. Add your Parallel API key, Supabase project URL and key, and Slack channel
3. Create a `flight_price_checks` table with a unique `dedupe_key` column
4. Test the workflow, then activate it
