# Nutrition

A personal nutrition tracker that goes beyond calories: 150+ nutrients and compounds, sun exposure, grounding, water, and fasting — plus AI food logging from a photo or a plain-language description of your day.

**Live app:** https://hubuser1206.github.io/nutrition-app/

## Install (iPhone)

1. Open the live app link in Safari.
2. Tap **Share → Add to Home Screen**.
3. Launch it from the home-screen icon. Your data is stored on your device and carries over automatically when the app updates — no account, no re-install.

## Features

- **Full nutrient tracking** — vitamins, minerals, amino acids, fatty acids, and compounds (creatine, CoQ10, glycine, and more), each against daily targets with a 0–10 diet rating.
- **10,500+ food register** — USDA FoodData Central, Open Food Facts, and a built-in database, ranked by closeness to what you typed.
- **AI logging** — snap or pick a photo of a meal, or describe your day in plain words; the AI drafts the entries and you confirm or edit them before anything is logged.
- **Sun, grounding, water, fasting** — one-tap logs alongside food.
- **Your data stays yours** — everything is stored locally on your device, with one-tap Export / Import backup. Food lookups and AI features run through a Supabase backend (Canada region); photos are never stored.

## Tech

- Single-file web app (HTML/CSS/JS) — installable, offline-capable for core logging.
- Supabase (Postgres + Edge Functions) for the food register and AI endpoints.
- AI parsing and photo recognition via Google Gemini.
