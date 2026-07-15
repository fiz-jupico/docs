# Source: https://docs.jupico.com/docs/payment-links

Payment Links let a merchant or platform create a payment request and share it with a customer by email, SMS, chat, invoice, social channel, or any other communication flow.

Use Payment Links when the customer does not need to start inside a traditional checkout flow.

## 

When to use Payment Links

Use Payment Links for:

- ad hoc payment requests;
- service invoices without a full invoice workflow;
- deposits or partial payments;
- support-assisted payments;
- merchant-generated payment requests;
- payment collection from email or SMS.

## 

Typical flow

1. Create a payment link through Backoffice or API.
2. Configure amount, merchant, description, expiration, and payment options.
3. Share the link with the customer.
4. The customer opens the hosted payment page and pays.
5. Your platform receives or queries payment status.
6. Your operations team tracks completion, expiration, or failure.

## 

What to configure

A payment link should define:

- merchant or submerchant;
- amount and currency;
- payment description;
- customer reference;
- expiration behavior;
- allowed payment methods;
- metadata for reconciliation;
- return or confirmation messaging.

## 

Backoffice vs API

Use Backoffice when operations teams manually create links.

Use the API when payment-link creation should be embedded into your product, triggered from an order, or automated from another workflow.

## 

Support guidance

Support teams should be able to answer:

- whether the link has been paid;
- whether it expired;
- whether a customer attempted and failed payment;
- which merchant and order the link belongs to;
- whether a refund or new link is needed.

 

Copy Page