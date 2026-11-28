# Higher Frequencies Quote Studio

Responsive standalone quote calculator for Higher Frequencies. Open `index.html` locally or publish as a static site (e.g. Cloudflare Pages).

## Included

- Adjustable hours and editable hourly rates for filming, editing, grading, audio, pre-production, travel and revisions.
- Discount percentage, expenses, adjustment, optional GST, live NZD total.
- Customer and project details, scope notes, copyable quote, print/PDF and browser-local draft save/load.
- No build dependencies, credentials or API keys.

## Important

Rates are **illustrative defaults**, not owner-approved pricing. Confirm rates and scope before using with customers. GST should only be selected when registered and applicable. Quotes do not constitute invoices, contracts or payment links. Drafts are saved only to the current browser's localStorage; don't store sensitive client information on shared devices.

## Deployment and future Stripe work

Deploy as a static site first, ideally to a protected staff-only hostname. For Stripe Quotes or Invoices, add a separate authenticated server-side API with verified customer and pricing inputs, approved tax settings, idempotency, authorization and audit records. Never place Stripe secret keys in this HTML, GitHub or browser code. No Stripe API is connected yet.

## Architecture

Keep this tool as a standalone repository initially to avoid modifying the Intelligence Portal or artist website. It can later be embedded or linked from the Higher Frequencies website and exchange approved business records through a secure integration.
