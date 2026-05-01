# QA Checklist — May 2026 Brake Safety Reminder

Campaign slug: may_2026_brake_safety_reminder
Files: email-a-direct-promo.html · email-b-educational.html · email-c-urgency.html

---

## Content Accuracy

- [ ] No "April" copy remains in any email
- [ ] No old promo codes remain (e.g. APRIL20)
- [ ] No old expiration dates remain (e.g. April 30, 04/30/2026)
- [ ] No old UTM campaign slugs remain (e.g. april_2026_promo, march_2026_promo)
- [ ] No placeholder text remains (no {{PLACEHOLDER}}, [placeholder], TODO, [code], [date], [segment])
- [ ] Promo code is MAY20 in all three emails
- [ ] Expiration date is May 31, 2026 in all three emails
- [ ] Fine print matches approved offer exactly: "Code MAY20 valid through 05/31/2026 on eligible brake pad/rotor services. Excludes prior purchases, diagnostics-only visits, and combined promotions. Availability varies by market."

---

## UTM Parameters

- [ ] All CTA links use utm_source=email
- [ ] All CTA links use utm_medium=crm
- [ ] All CTA links use utm_campaign=may_2026_brake_safety_reminder
- [ ] Email A primary CTA uses utm_content=email_a_cta_primary
- [ ] Email A secondary CTA uses utm_content=email_a_cta_secondary
- [ ] Email B primary CTA uses utm_content=email_b_cta_primary
- [ ] Email B secondary CTA uses utm_content=email_b_cta_secondary
- [ ] Email C primary CTA uses utm_content=email_c_cta_primary
- [ ] Email C secondary CTA uses utm_content=email_c_cta_secondary

---

## Customer.io Requirements

- [ ] First-name personalization present in all three emails: {{ customer.first_name | default: 'Friend' }}
- [ ] Unsubscribe link present in all three emails: {% unsubscribe_url %}
- [ ] No JavaScript in any file

---

## Email Structure

- [ ] Subject line and preview text documented in campaign-brief.md for all three variants
- [ ] Hidden preheader div present in all three HTML files
- [ ] NuBrakes logo present with alt text in all three emails
- [ ] Hero image present with alt text in all three emails
- [ ] All images have alt text
- [ ] Max email width is 600px
- [ ] Mobile responsive media query present (max-width:600px)
- [ ] Orange CTA buttons (#ff6600) present in all three emails
- [ ] Black promo bar (#0D0D0D) present in all three emails
- [ ] Social proof section present in all three emails
- [ ] Fine print present in all three emails
- [ ] Footer includes: hello@nubrakes.com, (855) 800-5629, Privacy Policy, Terms of Service, unsubscribe link

---

## Compliance

- [ ] No invented testimonials — only Susan W. and Raj P. from approved base template
- [ ] No invented services beyond approved list
- [ ] No invented discount amounts
- [ ] Fine print matches brand/offers.md verbatim
- [ ] No real API keys or credentials in any file
