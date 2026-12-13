# buildbase.app cost: Is there a free plan, what do Launch, Grow and Scale charge, and what gets billed on top? (Full plan table)

BuildBase costs **$0 on the Free plan**, which covers 10,000 monthly active users, and **$19, $49 or $99 a month** on Launch, Grow and Scale. Pay yearly and you're charged for ten months instead of twelve: **$190, $490 or $990**. Every paid plan starts with a 7-day trial that doesn't ask for a card, and Free never asks for one either.

The subscription is not the only number that matters. Three usage meters bill past their allowance on paid plans, and the payments your own customers make run through your own Stripe account with a 0% platform fee. Both change what year one actually costs, so they're worth settling before you pick a tier.

## Quick verdict

> **Most readers: Launch, $19/mo or $190/yr.** 25,000 MAU, 1,000 workspaces, 10 GB storage and 3 console seats. It carries a small SaaS past its first paying customers without the jump to $49.
>
> **Still validating the idea: Free, $0.** 10,000 MAU, no card, no trial clock. It stops at the allowance and never produces a bill.
>
> **Past 25,000 MAU, or more than 3 people need console access: Grow, $49/mo.** That buys 100,000 MAU, 25,000 workspaces, 50 GB and 8 seats.

👉 [See all four plans side by side and start on any tier](https://buildbase.app/use-cases/charge-for-your-app?via=cash20)

## All four plans, with the prices as published

The table below is what the pricing page shows, in USD, verified on 31 October 2026.

| Plan | Per month | Per year | Monthly active users | Storage | Start |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | $0 | 10,000 | 1 GB | [Free plan](https://buildbase.app/use-cases/charge-for-your-app?via=cash20) |
| Launch | $19 | $190 | 25,000 | 10 GB | [Launch plan](https://buildbase.app/use-cases/charge-for-your-app?via=cash20) |
| Grow (marked Popular) | $49 | $490 | 100,000 | 50 GB | [Grow plan](https://buildbase.app/use-cases/charge-for-your-app?via=cash20) |
| Scale | $99 | $990 | 500,000 | 200 GB | [Scale plan](https://buildbase.app/use-cases/charge-for-your-app?via=cash20) |

Workspaces and console seats are the two limits people trip over later, so they get their own table.

| Plan | Workspaces | Console team members |
| --- | --- | --- |
| Free | 50 | 2 |
| Launch | 1,000 | 3 |
| Grow | 25,000 | 8 |
| Scale | 100,000 | 50 |

Every plan includes the same 6 core modules, with higher limits and more features as you move up. The platform itself carries more modules than those six.

## What you pay on top of the plan fee

Two things sit outside the subscription: Stripe's own processing fees, and usage past an allowance on three specific meters.

### Your customers' payments carry a 0% platform fee

BuildBase does not take a cut of what your app earns. As the pricing page puts it: "Payments land in your own Stripe account, with Stripe Checkout, promotion codes and Stripe Tax." Stripe charges its usual processing fees on those transactions, and BuildBase charges only its plan.

That structure matters for tax too. Your Stripe account is the seller, so the tax registration stays with you and Stripe Tax runs on your side. If you already sell through Stripe, moving billing onto BuildBase doesn't add a second party taking a percentage.

👉 [See how the billing module handles plans, trials and Stripe Checkout](https://buildbase.app/billing?via=cash20)

### The three meters on paid plans

Only these bill past their allowance, and only on Launch, Grow and Scale:

- **Workflow runs:** $0.25 per 1,000 on Launch, $0.15 per 1,000 on Grow, $0.10 per 1,000 on Scale
- **Web analytics events:** $2 per 100,000 events
- **Storage:** $0.10 per GB-month

Usage past an allowance can be reported to Stripe Billing Meters, so it lands on the same invoice rather than a separate bill.

### Everything else is a hard limit

Monthly active users, emails and webhook deliveries are allowances, not meters. Going over does not produce a bill. That line is quoted directly from the pricing page, and it is the difference between a predictable month and a surprise one.

Free goes further: it stops at its allowances and is never billed for overage. If a Free workspace hits 10,000 MAU, features stop rather than charges starting.

## What a year actually costs

The annual discount is simple: twelve months for the price of ten. There are no promo codes to hunt for, and no coupon is published anywhere on the site. This is the discount.

| Plan | 12 months paid monthly | Annual price | Saved |
| --- | --- | --- | --- |
| Launch | $228 | $190 | $38 |
| Grow | $588 | $490 | $98 |
| Scale | $1,188 | $990 | $198 |

The saving works out to roughly two months free on every tier. On Launch that's $38, which is modest, but on Scale it's $198 and worth taking if you already know you're staying.

Nothing on the pricing page marks these as first-year rates. The annual figure is presented as the price, and the monthly figure as the alternative, with no separate renewal price listed. So year two costs the same as year one on the same tier, plus whatever overage you ran up.

👉 [Start a paid plan with the 7-day trial, no card needed](https://buildbase.app/use-cases/charge-for-your-app?via=cash20)

## Which tier fits which situation

The jump from Launch to Grow is $30 a month, and the jump from Grow to Scale is $50. Neither is worth paying early.

**Free fits** a project that hasn't taken a payment yet, or one with a small user base. 10,000 MAU, 50 workspaces and 2 console seats is enough to build and demo. The 7-day trial isn't available here because there's nothing to trial.

**Launch fits** a product with paying customers and a single small team. 25,000 MAU, 1,000 workspaces and 10 GB storage covers a lot of early SaaS. The 3 console seats are the limit to watch, since a developer, a founder and a support person fills it.

**Grow fits** the point where either MAU passes 25,000 or the console needs more than 3 people. 100,000 MAU, 25,000 workspaces, 50 GB and 8 seats. This is also where the workflow-run rate drops from $0.25 to $0.15 per 1,000, so a workflow-heavy product can partly pay for the upgrade through cheaper overage.

**Scale fits** a business running 500,000 MAU with a 50-person console team and 200 GB of storage. At this size the $0.10 per 1,000 workflow rate is the lowest of the four.

**Self-hosting is quoted separately.** The changelog states that self-hosting is priced per installation and arranged by talking to the company. No public figure exists, so budget for a conversation rather than a line item.

## When BuildBase is the wrong purchase

BuildBase's own FAQ gives a clean test for this, and it's worth quoting: "If you sell one plan with no trial, no limits and nothing in your app that changes when someone pays, a payment link may be enough."

That's a real category. A single-price product with no gated features, no credit packs and no seat logic can run on a plain Stripe payment link and skip the subscription layer entirely. The case for BuildBase starts when a payment has to switch something on inside the app: a feature, a seat count, a credit balance, a usage ceiling.

The same logic applies to tiers. If your app has one paid plan and no limits, paying $49 for Grow buys capacity you aren't using.

## How the price compares (information only)

These figures come from BuildBase's own comparison pages, so treat them as the vendor's account of its competitors rather than an independent review.

| Service | What it charges | Note |
| --- | --- | --- |
| Courier | $0.005 per send on its Business tier, billed from the first send | SendGrid or Twilio bills come separately |
| Clerk | Pro at $25/mo, or $20/mo billed annually, includes 50,000 MRU | Past that, $0.02 per MRU to 100,000, then $0.018, $0.015 and $0.012 at higher bands. The free tier covers 50,000 MRU with no overage, then moves you to Pro |
| FusionAuth | Free to self-host with no user cap | Runs on a proprietary customer licence agreement. Paid tiers start at $162/mo |

The pattern: per-send and per-MRU pricing scales with volume, while BuildBase charges a flat plan fee and meters only workflow runs, analytics events and storage. Which is cheaper depends entirely on which number grows fastest in your app.

## FAQ

**Does the Free plan need a card?** No. Free is $0, needs no card and has no trial period, because there's nothing to convert.

**What happens when the 7-day trial ends?** A notice goes out before it ends, and the trial becomes a plan without a second checkout. That's the documented flow: notice, then conversion.

**Will overage charge me without warning?** Only the three meters on paid plans bill past their allowance. Users, emails and webhook deliveries are hard limits, and Free is never billed for overage at all.

**Can I pay yearly later?** Yes. The annual price is ten months' worth on every paid tier, and it's the only discount published.

**What's the refund policy?** No public refund or cancellation terms appear in the pricing page or FAQ. Ask the company directly before you order if that matters to you.

## Before you order

Two checks decide the tier faster than any feature list.

First, look at your current MAU. If it's under 25,000 and your console team is three people or fewer, Launch at $19 is the ceiling you need. Crossing 25,000 moves you to Grow, and the $30 difference is cheaper than overage on a plan that can't hold the traffic.

Second, check whether you'll actually use the three meters. A product with no workflows, no analytics events and modest storage runs close to the plan price. A workflow-heavy product should price out the per-1,000 rate before choosing between Launch, Grow and Scale.

👉 [Compare the four plans and pick your starting tier](https://buildbase.app/use-cases/charge-for-your-app?via=cash20)
