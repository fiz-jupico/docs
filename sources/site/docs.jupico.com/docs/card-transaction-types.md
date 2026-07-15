# Source: https://docs.jupico.com/docs/card-transaction-types

# 

Overview

Jupico supports a variety of card transaction types through our Transaction API, allowing you to customize your payment processing flow based on your business requirements. This page provides an overview of the different card transaction types available and how they work within Jupico's platform.

---

# 

Credit Card Operation Types

## 

[Authorization](https://docs.jupico.com/reference/ccauth)

An authorization is a process of reserving funds on a customer's card without charging them immediately. This enables you to confirm the transaction at a later time, ensuring the availability of funds before providing the goods or services. Authorizations are typically used in scenarios where the final transaction amount is uncertain or when a delay between the transaction and the delivery of goods or services is expected.

### 

Common use cases

- Hotels and car rentals: These businesses often place a hold on a guest's credit card to cover potential incidental charges, damages, or late fees. The final amount charged may vary depending on the actual expenses incurred during the stay or rental period.
- Gas stations: When a customer pays at the pump, the gas station authorizes a predetermined amount (e.g., $100) to ensure the customer has sufficient funds to cover the fuel purchase. The final amount charged is adjusted based on the actual volume of fuel dispensed.
- Restaurants: When a customer pays with a credit card, the restaurant may authorize the bill's total amount before adding a tip. Once the tip is added, the final transaction amount is captured, including the tip.
- E-commerce with backordered items: An online store may authorize a customer's credit card when the order is placed, but capture the payment only when the items are available and ready to ship. This ensures the customer is not charged for items that are not yet in stock.
- Custom or made-to-order products: Businesses that produce custom or made-to-order items may authorize the payment when the order is placed but capture the payment only when the product is ready to ship. This ensures that the customer is charged only after the item has been produced and is available for delivery.

## 

[Capture](https://docs.jupico.com/reference/cccapture)

A capture is the process of confirming a previously authorized transaction, charging the customer for the reserved amount. **Captures are used in conjunction with authorizations to complete a two-step payment process**. This allows businesses to collect payment once the goods or services have been delivered or the final transaction amount is determined.

## 

[Sale](https://docs.jupico.com/reference/ccsale)

A sale transaction combines both authorization and capture in a single step, charging the customer immediately upon transaction approval. This transaction type is ideal for businesses that provide instant access to goods or services or when the final transaction amount is known at the time of purchase.

[Sale API Reference](https://docs.jupico.com/reference/ccsale-1)

### 

Sale operation types

Jupico allows you to customize your sale information and control your business fees. Below are the requests supported:

- Associate to customer - Associate the sale to a previously registered customer.
 
 - Required additional fields: `description` and `customerId`
- Dynamic Fee - Decide how much to charge for each transaction to your customers.
 
 - Required additional fields: \[object\] `dynamicFee` with \[properties\] `fixed` and `discountRatePerc`

## 

[Void](https://docs.jupico.com/reference/ccvoid)

A void transaction cancels a previously authorized or captured transaction before it is settled. This allows businesses to reverse a transaction in case of an error or a change in the customer's order. Void transactions can only be performed before the transaction has been settled.

## 

[Refund](https://docs.jupico.com/reference/ccrefund)

A refund transaction returns funds to the customer's card for a previously settled transaction. Refunds are typically issued in cases of returns, cancellations, or customer disputes. It is important to note that refunds can only be processed after the original transaction has been settled.

## 

[Rollback](https://docs.jupico.com/reference/ccrollback)

The rollback (or communications/system reversal) is generated when there is a problem delivering the response back to the server side code. It is the transaction requestor’s responsibility to generate a rollback transaction for all transactions that do not receive responses.

Copy Page