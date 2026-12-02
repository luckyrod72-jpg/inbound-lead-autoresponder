# B2 test record — final configuration (Tally)

Both routes were tested end to end against the live scenario in its final
configuration on 2026-12-01: Make scenario 7261355 "B2 — AI Inbound Lead
Autoresponder (Tally)", ACTIVE, intake = Tally form "B2 Intake — AI Inbound
Lead Autoresponder" (form ID redacted in this public copy), Anthropic via the account's
single funded connection, Gmail sends from the owner's Gmail connection.
Each route passed twice (two independent submissions per route, same
results); the fully documented run of each pair is recorded below. Every
test email went to the test inbox luckyrod72@gmail.com. Prospects,
businesses and phone numbers are fictional; the prospect site is
books.toscrape.com, a public demo site built for scraping practice.

# Personalized route — run 9af6be49 (2026-12-01, 3:57 PM PT)
Form: Tessa / Books to Scrape / luckyrod72@gmail.com / https://books.toscrape.com / +1 702-555-0142
Result: Success, 2 minutes, 7 operations, 65.2 KB. Route taken: Personalized
(site read, AI usable). Fallback modules did not fire.

## Module 6 (Claude, claude-sonnet-5-5) text response = Email 1 body
Subject: Thanks for reaching out, Tessa

Hi Tessa, Thank you for filling out our intake form. I took a look at your
website and noticed that your catalogue lists 1000 books across a wide range
of categories, from Travel and Mystery to Poetry and Science Fiction.
Someone from our team will follow up with you shortly. Roderick, We Deploy
and Manage Business Systems

## Email 2 (after 120 s pause)
Subject: Quick follow-up, Tessa

Hi Tessa, Quick follow-up. Would a short call later today or tomorrow work
for you? Send me a couple of times that work for you and I'll call you at
+17025550142. Thanks, Roderick, We Deploy and Manage Business Systems

# Forced-fallback route — run ed77ceb1 (2026-12-01, 4:01 PM PT)
Form: Tessa / Fallback Test Co / luckyrod72@gmail.com / https://this-domain-does-not-exist-abc123.com / +1 702-555-0142
Result: Success, 2 minutes, 7 operations, 2.6 KB. Website fetch failed with
ConnectionError "Service is not reachable" → "Site unreachable: continue with
no data" handler ran → router took the Fallback route. Personalized modules
did not fire.

## Email 1 (fallback)
Subject: Thanks for reaching out, Tessa

Hi Tessa, Thanks for filling out our intake form. We've got your details,
and someone from We Deploy and Manage Business Systems will be in touch
shortly, so keep an eye on your inbox. Roderick, We Deploy and Manage
Business Systems

## Email 2 (after 120 s pause)
Subject: Quick follow-up, Tessa — body includes "I'll call you at +17025550142",
signed Roderick, We Deploy and Manage Business Systems.

# Corroborating runs (same day, same configuration)
- Personalized: run 1914a979 — Claude succeeded with a personalized line on
  Books to Scrape's categories (Travel, Mystery, Science Fiction); both
  personalized emails sent; fallback silent.
- Fallback: run ce754fe1 — website invalid-test-site-9999.example.com; HTTP
  ConnectionError caught by the "Site unreachable" handler; both generic
  emails sent; personalized silent.

# Switchover state at close-out (verified 2026-12-01, ~4:05 PM PT)
- 7261355 (Tally): ACTIVE — the live B2 intake.
- 7255106 (Typeform): INACTIVE, not deleted (run history retained).
- Make holds exactly one Anthropic connection (ID 8682888, funded); the two
  unused connections were deleted 2026-12-01.

## Screenshots
- B2-canvas-7261355.pdf — canvas of scenario 7261355 (final Tally build):
  Tally trigger → HTTP fetch → HTML-to-text → Claude → router →
  personalized branch (Gmail, Sleep 120 s, Gmail) and fallback branch
  (Gmail, Sleep 120 s, Gmail), with Resume handlers under the HTTP fetch
  ("Site unreachable") and under Claude ("AI failed").
- B2-run-history-2026-12-01.pdf — run history listing the four final test
  runs above, all Success.
Email bodies are documented as text above; no inbox screenshots are included
in this package.
