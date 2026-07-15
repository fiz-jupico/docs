# Source: https://docs.jupico.com/docs/checkout

Checkout is a Jupico-hosted payment page for collecting payment from a customer. It is designed for platforms and merchants that want a secure hosted payment experience without building a full custom checkout form.

## 

When to use Checkout

Use Checkout when:

- the customer is paying for a specific purchase;
- your platform can redirect to or embed a hosted payment experience;
- you want a faster integration than custom payment forms;
- you want Jupico to handle payment data collection and tokenization;
- you need a mobile-friendly payment page.

## 

Typical Checkout flow

1. Your backend creates a checkout session or hosted payment request.
2. Your frontend redirects the customer to the hosted checkout page or opens it from your product.
3. The customer enters payment details on the hosted page.
4. Jupico processes or tokenizes the payment according to the checkout configuration.
5. The customer returns to your platform.
6. Your backend confirms payment status through webhook events or query APIs.

## 

What to configure

A Checkout implementation typically needs:

- submerchant ID;
- amount and currency;
- customer or order reference;
- allowed payment methods;
- success and cancel return behavior;
- metadata for reconciliation;
- optional branding and descriptor settings, when supported.

## 

Customer experience

The customer should clearly understand:

- who they are paying;
- the amount due;
- what payment methods are available;
- whether payment succeeded, failed, or was cancelled;
- how to return to the platform.

## 

Operational guidance

Do not rely only on the customer returning to your site to mark an order as paid. Use server-side confirmation, query APIs, or webhooks to update payment status.

 

Copy Page