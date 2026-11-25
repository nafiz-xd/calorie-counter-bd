# Calorie Counter BD 🥗

A simple, beautiful calorie tracker for everyday **Bangladeshi food** — bhat, dal, mach, mangsho, ruti, snacks and drinks. Pick a food, choose servings, and see your day against your daily goal.

Open `index.html` in any browser — no build step, no server, no account. Your logs stay on your own device (localStorage).

## Features

- **18 deshi foods with real photos** — search box + category filters (Bhat / Dal & Sabzi / Mach & Mangsho / Ruti / Snacks / Drinks)
- **Tap to add** — choose servings (0.5 steps) in a bottom-sheet picker; entries can be edited or deleted from the log
- **Daily goal** (default 2000 kcal, editable) with an animated progress ring, eaten / remaining / goal stats
- **7-day bar chart** — daily totals vs goal; bars over the goal turn red, today is amber
- **History** — past days are saved automatically; pick any date to view (and edit) that day's log
- **Honest note in the app** — all calorie values are approximate averages, not medical advice

## Food data

Standard published averages per serving, cross-checked against:

- **USDA FoodData Central** (cooked white rice, lentils, eggs, chicken, fish, yogurt, breads)
- **Bangladesh Food Composition Table (FCT)** and commonly published Bangladeshi nutrition values
- Widely used reference figures, e.g. cooked white rice 1 cup ≈ 205 kcal, cooked dal 1 cup ≈ 115 kcal, khichuri 1 cup ≈ 230 kcal, 1 boiled egg ≈ 70 kcal, rui 100 g ≈ 120 kcal, chicken curry 100 g ≈ 165 kcal, roti 1 pc ≈ 70 kcal, paratha 1 pc ≈ 180 kcal, biryani 1 plate ≈ 450 kcal, singara 1 pc ≈ 120 kcal

Real calories vary with recipe, oil, and portion size — the app says so on screen.

## Photos

All photos are real photographs (CC-licensed) from **Wikimedia Commons** and **Openverse** (Flickr CC images), stored locally in `images/` — nothing is hotlinked. A few photos are labelled honestly in the app where the picture is only approximate:

- Dal — lentil curry served over rice
- Khichuri — served with an omelette
- Beef curry — Thai-style beef curry in the photo
- Omelette — served with home fries
- Alu bhorta — plain mashed potato in the photo (close to alu bhorta)
- Singara — potato samosas (same as singara)
- Doi — yogurt bowl with fruit and granola
- Fuchka — a fuchka street stall

## How to use

1. Open `index.html`.
2. Set your daily goal (default 2000 kcal).
3. Search or filter, tap a food, pick servings, tap **Add to log**.
4. Change servings with the − / + buttons or the number box; ✕ removes an entry.
5. Use the date picker to look back at any previous day — logs are saved per day in localStorage (`calbd_` keys).

## Tech

Single `index.html` (all CSS + JS inline) + `images/`. Vanilla JS, no dependencies, works offline once opened.

Built by **Nafiz Bin Azad**.
