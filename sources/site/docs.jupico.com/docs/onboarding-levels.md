# Source: https://docs.jupico.com/docs/onboarding-levels

Your Jupico integration level determines how the merchant experiences Jupico, who owns the merchant-facing communication, and how much implementation work your platform takes on.

Choose this early. The account type affects onboarding, Backoffice access, support responsibilities, branding, and commercial setup. An account’s type should be treated as a foundational setup decision rather than a setting to change casually later.

## 

Integration level summary

| Integration level | Best for | Merchant-facing experience | Integration effort |
| --- | --- | --- | --- |
| Rapid | Fastest launch and lowest operational lift. | Jupico-branded onboarding and Backoffice. | Low |
| Flex | Platforms that want Jupico-hosted infrastructure with platform branding. | Co-branded or platform-branded experience with “Powered by Jupico” positioning. | Medium |
| Custom | Platforms that want to own the merchant UX and communications. | Merchant stays primarily inside the platform’s product. | High |

## 

[Rapid](https://docs.jupico.com/docs/rapid)

Rapid is the default low-code or no-code integration level. The merchant has a relationship with Jupico, completes a Jupico-hosted onboarding experience, and can access Jupico-branded Backoffice capabilities when enabled.

Use Rapid when speed matters more than custom UX control.

## 

[Flex](https://docs.jupico.com/docs/flex)

Flex is similar to Rapid, but it adds platform branding and configuration options. Merchants can still use Jupico-hosted infrastructure, but the experience can carry the platform’s logo, colors, and “Powered by Jupico” marks.

Use Flex when you want a faster implementation without sending merchants into a fully Jupico-branded experience.

## 

[Custom](https://docs.jupico.com/docs/custom)

Custom is the deepest integration level. Your platform owns the merchant-facing experience, communications, and much of the application flow. Jupico remains the payment infrastructure and underwriting system, but the merchant may have little or no direct interaction with Jupico UI.

Use Custom when payments need to feel native to your product and your engineering team is ready to build the surrounding onboarding, status, support, and operations flows.

## 

Decision checklist

Choose **Rapid** when:

- you want the fastest launch;
- the merchant can interact directly with Jupico-branded pages;
- your platform does not need to own every merchant communication;
- you want minimal engineering work.

Choose **Flex** when:

- you want hosted infrastructure but platform-branded onboarding;
- you want a balance between speed and control;
- your platform may pre-fill or influence parts of onboarding;
- Backoffice access may be enabled with platform branding.

Choose **Custom** when:

- your platform must own the merchant experience end to end;
- you need API-level control over onboarding data submission;
- merchants should not use Jupico Backoffice directly;
- your team can support a larger implementation and operational surface.

## 

Related pages

After choosing an integration level, choose your onboarding setup. The setup determines whether merchants complete onboarding in a hosted flow, a branded hosted flow, or your platform’s own UI backed by APIs.

 

## 

~Supported Business Types~

~Jupico supports multiple different business types including businesses that accept payments and those that only receive payouts (ie. delivery driver payouts, etc). The data we collect during onboarding is dependent on the business type.~

1. ~Individuals & Sole-Proprietors~
2. ~Businesses & Private Corporations~
3. ~Government Entities & Public Corporations~

## 

~Account Activation (Underwriting Process)~

1. ~User (Applicant) submits an application via the Online or Custom Onboarding flows.~
2. ~Jupico instantly starts the underwriting process, which is usually completed in a few hours.~
3. ~Once approved, Jupico will execute a web-hook that will inform your application about the event.~

> ~Jupico web-hooks will send a JSON POST to your application in the following scenarios:~
> 
> 1. ~Each time an account application is submitted~
> 2. ~A account status changes~
> 3. ~An event occurs~

 

Copy Page