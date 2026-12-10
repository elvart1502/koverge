# Koverge

**[Live demo](https://claude.ai/artifact/XvCgr6kpocSgHNXygZkUYY)** | Concept prototype | Product and UX design

> Koverge is a design concept, not a real company or financial product. All stats, testimonials, license details and pricing are sample data.

Koverge is a concept for a car repair coverage and financing company aimed at drivers who get hit with a surprise repair bill they can't absorb.

## Why I built this

I saw how hard surprise car repairs hit the people around me. In Texas, your car is basically your legs. It's how you get to work, drop kids at school and buy groceries. When it breaks, life stops.

A lot of people live paycheck to paycheck, so a surprise repair bill isn't an inconvenience. It can mean missing work, falling behind on rent, or picking which bill to skip. Most of them can't afford the repair when it happens, and the options on offer don't fit their situation.

I watched it happen to a friend of mine. She was a college student paying her own tuition, working a full-time job and going to school full time. When her car started having problems, she couldn't afford to fix it. She went weeks without a car, and it hurt both her classes and her job. Nothing in her life was careless or unplanned. One repair bill she couldn't cover knocked over everything else she was holding up.

That's where Koverge comes in. I wanted to design the product I wished those drivers had: one that is honest about what it covers, explains itself in plain language, and doesn't make a bad week worse.

## The problem

A major repair, such as a transmission or an AC compressor, can cost $1,000 or more. Many drivers have no cushion for that. Extended warranties are often confusing and full of exclusions. Repair loans usually depend on a credit check, which shuts out the people who need help most.

## The idea

Two clear options instead of one confusing product:

- **Koverge Finance** pays the shop directly. The driver repays in 3, 6 or 12 months at one flat rate, with no credit check.
- **Koverge Coverage** is a monthly plan (Basic $19, Standard $29, Complete $49) that covers a share of mechanical and electrical repairs.

The tone and flow take inspiration from Lemonade Insurance: short steps, plain language, and a page that feels more like a conversation than a form.

## Design decisions

- **Engine coverage is limited on purpose.** My first draft covered engines on every plan. That doesn't hold up, because engines are the most expensive repair a car can need. Engine coverage now exists only on the Complete plan and is capped at $1,200 per claim. Basic and Standard exclude it. The page says this plainly so nobody is surprised at claim time.
- **Show what's covered visually.** An interactive car diagram lets visitors tap a part and see whether it's covered, which plans include it, and what the repair usually costs.
- **Short intake, not a long form.** A four-step form starts with a ZIP code, then asks about the car and the situation, then recommends coverage or financing.
- **Show the numbers before commitment.** The financing calculator uses a standard amortization formula at 18.5% APR and shows the monthly payment and total repaid before anyone applies.
- **A chatbot that needs no backend.** I considered a live-support widget and a chatbot that duplicates the intake form. I chose an AI quote assistant instead. It answers coverage questions, estimates repair costs, recommends a plan and calculates payments, all in the browser.

## What's in the prototype

- Landing page with hero, social proof bar, plan cards and FAQ
- Four-step intake form
- Interactive coverage diagram
- Financing calculator with 3, 6 and 12 month terms
- Coverage and financing sign-up flows (simulated)
- Chatbot assistant (rule-based, client-side)

## Run it

It is a single static page. Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

## Stack

Vanilla HTML, CSS and JavaScript, no frameworks. Fonts: DM Sans and Fraunces.

## Notes

- Forms and the chatbot are simulated. Nothing is sent to a server.
- Built with AI assistance (Claude) under my direction. I set the product concept, made the coverage decisions and chose the features.
