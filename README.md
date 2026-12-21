# Aurum Rasoi for Android

The Indian edition of Aurum, a premium personal nutrition app. Enter your body measurements and body-composition data, and Aurum Rasoi calculates your daily targets and plans your day from 83 illustrated Indian meals: North, South, Western, Bengali & Eastern, street food, high-protein desi, and drinks & sweets. It works fully offline. Everything stays on your phone: no accounts, no ads, no tracking.

The full guide, Aurum_Rasoi_Documentation.pdf, comes alongside this project. It covers the screens, formulas, the recommendation engine and the recipe catalogue.

## Highlights

- **Precise targets** from weight, height, age and sex. They get sharper with waist, hip and neck measurements, and with body fat %, muscle mass, visceral fat, measured BMR and body water from a smart scale or DEXA.
  - BMR uses your measured value, or Katch–McArdle, or Mifflin–St Jeor.
  - Macros are set from your lean mass.
  - Safe calorie floors and rules for under-18s are built in.
- **Today:**
  - an animated calorie ring and macro bars;
  - the next meal, with Cook, Swap and I ate this;
  - the day's plan with tick-to-log;
  - a water tracker and personal insights.
- **Recipes:** 83 Indian dishes by region, with search, filters and a vrat (fasting) filter. Every dish has its own illustration: steel thalis with katoris, banana leaves, dosa, idli and paratha.
- **Diets:** vegetarian (default), vegan, eggetarian, pescatarian, non-veg and **Jain**. Jain mode leaves onion, garlic, ginger, potato, carrot and beetroot out of the ingredients, the shopping list and the nutrition.
- **Recipe pages:**
  - portions pre-set to fit your meal target;
  - a macro donut;
  - ingredients that scale for 1, 2 or 4 people;
  - steps and a chef's note.
- **Cook mode:** step by step, with timers. The screen stays on.
- **Quick meal:** pick 5, 10, 15 or 20 minutes, with an optional no-cook filter, or let "Surprise me" choose.
- **Week plan:** swaps, a day or week refresh, and a grocery list sorted by aisle.
- **Body:** 14 metrics with healthy ranges, a body-fat donut, focused advice and trend charts.
- **Themes:** Noir (black and saffron gold) or Ivory (cream). The status bar follows the theme.

## Get an APK with nothing to install (GitHub)

1. Create a free GitHub account and a new **private** repository.
2. Upload everything in this folder, including the hidden `.github` folder. If your upload skips it, create `.github/workflows/build-apk.yml` by hand and paste in its contents.
3. Open the **Actions** tab. The "Build APK" job runs on its own and takes about 5 minutes.
4. Open the finished run and download **Rasoi-apk** under Artifacts. Unzip it to get `app-debug.apk`.
5. Copy it to your phone and open it. Allow installs from that source when Android asks.

## Or with Android Studio

Open this folder with **File > Open** and wait for Gradle to sync. Press **Run** with a phone or emulator connected, or use **Build > Build App Bundle(s) / APK(s) > Build APK(s)**.

## Add recipes and ingredients

Everything is in `app/src/main/assets/www/index.html`.

- **Ingredients** are per 100 g: `I('id', 'Name', kcal, protein, carbs, fat, fibre, 'flags', 'Aisle')`. The flags are: m meat, f fish, e egg, d dairy, g gluten, n tree nuts, p peanut, s soy, h honey, r root vegetable (left out in Jain mode).
- **Recipes** list ingredient grams for the whole recipe. Nutrition, diet type and allergens are worked out automatically. See the documentation for the exact format, including the illustration spec.

## Before publishing on the Play Store

- Change `applicationId` in `app/build.gradle` from `com.yourname.rasoi` to your own. It can't change after the first upload.
- Build a signed release (**Build > Generate Signed App Bundle**) and keep the keystore and passwords safe.
- The store icon is `store/play-store-icon-512.png`.
- In the Data safety form, declare that no data is collected or shared. Health apps also need the Play Console's Health apps declaration. Keep the listing clear that the figures are estimates and not medical advice.
- New personal developer accounts must run a closed test with testers before publishing to everyone.

## Fonts

Fraunces and Inter (SIL Open Font License) are bundled in `assets/www/fonts`.
