# B2 — AI Inbound Lead Autoresponder (Make)

## What this does

When a prospect fills out your intake form, this scenario reads their website and sends them two emails within minutes: a thank-you that mentions something true and specific about their business, then a short follow-up asking for a time to talk. If their website can't be read, or the AI has nothing true and specific to say, they still get a prompt, friendly pair of emails. A lead is never left in silence.

## How it works

1. **Tally: Watch New Responses (instant).** A completed intake-form submission starts the run, immediately as the response arrives.
2. **HTTP: Make a request (GET)** for the website URL the prospect typed. If the site can't be reached, a **Resume** handler continues the run with empty data instead of stopping it.
3. **Text parser: HTML to text.** The site's content as plain text.
4. **Anthropic Claude: Create a Prompt** (model `claude-sonnet-5-5`). It writes the thank-you email from the website text and the form answers. The rules: greet by first name, thank them for the form, mention one thing the website actually says, never invent facts or claims, no prices, no hype. If the site is too thin to say anything true and specific, it replies with the single word `NO_PERSONALIZATION` instead of an email. If the AI step errors, a **Resume** handler continues the run.
5. **Router, two routes:**
   - **Personalized route.** It runs only when the site text is over 200 characters and the AI wrote a real email. Email 1 is the AI thank-you, then a 2-minute pause, then Email 2, the follow-up.
   - **Fallback route.** It runs when the site couldn't be read or the AI reply isn't usable. Email 1 is a generic thank-you, then a 2-minute pause, then the same follow-up.
6. **Gmail: Send an email**, four modules in all. The recipient is always the email address from the form answer; there is no hard-coded recipient anywhere. The follow-up offers a call at the phone number they gave. If they left the phone field blank, it just says "I'll give you a call."

## What it takes to run

**Accounts and connections the owner authorizes in Make**
- **Tally**: the connection, plus the webhook the Watch New Responses module registers on the form.
- **Anthropic Claude**: an API key with credit on the account.
- **Gmail**: the connection must allow **sending** email, not only drafts.

**Placeholders to fill**

| Placeholder | Where | What goes there |
|---|---|---|
| `FORM_ID_PLACEHOLDER` | Module 1 (Tally trigger) | Your intake form |
| Field mappings from the Tally trigger (First name, Company, Email, Website, Phone) | Modules 4, 6, 8, 10, 11, 15 | Map each downstream field from the trigger's Fields output after one test response comes in, using Make's mapping panel. |
| `SENDER_FIRST_NAME_PLACEHOLDER`, `SENDER_COMPANY_PLACEHOLDER` | Module 6 prompt and the email bodies in modules 10, 11 and 15 | The person and business signing the emails |

**Intake form (5 questions):** first name (required), company or business name (required), email (required), website URL (required), phone (optional).

## What a production version adds

- **Sending-domain setup and warm-up.** Send from the business's own domain, with SPF, DKIM and DMARC records in place, and ramp volume up gradually, so replies land in the inbox and not in spam. A personal Gmail account is for testing only.
- **A named person who reviews response quality weekly.** One owner reads a sample of the AI thank-yous every week and checks them for accuracy and tone. They tighten the prompt when something reads wrong. The automation writes the emails; that person answers for what they say.
- **An off switch the owner controls.** The scenario's on/off toggle, plus a documented step for the owner to pause it in one click, for example during an outage, a holiday closure, or when the inbox can't keep up with replies.
- **Monitoring and protection:** an alert on every failed run, a check that both emails actually sent, and a guard so one email address can't trigger the sequence repeatedly.

## What changed from the source design, and why

- **The fallback route actually runs.** In the source, a failed website fetch went to an *Ignore* handler. Ignore stops the run, so the fallback route never fired and the lead heard nothing. Here, a *Resume* handler keeps the run going into the fallback route.
- **"Nothing usable" includes the AI step.** The AI replies `NO_PERSONALIZATION` when the site doesn't support a true, specific line, and an AI failure resumes into the fallback route. Both cases send the generic pair.
- **The email order follows the build prompt.** Email 1 is the thank-you that references the business, and Email 2 is the follow-up. The source sent a generic thank-you first and the AI email second.
- **The email copy is honest.** The source's template had the sender claim to be out of the office in every reply. That claim is gone, and the prompt forbids inventing facts.
- **The recipient is the form's email answer.** The source hard-coded the author's own address on every send.
- **Model, pauses and sender.** The model is `claude-sonnet-5-5` instead of `claude-3-5-sonnet-20240620`. The pause between emails is 2 minutes instead of 10 seconds, to read as a person. Sending moved from a generic SMTP email module to Gmail.
- **The intake form tool is Tally.** The build was first assembled on Typeform, whose free plan caps responses at 10 per month. It was rebuilt on Tally (free plan: unlimited responses) with a single instant trigger module replacing Typeform's Watch + Sleep + List Responses chain, and every downstream field re-mapped to the Tally trigger. Both routes were re-tested end to end after the swap (see the test record).

## Credit

Implemented from the Maker Zero curriculum by Nick Saraev. Built, tested, and documented by Roderick Adams.
