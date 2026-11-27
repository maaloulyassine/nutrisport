# NutriSport

*Votre coach nutritionnel pour la performance sportive.*

A nutrition-coaching web app (installable PWA) for athletes: log meals, track calories and macros, plan the week's meals and get advice from an assistant chatbot. French interface, runs entirely in the browser with no backend.

## Features

- **Accounts** — sign up and sign in (stored locally in the browser).
- **Food diary** — log meals by category with calories, proteins, carbs and fats, from a built-in nutrition database.
- **Barcode scanner** — look up packaged foods through the [Open Food Facts](https://world.openfoodfacts.org) API.
- **Food recognition from photos** — on-device image classification with TensorFlow.js (MobileNet).
- **Assistant chatbot** — nutrition advice in French, with an optional connection to an external AI API using the user's own key (OpenAI, Anthropic or Google Gemini).
- **Goals and statistics** — calorie and macro targets, weight tracking, charts with Chart.js, comparisons and achievements.
- **Meal planner and shopping list** — plan meals for the week and generate the list.
- **Reminders** — browser notifications for meals and hydration.
- **Export** — download the food diary and weight history as CSV.
- **Dark mode** and **installable PWA** (manifest, service worker, install button).

## Tech stack

| Area | Technology |
|---|---|
| Frontend | HTML5, CSS3, vanilla JavaScript (ES6+), Bootstrap 5, Font Awesome |
| Charts | Chart.js |
| Machine learning | TensorFlow.js, MobileNet |
| Data | `localStorage`, Open Food Facts API |
| PWA | Web App Manifest, Service Worker |

## Project structure

```
index.html            redirects to html/index.html
html/                 pages: login, signup, dashboard, food diary, meal plan, goals, chatbot, settings
js/                   one module per feature (food-diary, meal-planner, barcode-scanner, ml-recognizer, chatbot, statistics, export…)
css/styles.css
manifest.json
service-worker.js
```

## Run locally

No build step. Serve the folder with any static server, for example:

```bash
npx serve .
# or
python3 -m http.server 8000
```

Then open http://localhost:8000. The camera and barcode scanner need HTTPS or `localhost`.

## Author

**Mohamed Yassine Maaloul** — [GitHub](https://github.com/maaloulyassine) · [LinkedIn](https://www.linkedin.com/in/maaloulyassine)
