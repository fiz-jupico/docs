# Source: https://docs.jupico.com/docs/custom

Custom is the deepest Jupico integration level. It is designed for platforms that want to own the merchant-facing experience and use Jupico as embedded payments infrastructure behind the scenes.

With Custom, the merchant typically completes onboarding inside your platform. Your backend submits the required application, business, owner, and payout information to Jupico through API-driven workflows.

## 

When to use Custom

Use Custom when:

- merchants should stay inside your application during onboarding;
- your platform owns merchant communication and support;
- Jupico Backoffice access should not be exposed to the merchant;
- your product requires a native embedded-payments experience;
- your engineering team can build onboarding forms, validation, status handling, error recovery, and operational tooling.

## 

How Custom works

1. Your platform collects onboarding data in its own UI.
2. Your backend submits the data to Jupico using API onboarding or the Provisioning API.
3. Jupico reviews the application and sub-merchant record.
4. Your platform listens for status changes or queries account state.
5. Your platform enables payment acceptance and payouts when the merchant is approved.

## 

Platform responsibilities

Custom gives the platform the most control, but also the most responsibility. Your platform should own:

- onboarding data collection and validation;
- user consent, required disclosures, and user-agreement presentation according to the approved program setup;
- resubmission flows when information is missing or invalid;
- merchant status displays;
- support tooling for operations teams;
- web-hook handling and status synchronization;
- merchant-facing communications.

## 

Operational considerations

Custom integrations should plan for edge cases early:

- applications with missing beneficial-owner information;
- merchants with multiple business locations or sub-merchants;
- rejected or pending applications;
- payout bank-account changes;
- changes to processing limits or account capabilities;
- merchants that need payments-only or payouts-only functionality.

## 

Related implementation path

Most Custom integrations should start with API Onboarding and then use the Provisioning API guide for the detailed Applicant → Application → Sub-merchant sequence.

---

## 

~How it works~

~With 'Custom', you, as the platform, are in full control of the onboarding experience. Use your own, custom onboarding flow and securely pass Jupico the required fields to create merchant accounts on behalf of your customers.~

![Example of a platform's custom onboarding form](https://files.readme.io/8a33a40-image.png)

---

~Benefits of Custom onboarding:~

- ~User never leaves your Platform~
- ~Full control over the payment experience~
- ~All underwriting/risk handled by Jupico or your Platform~

 

Copy Page