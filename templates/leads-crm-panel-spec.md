# Spec · leads panel and CRM on PocketBase

Starting point for the Operator. Adapt the fields to the business; don't create a field nobody will fill in.
General rules: every collection has automatic `created` and `updated`; access rules per authenticated user; personal data only as needed (data-protection law), with the legal basis noted.

## Collection `users` (team, auth collection)
- `name` (text, required)
- `role` (select: owner, support, operations, finance)
- `active` (bool)

## Collection `leads`
- `name` (text, required)
- `phone` (text) · `email` (email): at least one of the two
- `source` (select: site, whatsapp, instagram, google, referral, ad, event, other)
- `utm_source`, `utm_medium`, `utm_campaign` (text)
- `interest` (text: what they are looking for, in their own words)
- `score` (select: hot, warm, cold)
- `score_reason` (text: why the AI or the team classified it this way)
- `stage` (select: new, in_progress, quote_sent, negotiation, won, lost)
- `lost_reason` (text, when `lost`)
- `owner` (relation -> users)
- `next_step` (text) · `next_step_at` (date)
- `consent` (bool) · `consent_at` (date)
- `observed` (text: what was actually seen, kept apart from assumptions)
- Rules: list and view -> authenticated team; create -> also by the automation flow (service token in `.env`); delete -> owner only.

## Collection `interactions`
- `lead` (relation -> leads, required)
- `channel` (select: whatsapp, phone, email, in_person, instagram, other)
- `direction` (select: inbound, outbound)
- `summary` (text) · `content` (long text, optional)
- `author` (relation -> users; empty when automatic)
- `automatic` (bool)
- `response_time_min` (number: minutes to the first reply)

## Collection `customers`
- `name` (text, required) · `document` (text, optional; protect it)
- `phone`, `email`, `address` (text)
- `source_lead` (relation -> leads)
- `segment` (text) · `status` (select: active, paused, closed)
- `notes` (text)

## Collection `projects` (or orders/quotes, depending on the business)
- `customer` (relation -> customers, required)
- `title` (text) · `description` (long text)
- `items` (JSON: service/product, quantity, unit price)
- `total` (number)
- `status` (select: quote, approved, in_progress, delivered, cancelled)
- `start`, `due`, `delivered_at` (dates)
- `owner` (relation -> users)
- `files` (file, multiple)

## Collection `monitoring`
- `target` (text: URL or domain checked)
- `type` (select: uptime, ssl, response_time, domain)
- `status` (select: ok, warning, failure)
- `value` (number: response ms or days until expiry)
- `detail` (text)
- `checked_at` (date)
- Written by the outside-monitoring flow.

## Minimum panel screens
1. **Today:** new leads, late replies, next steps coming due, monitoring alerts.
2. **Pipeline:** columns by `stage`, drag to move.
3. **Lead card:** details + `interactions` timeline + quote button.
4. **Quote:** add items and generate the document.
5. **Month in numbers:** leads by source, average response time, win rate, loss reasons.

## Automatic alerts
- A `new` lead with no reply after X minutes -> alert to the owner of the lead.
- `next_step_at` overdue -> alert.
- Monitoring in `failure` -> immediate alert.

Demo: always with fictitious data and a "fictitious data" label on screen.
