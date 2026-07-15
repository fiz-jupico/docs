# Source: https://docs.jupico.com/docs/onboard-accounts

Before a merchant can accept payments or receive payouts through Jupico, the merchant must be created, reviewed, and approved.

Onboarding collects the business, ownership, processing, and payout information Jupico needs to underwrite the merchant and activate the right capabilities.

Jupico supports a range of onboarding models so your platform can decide how much of the experience Jupico hosts and how much your product owns.

## 

Two decisions to make

Merchant onboarding has two related decisions:

| Decision | What it controls | Options |
| --- | --- | --- |
| Integration level | The merchant relationship, branding model, Backoffice access, and communication ownership. | Rapid, Flex, Custom |
| Onboarding setup | Where and how onboarding data is collected and submitted. | Hosted Onboarding, Flex Onboarding, Invites, API Onboarding, Provisioning API |

The integration level defines the business and user-experience model. The onboarding setup defines the implementation path.

## 

Typical onboarding lifecycle

1. **Create or invite the merchant.** Start the application through Backoffice, an invite flow, a hosted onboarding link, or an API call.
2. **Collect business and owner details.** Gather the required information for the selected business type.
3. **Submit for review.** Jupico underwriting reviews the application and sub-merchant record.
4. **Track account approval status.** Your platform monitors account status through Backoffice, API queries, or webhooks.
5. **Activate processing.** Once approved, the merchant can accept payments and/or receive payouts according to its product configuration.

## 

Account types

Jupico account types control how much of the merchant experience is hosted by Jupico versus owned by your platform.

- **Rapid** is the fastest path. The merchant has a direct Jupico-branded experience and can access the Jupico Backoffice.
- **Flex** keeps Jupico in the merchant relationship but adds platform branding and optional platform-controlled steps.
- **Custom** lets the platform own the merchant-facing experience and use APIs to submit onboarding data to Jupico.

Contact [Sales](mailto:sales@jupico.com) to learn more.

## 

Onboarding setups

- **Hosted Onboarding:** send merchants to a Jupico-hosted onboarding flow.
- **Flex Onboarding:** use a hosted flow with platform branding and configurable pre-fill.
- **Invites Onboarding:** use a hosted flow with configurable pre-fill by sending trackable invites via Backoffice or our Invites API.
- **_??API Onboarding: collect onboarding data in your product and submit it to Jupico through APIs.??_**
- **Provisioning API:** use the structured Applicant → Application → Sub-merchant sequence for custom provisioning.

## 

What to build around

Your application should be designed to handle:

- merchants who start onboarding but do not finish;
- applications in review;
- merchants that require additional information;
- approved merchants ready for processing;
- merchants approved for payments, payouts, or both;
- updates to payout bank accounts, business information, and account status.

Use web-hooks and status queries to keep your product aligned with Jupico’s source of truth.

---

## 

Account Types & Abilities Matrix

| | [Rapid](https://docs.jupico.com/docs/onboarding-levels#rapid) | [Flex](https://docs.jupico.com/docs/onboarding-levels#flex) | [Custom](https://docs.jupico.com/docs/onboarding-levels#flex) |
| --- | --- | --- | --- |
| Integration effort | Low | Medium | High |
| Integration method | No code/Low code | Low code or API | API |
| Fraud and dispute liability | User | User | User or Platform |
| Platform can specify payout timing? | Yes | Yes | Yes |
| Onboarding Host | Jupico | Jupico or Platform | Platform |
| Cobranded or Powered by Jupico | Jupico | Cobranded or Powered by Jupico | Powered by Jupico |
| Identity information gathering | Jupico | Jupico or Platform | Platform |
| User can access the Jupico Backoffice? | Yes | Optional | No |
| Communications branding | Jupico | Jupico and/or Platform | Platform |
| User support provided by | Jupico/Platform | Jupico/Platform | Platform |
| Automatic updates for new compliance requirements | Yes | Yes | Yes |
| User Agreement | Jupico | Jupico | Platform |

 

Copy Page