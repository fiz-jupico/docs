# Source: https://docs.jupico.com/docs/rapid

Rapid is the standard Jupico account type for platforms that want to launch quickly with minimal engineering work. In a Rapid setup, Jupico hosts the core onboarding experience and can provide Jupico-branded Backoffice access for the merchant.

## 

When to use Rapid

Use Rapid when:

- your main priority is speed to launch;
- your merchants can complete onboarding in a Jupico-hosted experience;
- you do not need to fully control the merchant-facing onboarding UI;
- you want Jupico to handle most user communication and experience details;

## 

How Rapid works

1. Your platform creates or sends an onboarding invite.
2. The merchant opens the hosted onboarding link.
3. The merchant enters business, ownership, processing, and payout information.
4. Jupico reviews the application.
5. When approved, the merchant can process transactions and receive payouts according to its configuration.

## 

Platform responsibilities

With Rapid, your platform should still build or define:

- where the merchant starts onboarding from your product;
- how the merchant returns to your product after onboarding;
- how your product displays onboarding status;
- how your operations team supports merchant questions;
- how approved merchant IDs are mapped to records in your system.

## 

Merchant experience

The merchant should expect a Jupico-hosted onboarding flow and, when enabled, access to Jupico-branded Backoffice tools. The platform can still show onboarding status and payment readiness inside its own application.

## 

Launch checklist

Before launching Rapid onboarding:

- confirm the product and fee template;
- confirm the invite or hosted-link workflow;
- test incomplete, submitted, approved, and rejected application states;
- verify account-status webhooks or status polling;
- confirm who supports merchant questions at each stage;
- document where the merchant should go after approval.

---

## 

~How it works~

---

~Launching with Rapid is easy and the quickest way to get started with Jupico. No code or development is required.~

~Jupico provides a unique URL for your users to complete the account setup flow to start accepting payments. Jupico handles the majority of the user experience and communication.~

> ~URL Example: ~[~https://onboarding.jupico.com/~]()~<your\_platform\_name>~

![](https://files.readme.io/285142b-image.png)

~The platform can invite a user to begin onboarding from our Backoffice, by importing a list, or by API.~

~Once an invite is sent to user you can follow the progress from Sent to Approved from our Backoffice.~

## 

~How to use Rapid Onboarding~

---

1. ~Login to the ~[~Jupico Backoffice~](https://accounts.jupico.com/payments/login)~.~
2. ~In the left-hand navigation menu, select ~`Invites`~ .~
3. ~Select ~`+ New Invite`~.~
4. ~Complete name, email, and phone number fields for your user.~
5. ~Select ~`Save and Send`~.~

~~Your user will receive an email with a unique link to complete the account setup. You can monitor application progress through the Jupico Backoffice using the table on the ~`Invites`~ page. ~~

> 📘
> 
> ### 
> 
> ~Each time an account is submitted, a webhook will send your platform a POST request with the collected data.~

~Note: You also have the ability to generate a custom onboarding link that can be shared outside of the Jupico platform via sms, email, etc. If a custom link is used to invite a merchant, then application status will not be tracked through the Backoffice. Only invites sent using the ~`+ New Invite`~ function will be tracked in the Backoffice.~

Copy Page