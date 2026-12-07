---
'@b10cks/mgmt-client': minor
---

Match the Stripe billing API: `Subscription` drops `variant_id`, `product_id` and `billing_portal_url` and gains `billing_interval` and `has_billing_account`; `Invoice` follows Stripe invoices (`number`, nullable `status`, no card or refund fields). New `spaces.openBillingPortal()` returns a short-lived Customer Portal link.
