# Source: https://docs.jupico.com/docs/invoicing

Invoicing lets a merchant or platform request payment from a customer with structured invoice details rather than a simple checkout or payment link.

Use invoicing when the payment request needs invoice context, tracking, and customer communication.

## 

When to use Invoicing

Use Invoicing for:

- accounts-receivable workflows;
- service billing;
- B2B payment requests;
- itemized charges;
- payments that require invoice numbers or due dates;
- operational teams that need to track sent, paid, overdue, and cancelled invoices.

## 

Typical flow

1. Create an invoice with merchant, customer, amount, description, and invoice details.
2. Send the invoice to the customer or display it from your platform.
3. Customer pays through the hosted invoice payment experience.
4. Jupico records the payment attempt and result.
5. Your platform updates invoice status through webhooks, query APIs, or reporting.

## 

What to configure

An invoice should include:

- merchant or submerchant;
- customer or payer details;
- invoice number or platform reference;
- due date;
- line items or description;
- tax amount, if applicable;
- payment methods;
- metadata for reconciliation.

## 

Status model

Design your platform to handle invoice states such as:

- draft;
- sent;
- viewed;
- payment attempted;
- paid;
- overdue;
- cancelled;
- refunded.

Confirm the exact Jupico status values from the API Reference before publishing status-specific implementation copy.

## 

Invoicing vs Payment Links

Use Payment Links for lightweight payment requests.

Use Invoicing when the request needs invoice identity, due-date behavior, itemization, or accounts-receivable tracking.

 

Copy Page