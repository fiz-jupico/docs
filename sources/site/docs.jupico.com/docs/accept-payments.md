# Source: https://docs.jupico.com/docs/accept-payments

Jupico gives platforms several ways to accept payments. The right option depends on how much checkout control your platform needs, how quickly you want to launch, and how much payment UI your team wants to build.

## 

Payment acceptance paths

| Path | Best for | Who hosts the payment experience? |
| --- | --- | --- |
| Hosted Payments | Fast launch, minimal payment UI work, lower PCI burden. | Jupico |
| Tokenization + Custom Payments | Native platform checkout and custom transaction logic. | Platform UI with Jupico tokenization components |
| In-person Payments | Terminal or point-of-sale acceptance. | Terminal / semi-integrated flow |

## 

Hosted payments

Hosted products let Jupico handle most of the payment page, tokenization, and customer-facing collection experience.

Use hosted products when you want a faster launch or when you do not need to fully control the checkout UI.

Hosted products include:

- Checkout
- Payment Links
- Invoicing
- Subscriptions
- Installments

## 

Custom payments

Custom payments let your platform own the payment form and transaction sequence while still using Jupico tokenization to keep sensitive card and bank data out of your environment.

Use custom payments when you need:

- native checkout inside your product;
- authorization followed by later capture;
- dynamic fee logic;
- tax withholding and release;
- customer-specific saved payment methods;
- card, ACH/eCheck, and wallet choices in one platform flow.

## 

Tokenization first

For custom payments, begin with tokenization. The customer enters payment details through a Jupico web component. Jupico returns a token that your backend can use for a sale, authorization, subscription, installment, or saved payment method flow.

## 

Card transaction operations

The Transaction API supports the common card operations your platform needs to build a payment lifecycle:

- **Sale** — authorize and capture immediately.
- **Authorization** — reserve funds for later capture.
- **Capture** — complete a prior authorization.
- **Void** — cancel an unsettled transaction.
- **Refund** — return funds after settlement.
- **Rollback** — reverse when a communication/system issue prevents a reliable response.

## 

How to choose

Choose **hosted payments** when speed and simplicity matter most.

Choose **custom payments** when the payment experience must be native to your platform or when you need precise transaction control.

Choose **in-person payments** when merchants accept payments at a physical location and need terminal-based acceptance connected to Jupico reporting and payout flows.

Jupico makes it easy to integrate credit/debit card & digital wallet payments into your platform or marketplace.

Get started by learning about common use cases, testing API endpoints with our Postman collection, and integrating API calls into your platform codebase.

---

# 

~Core Concepts~

---

~We have several different payment flows.~

- **~Checkout~**~, ~**~Payment Links~**~, ~**~Invoices~**~, ~**~Installments~**~ and ~**~Subscriptions~**~ are end to end-to-end solutions hosted by Jupico which handle card tokenization, payment requests and authentication. Use our hosted products when you want an easy out of the box solution.~
- **~Token Element~**~~ is not a end-to-end solution but is used to tokenize a card for use with our ~**~Transaction API~**~. Use Token Element when you want to to fully customize your own payment form.~~

~All of our payment flows are designed to reduce your PCI Compliance burden by fully removing the credit card number (PAN) from your environment.~

~The diagram below demonstrates the different payment flows.~

![](https://files.readme.io/7087a3b-image.png)

 

Copy Page