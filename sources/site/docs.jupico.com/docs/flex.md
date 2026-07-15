# Source: https://docs.jupico.com/docs/flex

Flex gives your platform more control over branding and merchant experience while still using Jupico-hosted infrastructure. It is the middle path between Rapid and Custom.

In Flex, the merchant still has a relationship with Jupico, but onboarding and Backoffice access can be presented with your platform’s logo, brand colors, and “Powered by Jupico” positioning.

## 

When to use Flex

Use Flex when:

- you want a faster implementation than Custom;
- the merchant experience should look and feel closer to your platform;
- your platform wants to prefill onboarding data or configure onboarding templates;
- Jupico-hosted infrastructure is acceptable, but Jupico-only branding is not;
- merchant Backoffice access may be enabled, optional, or branded.

## 

How Flex works

1. Your platform configures the branded onboarding experience with Jupico.
2. Your platform starts onboarding through Backoffice, invite flows, or API-assisted invite creation.
3. The merchant completes a hosted onboarding flow that carries platform branding.
4. Jupico underwrites the merchant.
5. Your platform tracks status and activates product access when the account is approved.

## 

Platform responsibilities

Flex usually requires more platform coordination than Rapid:

- provide brand assets and approved copy;
- decide what merchant fields can be prefilled;
- configure product, onboarding template, and fee-template defaults;
- decide whether merchants will access Backoffice;
- maintain status and support paths in the platform UI.

## 

User communication

Flex communication is shared. Some communication may come from Jupico, and some may come from the platform depending on how the experience is configured. Document this clearly before launch so support teams know who owns each merchant touchpoint.

## 

Good Flex candidates

Flex is a strong fit for platforms that want payments to feel integrated but do not want to build the full compliance, onboarding, and account-maintenance experience themselves.

---

## 

~How it works~

---

~Launching with Flex is as easy as Rapid and the quickest way to get started while featuring your brand. No code or development is required.~

~Jupico provides a unique custom URL for your users to complete the account setup flow to start accepting payments. Jupico's technology delivers the majority of the user experience and communication while featuring the Platform's branding.~

> ~~URL Example: ~~[~https://onboarding.payfac.io/peak5payments~]()

![](https://files.readme.io/561786c-image.png)

~The platform can invite a user to begin onboarding from our Backoffice, by importing a list, or by API.~

~Once an invite is sent to user you can follow the progress from Sent to Approved from our Backoffice.~

## 

~How to use Rapid onboarding~

---

- ~Login to your Jupico Backoffice.~
- ~Navigate to "Invites".~
- ~Select "+New Invite".~
- ~Complete name, email, and phone number fields for your user.~
- ~Click "Save and Send".~
- ~Your user will receive an email with a unique link to complete the account setup.~
- ~Monitor progress in Jupico Backoffice.~

> 📘
> 
> ### 
> 
> ~Each time an account is submitted, a web-hook will send your platform a POST request with the collected data.~

 

Copy Page