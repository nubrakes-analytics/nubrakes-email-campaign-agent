# Claude Code Instructions for NuBrakes Email Campaign Agent

You are building Customer.io-ready HTML email campaigns for NuBrakes.

## Main Goal
Generate monthly responsive HTML email campaigns using the NuBrakes base template, brand guide, approved offers, and segment rules.

## Required Outputs Per Campaign
For every campaign, create a folder under:

campaigns/YYYY-MM/campaign-name/

Each campaign folder must include:
- email-a-direct-promo.html
- email-b-educational.html
- email-c-urgency.html
- campaign-brief.md
- plain-text-versions.md
- qa-checklist.md

## Required Inputs
Before building any campaign, verify the following inputs are present. If any are missing, stop and ask — do not proceed with placeholders or assumptions:
- Hero image URL (required — do not reuse a previous campaign's image)
- Promo code
- Discount amount
- Expiration date
- Campaign slug
- Fine print

## HTML Rules
- Output standalone HTML files.
- Use email-safe HTML.
- Use inline CSS where possible.
- Do not use JavaScript.
- Max email width should be 600px.
- Include mobile responsive styling.
- All images must have alt text.
- All CTA links must include UTM parameters.
- Include Customer.io personalization:
  {{customer.first_name | default: 'Friend'}}
- Include unsubscribe link:
  {% unsubscribe_url %}

## UTM Rules
Every CTA must include:
- utm_source=email
- utm_medium=crm
- utm_campaign=[campaign_slug]
- utm_content=[variant_or_cta_position]

Example:
https://nubrakes.com/?utm_source=email&utm_medium=crm&utm_campaign=april_2026_brake_savings&utm_content=email_a_cta_primary

## Copy Rules
- Keep tone clear, helpful, and direct.
- Do not invent discounts.
- Do not invent testimonials.
- Do not invent unavailable services.
- Fine print must match the approved offer.
- If an offer is missing, create a draft campaign brief and mark the offer as REQUIRED INPUT.

## QA Rules
Before finalizing, verify:
- No mismatched month names.
- No old UTM campaign names.
- No placeholder text remains.
- Every CTA has UTM tracking.
- Unsubscribe link exists.
- Fine print matches the offer.
- Subject line and preview text are included.