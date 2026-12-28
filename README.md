# AI Inbound Lead Autoresponder

A Make automation that answers a new lead within minutes — with a thank-you email that names something true and specific about their business, followed by a short note asking for a time to talk.

## The problem it solves

A lead who fills out your form and hears nothing goes shopping. By the time a person replies the next morning, the prospect has already talked to whoever answered first. The usual fix — a generic auto-reply — reads as a robot and buys no goodwill. The real fix is a fast reply that proves someone actually looked.

## What it does

- A completed intake form starts the run immediately.
- The system fetches and reads the prospect's own website, and the AI writes the thank-you from what that site actually says — greeted by first name, one specific, true detail about their business, no invented facts, no prices, no hype.
- Two emails go out, a couple of minutes apart: the thank-you, then a follow-up asking for a call time. The recipient is always the address from the form itself.
- If the website can't be read, or there is nothing true and specific to say, the AI says so internally and a prompt, friendly generic pair goes out instead. One way or the other, a lead is never left in silence.

## Evidence it works

Tested end to end in its final configuration (December 1, 2026), with every email landing in a test inbox and all prospects fictional:

- **Personalized route:** the AI spotted that the test prospect's catalogue lists 1,000 books across categories from Travel and Mystery to Poetry and Science Fiction — and said exactly that in the thank-you.
- **Fallback route:** with an unreachable website, the run continued into the generic pair instead of dying — both emails still sent.
- Each route passed twice, in two independent submissions with the same results. The scenario canvas, the run history, and the full test record — including both email pairs verbatim — are in this repo.

## Stack

Make · Tally · Anthropic Claude · Gmail

## What a client version looks like

Your intake form, your name on the signature, and the reply sent from your own business domain with proper sending setup (SPF, DKIM, DMARC) so it lands in the inbox, not spam. A named person samples the AI's replies weekly and tightens the wording when something reads wrong — the automation writes the emails; that person answers for what they say.

---

Implemented from the Maker Zero curriculum by Nick Saraev. Built, tested, and documented by Roderick Adams.
