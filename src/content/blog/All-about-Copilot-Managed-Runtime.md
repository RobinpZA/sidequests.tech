---
title: "All about Microsoft Copilot Managed Runtime"
description: "What Microsoft Copilot Managed Runtime is, how it is billed and should you be using it?"
pubDate: 2026-11-25
tags: ["Copilot", "Copilot Studio", "Microsoft 365", "Licensing"]
draft: false
---

Microsoft Copilot Managed Runtime has been in preview for a while, but looking at the documentation again, the core docs have dropped the preview label. Some of the ways to build apps are still in preview or Frontier, but the platform itself looks ready to go.
This one seems to have flown under the radar compared to a lot of the other Microsoft releases, but I think it could be a game changer for smaller businesses, if you can crack the billing model.

## What is Microsoft Copilot Managed Runtime?

Microsoft says it "hosts Microsoft 365 line-of-business applications that automatically inherit organizational governance, security, and compliance controls from the moment they're created."

Basically, describe what you want to Copilot and it builds the app in the Microsoft environment that is already governed by your IT policies.

Traditionally, if you wanted to build an app, you would have to stumble around Power Apps, cobble something together and hope it all worked. And maybe it did, until you were asked to add another feature which then broke your flow.
You could hire a software developer, but it's not in the budget.
Alternatively, someone in the business built a tool a decade ago, has since left and no one knows how it works. It runs on a Windows XP PC in the back office and lives on a prayer.

This is meant to solve those problems without requiring a developer and complex setup.
Now you don't need to store code in a GitHub repository, or manage a workflow that deploys your code to something like Azure Web Apps.

It's all built in. Describe your app, Copilot builds it, and the code is still Git version controlled behind the scenes. Every change can be previewed straight away, and when you're happy, you publish it to your users.
Create a proof of concept with sample data, or connect it to your data for a production ready app.

## How does it work?

If you're the end user and IT has given you access, then away you go.

If you are managing the tenant, then there are a few things you need to know first.
I recommend you take a look at the [Admin 101 playbook for Copilot Managed Runtime](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/guidance/admin-playbook/overview?view=o365-worldwide) documentation to get started.

Users by default will get access to a personal environment where they can create and manage their apps. This is useful for testing or running apps that aren't mission critical.

When an app is being used by a wider audience, consider moving to a shared environment instead.

There are several ways you can build in the Managed Runtime as well.
The easiest for most users will be directly in the M365 Copilot app, using Copilot Cowork (if it's been rolled out to you, it's still a Frontier feature).

Apps can also be created in:
- Microsoft Copilot Studio (still in preview)
- Copilot Code
- CLI and SDK (if you're a dev or prefer working in tools like VS Code). This one is off by default, so IT will need to switch it on in the Power Platform admin center.

| Task | Tool | Who uses it | On by default? | Where IT controls it |
| --- | --- | --- | --- | --- |
| Create | Copilot Cowork | Business users who describe an app in chat | Yes | Microsoft 365 admin center |
| Create | Microsoft Copilot Studio | Makers who want more control over build and publish | Yes | Microsoft 365 admin center |
| Create | Copilot Code | Business users and developers using an AI coding agent | Yes | Microsoft 365 admin center |
| Create | CLI and SDK | Developers who prefer a code-first workflow | No | Power Platform admin center |
| Run | Copilot Managed Runtime portal | Anyone opening apps they built or that were shared with them | Yes | Microsoft 365 admin center |
| Govern | Apps section of the Microsoft 365 admin center | Governance, security and billing admins | n/a | Microsoft 365 admin center |

*Source: [Admin 101 playbook for Copilot Managed Runtime](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/guidance/admin-playbook/overview?view=o365-worldwide)*

So fairly straightforward as long as you follow the guidelines.

## How is it billed?

Sounds easy enough, right? Now this is the part to watch out for. As with most of the Copilot products, this is usage based billing, consuming Copilot Credits.

It costs credits to build AND run the apps.

| Activity | What's required |
| --- | --- |
| Build in Cowork | A Microsoft Copilot license, plus credits through your Cowork spending policy |
| Build in Copilot Code | A Microsoft Copilot license, plus credits through a spending policy that includes Copilot Code |
| Build in Copilot Studio | Credits through Copilot Studio billing for the environment |
| Build with the CLI | Nothing, building is free |
| Run an app (however it was built) | A Power Apps Premium license, or credits through a spending policy that includes Copilot Managed Runtime |

*Source: [Manage licensing and Copilot Credits for apps on Copilot Managed Runtime](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/licensing-credits?view=o365-worldwide)*

Watch out for what doesn't cover running an app:
- The Power Apps rights included with Microsoft 365 E3/E5
- A Microsoft 365 Copilot license on its own
- Having the app shared with you. Sharing gives you access, not the credits to run it.

App usage is measured in API calls, at 0.1 credits per call (so 1 credit covers 10 API calls).
Launching an app, calling data through a connector, calling native data sources like Dataverse, and publishing an app all consume API calls.
The sneaky one is launching. Every script, style sheet and image the app loads counts as its own API call, so a single launch can be several calls.

Microsoft does give some example numbers to work from. US$1 buys 100 credits, which is about 1,000 API calls.

| Example | Users | Usage per user | Approximate cost per month |
| --- | --- | --- | --- |
| Personal productivity app | 1 | 3 launches a day, 5 data calls each | US$0.40 to US$0.99 |
| Team tracker | 25 | 2 launches a day, 10 data calls each | US$12.10 to US$22.00 |
| Department request app | 300 | 1 launch a day, 8 data calls each | US$59.40 to US$118.80 |

*The range is between 1 and 10 API calls per launch. Specialised services like Work IQ APIs are billed on top at their own rates.*

So what about Power Apps Premium? If a user has both Premium and a spending policy, Premium is used first and their app usage doesn't consume credits. Microsoft suggests starting with a limit of 100 credits (US$1) per user per month, so unless your users already have Premium for something else, I can't see buying it just for this. There is a catch: usage above the Power Platform request limits for the license gets billed in Copilot Credits anyway, although Microsoft says that's highly unlikely.

Until you build and test your app, those examples are your best guide. Your real costs will depend on how many assets your app loads and how chatty it is with your data.

## Should you use it?

As with anything, you won't know until you try.
Having said that, approach it the same way you would with onboarding any other piece of technology.

- Identify the use case
- Run a pilot
- Weigh the cost benefits
- Ensure you have policies and governance in place
- Train users on how to use it

As I mentioned at the outset, I think this is great for businesses who don't have a large in-house IT team. It could help to consolidate tools in-house without too much IT involvement, as governance and lifecycle management is already built in.
However, you'll need to keep an eye on costs. As more apps are introduced to more people with more integrations, billing will keep increasing.

My advice: start with a US$1 per user spending policy, pilot one app, and check the bill after a month. Then decide.
