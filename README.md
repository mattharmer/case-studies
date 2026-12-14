# Case studies

Public write-ups of sites, apps and workshop builds I have shipped or documented. Product source for the live shops and apps stays in private repositories. I am happy to walk through architecture and demos in an interview.

I use AI-assisted development (Claude and coding agents) to move faster, and I review the output — code, copy and configuration — before it ships.

**Matt Harmer** · Lake Macquarie, NSW · [LinkedIn](https://www.linkedin.com/in/matt-harmer-me/) · [GitHub](https://github.com/mattharmer)

---

## Lakeside Shift Assistant

**Repo:** [github.com/mattharmer/lakeside-shift-assistant](https://github.com/mattharmer/lakeside-shift-assistant)  
**Live app:** [mattharmer.github.io/lakeside-shift-assistant](https://mattharmer.github.io/lakeside-shift-assistant/)

A Claude Project and on-shift web app for a fictional hotel, built as a worked example of how I would work with an owner-led team: capture how the job actually runs, put it in a tool staff can use, and make sure the assistant knows when to stop. A second, lighter pack for a fictional trades business is in the same repository.

---

## BrewCraft

**Repo:** [github.com/mattharmer/brewcraft](https://github.com/mattharmer/brewcraft)

A beer and kombucha brew controller I designed and built myself — PCB in KiCad, soldered by me, with an ESP32 that serves a phone control page over its own Wi-Fi access point.

---

## MAFIL

**Repo:** [github.com/mattharmer/mafil](https://github.com/mattharmer/mafil)

MAFIL (Movement Autonomous Feedback Image Learning), a Raspberry Pi robot-car build with motors, sensors, a camera and on-device object detection, plus a Blender model of the chassis. Mock mode lets you run the stack on a desktop without a Pi; pytest smoke tests run in GitHub Actions. The `docker/` folder packages the voice menu with offline TTS — typed commands in mock, or spoken with a microphone.

---

## Fish Identifier

**Repo:** [github.com/mattharmer/Fish-Identifier-Model](https://github.com/mattharmer/Fish-Identifier-Model)  
**Case study:** [fish-identifier/](fish-identifier/)

A 2020 learning project: a TensorFlow / Keras model that identifies 12 fish species from photographs, using a frozen Inception-ResNet-v2 CNN as a feature extractor and a custom classification head, trained on a 12-class fish image dataset I collected myself (fish_filtered_12.1).

---

## 12 V pack from salvaged 18650 cells

**Repo:** [github.com/mattharmer/18650-car-battery](https://github.com/mattharmer/18650-car-battery)

A 12 V pack built from good 18650 cells taken from old laptops at Netlink Computers, with a lithium-ion safety note in the README.

---

## Garden automation

**Repo:** [github.com/mattharmer/Garden_Automation](https://github.com/mattharmer/Garden_Automation)

An automated watering system: soil moisture, temperature and light sensing, a relay-driven pump, and a small PHP endpoint for the readings.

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

**How I work.** I write the hospitality content from venue operations, and I build and review the site and app with AI-assisted development.

---

## Yum Eats

**Status:** Google Play internal testing (not a public store listing yet).

**Problem.** Households need a simple way to plan meals, keep a pantry and follow recipes on a phone, without a bloated consumer app.

**What I built.** A Flutter mobile app with a Firebase backend, now in Google Play internal testing. The app source and the marketing site live in private repositories.

**Stack.** Flutter, Dart, Firebase, GitHub Actions, and Codemagic for signed Android builds. In-app purchases, where used, go through RevenueCat.

**How I work.** I own the product end to end — design, implementation, store testing and review of AI-assisted changes before they are uploaded.

---

## Keptgrid

**Live site:** [keptgrid.app](https://keptgrid.app)

**Status:** Live on App Store and Play Store.

**Problem.** Habit tracking is easy to start and hard to keep honest. I wanted a small, focused habit app I could test on real devices.

**What I built.** Keptgrid (the Constancy project), a Flutter habit tracker. The app and its marketing/legal site are in private repositories.

**Stack.** Flutter, Dart and Firebase, with store builds for iOS and Android.

**How I work.** Same workflow as the other apps: I implement with AI assistance, review the changes, and only then push builds.
