HVAC Doctor AI v8.28 — Referral + Screen Isolation

Fix:
- Rebuilt screen navigation so every navigation action hides ALL other <main> screens before opening the selected screen.
- Visual HVAC AI parts such as Capacitor, Contactor and units no longer display Available Leads.
- Available Leads remains in Technician mode only.

New Referral Client feature:
- Customer -> Refer a Client.
- Customer generates a referral code for a referred customer.
- Referral records are stored centrally in Shopify app-reserved metaobjects.
- Technician enters the code inside Technician mode.
- Valid code applies an additional 10% eligible-service referral discount.
- Existing 20% app benefit + referral 10% displays as 30% eligible-service benefit.
- Parts are excluded.
- Referral discount does NOT affect the $29.99 lead-access price.

Existing systems preserved:
- HVAC Health Passport
- Visual HVAC AI
- Competitive Market Estimate
- Central lead marketplace
- max 3 verified purchases per lead
- $29.99 lead access
- Technician gate
- 24-hour fallback
- Shopify Store, AI, reviews, returns and navigation.

Required existing Shopify backend scopes are sufficient:
write_metaobjects, write_metaobject_definitions, read_orders.

v8.30 Service Office + eSignature additions
- Preserves HVAC Doctor AI v8.28 Referral + Screen Isolation base design and assets.
- Adds Customer & Equipment Record with diagnosis and work-performed fields.
- Adds Estimate creation with service lines, tax, discounts, approval and electronic signature.
- Adds Invoice creation with service lines, tax, discounts and electronic signature.
- Approved signed estimate can be converted into an invoice.
- Signature stores signer name, date/time, consent, signature image and document snapshot locally for prototype testing.
- Commercial production should move records/signatures to a secure backend with authentication, immutable document versions, audit trail and appropriate e-sign compliance review.
