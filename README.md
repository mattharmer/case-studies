# Case studies

Public write-ups of sites and apps I have built and shipped. The product source stays in private repositories. I am happy to walk through architecture and demos in an interview.

I use AI-assisted development (Cursor and coding agents) to move faster, and I review the output — code, copy and configuration — before it ships.

**Matt Harmer** · Lake Macquarie, NSW · [LinkedIn](https://www.linkedin.com/in/matt-harmer-me/) · [GitHub](https://github.com/mattharmer)

---

## Cocktail Harvest

**Live site:** [cocktailharvest.com.au](https://cocktailharvest.com.au)

**Problem.** Bars, venues and home bartenders need made-to-order cocktail ingredients and dehydrated garnishes, with a shop they can actually buy from and recipes they can browse.

**What I built.** A live Australian e-commerce site, *Garden-to-Glass Cocktail Ingredients*, with a shop, cocktail pages, stories, accounts and Stripe checkout. The catalogue includes small-batch products such as lemon super juice and dehydrated citrus wheels, sold in packs for venues and home use.

**Stack.** Laravel, Livewire, Tailwind, Stripe, deployed with GitHub Actions / Laravel Forge to production at cocktailharvest.com.au.

**How I work.** I design the product and the operations (recipes, packing, costing, venue use) as well as the code. AI helps with implementation and review; I check the result before it goes live.

---

## Liquid Degree

**Live site:** [liquiddegree.com](https://liquiddegree.com)

**App:** Liquid Degree for Android, in Google Play internal testing (not a public store listing yet).

**Problem.** Bartenders need practical training tools — technique notes, cocktail specs in millilitres, and working calculators — not just a brochure site.

**What I built.** A live Astro site for bartending education, with a tools hub (dilution, ABV in the glass, batching and service maths, all running in the browser), cocktail specs, and knowledge notes. The companion Flutter app is in Google Play internal testing.

**Stack.** Astro and TypeScript for the site, with CI/CD. Flutter, Dart and Firebase for the app, with store builds via Codemagic.

**How I work.** I write the hospitality content from 30 years of venue operations, and I build and review the site and app with AI-assisted development.

---

## Yum Eats

**Status:** Google Play internal testing (not a public store listing yet).

**Problem.** Households need a simple way to plan meals, keep a pantry and follow recipes on a phone, without a bloated consumer app.

**What I built.** A Flutter mobile app with a Firebase backend, now in Google Play internal testing. The app source and the marketing site live in private repositories.

**Stack.** Flutter, Dart, Firebase, GitHub Actions, and Codemagic for signed Android builds. In-app purchases, where used, go through RevenueCat.

**How I work.** I own the product end to end — design, implementation, store testing and review of AI-assisted changes before they are uploaded.

---

## Keptgrid

**Status:** Apple TestFlight and Google Play testing (not a public store listing yet).

**Problem.** Habit tracking is easy to start and hard to keep honest. I wanted a small, focused habit app I could test on real devices.

**What I built.** Keptgrid (the Constancy project), a Flutter habit tracker, now in TestFlight and Google Play testing. The app and its marketing/legal site are in private repositories.

**Stack.** Flutter, Dart and Firebase, with store builds for iOS and Android (TestFlight and Play testing).

**How I work.** Same workflow as the other apps: I implement with AI assistance, review the changes, and only then push builds into testing.
