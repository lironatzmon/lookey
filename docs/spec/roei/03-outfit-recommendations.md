# Outfit recommendations: "Recommend me" screen, weather, likes and AI agents

*Owner: Roei Avisar · Domain: Outfit Recommendations · Jira: SCRUM-7, SCRUM-21, SCRUM-22*

> Where each part goes in the Moodle template, for the merge on 27.12:
>
> | Part of this file | Template section |
> |---|---|
> | Purpose, Functional requirements | 3. Functional Description / Requirements |
> | Architecture of this feature, Server modules, The recommendation steps (LangGraph), Taste learning, Item tags, Data source | 4. Architecture and 4.1 Each Module description |
> | Usage scenarios | 6.1 Usage Illustration |
> | Screen description and mockups | 6.2 Mockup |
> | Server pipeline, Data, Weather integration, Error handling, Privacy and security | 7. Server Side |
> | API | 7.1 API |
> | References | 8. References |
>
> The AI and cost chapter is a separate file: [ai-and-cost.md](ai-and-cost.md). The architecture paragraph for section 4 is in [04-architecture-paragraph.md](04-architecture-paragraph.md).

## Purpose

Choosing what to wear takes time, and most people end up wearing the same few items while the rest of the closet is forgotten. The **"Recommend me"** screen solves this: the user says where they are going, and Lookey suggests **three complete outfits from the user's own closet**, matched to the occasion, the weather at the place and time of the event, and the user's personal taste.

The screen works as a **chat with quick-occasion chips**. The user can tap a chip such as "Work" or "Date", or type freely:

> "חתונה ביום שישי בחיפה"
>
> "ברביקיו עם חברים הערב, משהו נוח"

After the outfits appear, the user can **like or dislike** each one, and can keep chatting to adjust it ("change the shoes", "something less formal"). After a dislike, the app asks in one tap what was wrong. Every like and dislike teaches the system the user's taste, so recommendations improve over time.

## Usage scenarios

**Scenario 1: a regular morning.** Roei is getting ready for the office on a rainy Tuesday in Tel Aviv. He opens "Recommend me" and taps the "Work" chip. The app uses his current location and today's forecast (14°C, rain), and within a few seconds shows three outfits. Each one is a set of item cards (top, bottom, shoes and a jacket) with a short explanation, for example: "Smart-casual for the office. The navy wool sweater and grey trousers keep you warm, and the leather boots are fine in the rain." He likes the first outfit and taps like. The like is saved, and next time navy and grey get a small boost.

**Scenario 2: an event in another city and day.** Maya is invited to a wedding in Haifa on Friday evening. She types "חתונה ביום שישי בערב בחיפה". The system understands the occasion (wedding, formal), the city (Haifa) and the date (next Friday), gets the Friday evening forecast for Haifa (19°C, windy, no rain) and suggests three formal outfits that include a light layer. The forecast for the event is shown at the top of the answer, so Maya can see why a jacket was added.

**Scenario 3: adjusting and disliking.** Dan asks for an outfit for a date. He likes the second suggestion but not the white sneakers, so he writes "same outfit, but with darker shoes". The system replaces only the shoes and keeps the rest. On the third outfit, which has a floral shirt and leather trousers, he taps dislike. The app asks "What didn't you like?" and shows a button for each item, plus "The colors together", "Not right for the occasion" and "Just not today". He taps the floral shirt. From now on that shirt is ranked lower for him, the leather trousers are not affected, and this exact combination is not suggested again.

**Scenario 4: a small closet.** Noa has just started and has only 6 items, with no formal shoes. She asks for a formal event. The app still suggests the best outfits it can and says: "You don't have formal shoes in your closet yet. The black ankle boots are the closest match."

## User flow

1. The user opens **"Recommend me"** from the bottom bar.
2. The screen shows a chat with a welcome message and **quick-occasion chips**: Work, Casual, Date, Party, Wedding / Event, Sport, Trip day. Tapping a chip writes it into the message box, so a chip is just a shortcut for typing.
3. By default the request uses the **current location** (or the user's profile `city` from onboarding if location permission is denied) and **today**. The user can name another city and day in the message ("in Haifa on Friday"), or tap the location / date line above the box to change them. If the message does not say where, when or what for, the app uses the current location, today and an everyday (casual) occasion, and shows what it understood in the weather tag, which the user can tap to correct. If the message says the weather itself ("2 degrees outside", "when it's raining"), that wins over the forecast. Only if nothing can be understood, the chat shows the quick-occasion chips again.
4. The user sends the message. The server runs the recommendation graph (see "The recommendation steps" below) and returns **three outfits** and the forecast that was used.
5. Each outfit appears as a card with the item images, a one-to-two sentence explanation, and like and dislike buttons.
6. After a dislike, a small sheet asks **"What didn't you like?"** with one button per item in the outfit and five more: "The colors together", "Not right for the occasion", "I'd be too warm in it", "I'd be too cold in it" and "Just not today". The user taps one answer or closes the sheet.
7. The user can **continue the chat** to change an outfit. The answer replaces the outfits in place.
8. Likes, dislikes and the request are saved in the user's own collections and update the taste profile.
9. If the forecast cannot be loaded, the app asks **"We couldn't check the weather. What's it like outside?"** with five buttons: Hot, Mild, Cold, Rainy and "I don't know". After "I don't know", or if the user does not answer, the app guesses the weather from the season of the date (see "Season guess").

## Functional requirements

| ID | Requirement |
|---|---|
| R-1 | The user can request outfit recommendations by free text in Hebrew (2 to 300 characters) or by tapping a quick-occasion chip. |
| R-2 | The system returns **three different outfits** per request. Each outfit uses only items from the user's closet and includes at least a top and bottom (or a dress) and shoes. When the forecast is cold, the outfit has a **warm layer** (a sweater, a hoodie or a coat; the stylist chooses which), and when it is rainy, a rain-proof outer layer. Every item has a **body place** (see "Item tags"), and an outfit has **at most one item in each body place**, so it never has two hats, a scarf with a neck warmer, or two pairs of trousers. Jewelry is the exception: several pieces are allowed, but no rings with gloves. Layers and accessories are chosen by the stylist by the weather and the occasion, with no fixed count. |
| R-3 | Each outfit comes with a short explanation (up to 2 sentences) of why it fits the occasion and the weather. |
| R-4 | The system detects the occasion, the required formality, the city and the date from the user's message. If no city or date is given, it uses the current location (or the profile `city`) and today; if no occasion is given, it uses an everyday (casual) occasion. What was understood is shown to the user, who can correct it. If the user states the weather in the message, the stated weather is used: a stated temperature replaces the forecast (no weather call), and stated rain or wind is added to the forecast. |
| R-5 | The system gets the forecast for the chosen city and date (up to 16 days ahead) including the **feels-like temperature** (which includes wind and humidity), wind and rain chance, and maps it to the shared weather values (`hot`, `mild`, `cold`, `rain`) with the same thresholds as the packing list, applied to the feels-like temperature. The forecast used is shown to the user, for example "Feels like 10° · windy". For a date further away, the system asks the user, as in R-12. |
| R-6 | The user can like or dislike each outfit. Tapping the other button changes the vote, and tapping the same button again removes it. After a dislike, the system asks what was wrong (a specific item, the colors together, not right for the occasion, I'd be too warm in it, I'd be too cold in it, or just not today). Answering is optional. |
| R-7 | The system builds a taste profile from the user's votes and uses it in the next recommendations. Disliked exact combinations are never suggested again. "I'd be too warm in it" and "I'd be too cold in it" answers adjust the user's **personal temperature**, so a user who is often cold gets warmer outfits. |
| R-8 | The user can refine a recommendation in the chat ("change the shoes", "less formal"). The system changes only what was asked and keeps the rest of the outfit when possible. |
| R-9 | Recommendations never send images to the AI model, only the stored text tags of the items (see the AI and cost chapter). |
| R-10 | If the closet lacks a needed item (for example formal shoes), the system still returns the best possible outfits and tells the user what is missing. |
| R-11 | If the AI service is unavailable, the system still returns outfits using a rule-based fallback (filter by weather and formality, then pick the items with the best taste scores), marked as a basic recommendation. |
| R-12 | If the forecast cannot be loaded, the system asks the user what the weather is like (hot, mild, cold, rainy or "I don't know"). With "I don't know", or with no answer, the system guesses the weather from the season of the date and tells the user the outfits are based on the season. |
| R-13 | The outfits the user liked are kept as **saved looks**. The user can open them, filter them by occasion and remove one. They also feed the "Saved looks" box on the home screen. |
| R-14 | *(Optional, if time allows)* The user can see a history of all past recommendations. |
| R-15 | Every closet item has three **item tags** used by recommendations: body place, warmth (light, medium, warm) and rain-proof (yes or no). The system creates them once per item, from the item's text tags, and the user can correct them. Items that do not fit the weather are not suggested (for example wool trousers on a 30° day, or shorts on an 8° day). |

## Architecture of this feature

![Outfit recommendations: components and data flow](mockups/architecture-recommendations.png)

The module **reads** clothing items from the shared `items` collection (during development: the shared mock data file of about 30 items) and **writes only to its own collections**. It never changes items and does not depend on other team members' code (see docs/task-split.md).

## Server modules

The feature lives in the server's **Recommendations module** (NestJS):

| Sub-module | Responsibility |
|---|---|
| `RecommendationsController` | The REST endpoints of the API below. Checks the JWT, takes `userId` from the token and validates request bodies. |
| `RecommendationGraph` | The LangGraph.js graph that runs the five steps in order and passes the shared state between them (see below). |
| `GeminiClient` | Makes the model calls with structured output, falls back to Gemma when the quota is used up. Shared by the two AI agents. |
| `WeatherService` | Turns a city name into coordinates, gets the forecast from Open-Meteo (temperature, feels-like temperature, wind and rain), applies the user's personal temperature, maps it to `hot` / `mild` / `cold` / `rain` and caches results for one hour per city and date. |
| `ItemTagService` | Makes sure every item has its item tags (body place, warmth, rain-proof). Items without tags (new items) are tagged in **one short AI call** for all of them, text only, and the tags are saved in `itemTags`. Most requests make no tagging call. Saves the user's corrections. |
| `TasteProfileService` | Updates the user's taste profile after every vote and turns it into a short text summary for the stylist agent. No AI. |
| `RuleBasedRecommender` | The fallback when the AI is unavailable or the stylist fails twice: builds outfits by fixed rules, never at random (see "When the stylist fails" below). |
| `RecommendationsRepository` | Reads `items` and reads and writes `recommendations`, `outfitFeedback`, `tasteProfiles` and `itemTags` in MongoDB. |

## The recommendation steps (LangGraph)

The recommendation is built by a **graph of five small steps**, coordinated with **LangGraph.js** (the JavaScript version of LangGraph, which fits the NestJS server). Each step reads the shared state, does one job and writes its result. **Two of the steps are AI agents** (the occasion agent and the stylist agent). The other three are ordinary code steps that call no AI model, which keeps the flow cheap, fast and easy to test.

### The steps

| # | Step | AI? | What it does |
|---|---|---|---|
| 1 | **Occasion agent** | Yes (short call) | Reads the message and returns structured JSON: occasion, allowed formality values, city, date, any weather the user stated (temperature, rain, wind) and extra constraints. Anything missing is left empty and gets the default (current location, today, casual). When the request is a refinement, it also says which outfit and which part to change. Quick-occasion chips with no extra text skip this call: the chip maps directly to an occasion and formality. |
| 2 | **Weather step** | No | Gets the forecast for the city and date from `WeatherService` and maps it to the shared weather values. If the user stated a temperature, it uses it and makes no weather call; stated rain or wind is added to the forecast. If the forecast cannot be loaded, the graph stops here and the client asks the user (R-12). |
| 3 | **Candidate filter** | No | Selects items whose `weather` and `formality` fit. It skips archived items (`deletedAt` is set), keeps `swimwear` only for beach or pool occasions, removes items that are blocked for the user (see "Taste learning"), removes items whose warmth does not fit (no `warm` items when the weather is `hot`; no `light` tops, bottoms or shoes when it is `cold`), puts rain-proof shoes and outerwear first when it is `rain`, and orders them by taste score, with a small boost (+1) for items the user marked as favorite (`isFavorite`). It sends at most about 40 items onward, in a short text form (id, name, category, body place, warmth, rain-proof, colors, pattern, material, formality, tags). |
| 4 | **Stylist agent** | Yes | Receives the occasion, the weather summary, the candidate items and the taste summary, and returns three outfits as item ids with a short explanation for each, plus anything missing from the closet. |
| 5 | **Checker** | No | Checks every outfit with simple rules: all ids exist in the closet, each outfit has a top and bottom (or a dress) and shoes, a warm layer (`mid-layer` or `outer`) when the weather is `cold`, a rain-proof `outer` layer when it is `rain`, at most one item in each body place (several jewelry pieces, but no rings with gloves), the three outfits are different, no outfit repeats a disliked combination. If a rule fails, the graph goes back to step 4 **once** with the problem described. If it still fails, the invalid outfit is replaced by the rule-based recommender. |

```
 START ─▶ Occasion ─▶ Weather ─▶ Candidate filter ─▶ Stylist ─▶ Checker ─▶ END
                                                        ▲          │
                                                        └─ fail ───┘ (once)
```

A normal request makes **two short AI calls** (one if a chip was tapped), and at most three when the checker asks for a retry.

### Why a checker, and what "fails" means

An AI model can make mistakes even with a good prompt. The checker catches the mistakes that matter, with plain code that is free and always exact. An outfit **fails** when it breaks one of these rules:

| Rule | Example of a failure |
|---|---|
| Every item exists in the user's closet | The stylist "invents" a white shirt the user does not own |
| Top and bottom (or a dress) and shoes | An outfit without shoes |
| A warm layer when `cold`; a rain-proof outer layer when `rain` | Only a T-shirt on a cold day, or no rain jacket on a rainy day |
| At most one item in each body place; no rings with gloves | Two winter hats, a scarf with a neck warmer, two pairs of trousers, or gloves with rings. This rule does not send the outfit back to the stylist: the checker removes the extra item itself, keeping the one with the higher taste score. |
| The three outfits are different | The same outfit twice |
| No blocked combination | An outfit the user already disliked |

### When the stylist fails

If an outfit fails, the stylist gets **one more try** with the problem described (for example "outfit 2 has no shoes"). Only one, because every try takes time and uses quota. If it fails again, the server does **not** pick items at random: `RuleBasedRecommender` fixes the outfit by rules. For each missing part (top, bottom, shoes, warm layer, rain layer) it takes the item that fits the weather and formality, has the highest taste score and is not used in another outfit. The fixed outfit gets a short fixed explanation ("Fits the occasion and the weather").

### Prompt outline: Stylist agent (system instruction)

> You are a personal stylist. Build exactly 3 different outfits for the occasion and weather below, using **only** the items in the list, by their ids. Each outfit must include a top and a bottom, or a dress, and shoes. Add a warm layer (a sweater, a hoodie or a coat) if the weather is cold, and a rain-proof outer layer if it is rainy. Add layers and accessories by the weather and the occasion, as a real person would dress, using this guide for the feels-like temperature: above 24°, a top only; 18° to 24°, a light layer if needed; 12° to 18°, a mid layer (sweater or hoodie); 5° to 12°, a coat and maybe a scarf; below 5°, a coat and maybe a thermal layer, a winter hat and gloves. In strong wind prefer a jacket that blocks wind. This guide is only a general direction, not a rule: choose as a real person would, for example a warm hoodie instead of a coat, or one layer less if the outfit is warm enough. Use at most one item in each body place (shown next to each item); several jewelry pieces are allowed, but no rings with gloves. Follow the style guidelines below as recommendations, not rules. Respect the user's taste summary and the constraints; when the taste summary and a guideline disagree, the taste summary wins. Write a short explanation (up to 2 sentences) for each outfit, in Hebrew. If an important item type is missing from the list, say so in `missing`. Never invent items.

The answer uses the Gemini API's **structured output**, so it always matches the `Outfit[]` schema.

### Style guidelines (draft for team review)

The stylist model already knows general fashion, but a short list of guidelines in the prompt makes its choices more consistent. These are **recommendations for the model, not rules**: the checker does not check them, and the user's own taste (from likes and dislikes) wins when they disagree. The list is a draft that the team will review and complete before the merge.

1. The top (or an accessory) can repeat the color of the shoes, which ties the outfit together. *(team suggestion)*
2. At most 3 main colors per outfit. Neutral colors do not count.
3. Neutral colors (black, white, grey, beige, navy and denim) go with everything.
4. At most one item with a bold pattern; the other items are plain.
5. All items are at a similar formality level (for example, no sports shoes with a suit, unless the occasion is casual).
6. The shoes and the bag are in matching or neutral colors.
7. Jewelry in one metal tone (gold or silver).
8. Darker colors suit evenings and formal events; lighter colors suit the day and summer.

## Taste learning

Taste learning is done **without AI**, by counting the user's votes. A dislike alone does not say *what* was wrong: the shirt, the trousers or the way they look together. That is why the app asks one short question after every dislike, and each answer changes only what it is about.

1. Every like or dislike is stored in `outfitFeedback` with the item ids, the occasion, the weather and, for a dislike, the answer.
2. **A like** gives +1 to every item in the outfit, and +1 to its main attributes (each item's colors, pattern and formality for this occasion).
3. **A dislike** always blocks the **exact combination** (the set of item ids), so it is never suggested again (R-7). Then the answer decides the rest:

| Answer to "What didn't you like?" | What changes | What does not change |
|---|---|---|
| A specific item (the user taps it) | That item gets −1. After 3 such answers it is no longer suggested at all. | The other items in the outfit |
| "The colors together" | The color pair gets −1 (for example navy + black). A pair at −2 or lower is added to the taste summary as "avoid navy with black". | Each color on its own, and the items |
| "Not right for the occasion" | Every item in the outfit gets −1 **for this kind of occasion only**. After 3 such answers an item is no longer suggested for it. | The items' scores for other occasions |
| "I'd be too warm in it" or "I'd be too cold in it" | The user's personal temperature moves by 1° (see "Personal temperature") | The items and colors |
| "Just not today", or no answer | Nothing more | Everything |

4. Before a recommendation, the profile is turned into a short text summary for the stylist agent, for example: *"Likes: navy, grey, white sneakers for casual. Avoids: floral patterns, navy with black."* The candidate filter uses the item scores to order the items and removes blocked items.

The cut of a garment (for example wide or slim trousers) is not a field of the shared `ClothingItem` schema, so it is not learned separately. A user who does not like a cut taps that item.
5. **New users** start from the profile answers chosen during onboarding (owned by the closet domain): `styles` gives +1 to those formality values, `likedColors` +1 and `dislikedColors` −1 to those colors. They use the same values as the item fields, so no mapping is needed. During development the module reads them from the shared mock test user, so it does not depend on the onboarding code.

6. **Refining in the chat does not change any score.** "Change the sneakers" may only mean "not for today", so only the like and dislike buttons and the answer to "What didn't you like?" teach the app. This keeps the rule simple: the user always knows what changes their profile.

This keeps learning instant, free and explainable: the user's votes change the next answer immediately, with no training and no extra AI calls.

### Personal temperature

People feel the same weather differently: one person wears a T-shirt at 20°, another wants a hoodie at 26° with a cool wind. The profile keeps one number, `tempOffset`, which starts at 0. "I'd be too cold in it" adds 1 and "I'd be too warm in it" subtracts 1, between −5 and +5. Before the weather is mapped to labels, the offset is subtracted from the feels-like temperature. For example, after three "I'd be too cold in it" answers, a day that feels like 20° is treated as 17° for this user. The offset is never shown as a number; the weather tag still shows the real forecast.

## Item tags

The layer and accessory choices depend on the garment itself: shorts or jeans, a T-shirt or a wool sweater, sneakers or rain boots. The shared `ClothingItem` has no field for this, so the module keeps three tags per item in its own collection, `itemTags`:

| Tag | Values | Used for |
|---|---|---|
| Body place | `head`, `neck`, `hands`, `base-layer`, `top`, `mid-layer`, `outer`, `legs`, `feet`, `bag`, `jewelry`. A dress or swimwear has both `top` and `legs`. | The checker: at most one item in each place (several `jewelry`, but no rings with gloves). Every outfit needs `top`, `legs` and `feet`. |
| Warmth | `light`, `medium`, `warm` (for example shorts, jeans, wool trousers) | The candidate filter removes items that do not fit the weather |
| Rain-proof | yes or no (for example rain boots, a rain jacket) | The candidate filter puts them first on a rainy day |

- **Created once per item.** Before a recommendation, `ItemTagService` checks which items have no tags yet (new items) and tags all of them in **one short AI call**, using the item's existing text tags only (never the image, R-9). The tags are saved and never asked for again, so most requests make no tagging call.
- **The user can correct them.** Tapping an item photo in an outfit card shows its tags, and the user can change them. A corrected tag is marked `source: user` and is never changed by the AI.
- **Not a change to the shared schema.** The tags live only in the recommendations module, so no other team member has to change anything. If the team decides to add these fields to `ClothingItem` later, the module will read them from there instead.

## Data

The module reads the shared `items` collection (`ClothingItem` schema, docs/task-split.md) and owns four collections of its own. It does not add fields to `ClothingItem`.

**`recommendations`**

| Field | Type | Notes |
|---|---|---|
| `id` | ObjectId | |
| `userId` | ObjectId | from the JWT |
| `request` | object | `{ message, occasion, formality[], city, date, constraints[] }` |
| `weather` | object | `{ label[], tempMin, tempMax, feelsMin, feelsMax, windKmh, rainChance, summary, source }`; `source` is `forecast`, `message` (the user stated a temperature in the message), `user` (the user answered the weather question) or `season` (guessed from the date) |
| `outfits` | object[] | 3 items of `{ itemIds: ObjectId[], explanation: string }` |
| `missing` | string[] | e.g. `["formal shoes"]` |
| `fallback` | boolean | true when the rule-based recommender was used |
| `parentId` | ObjectId \| null | the earlier recommendation, when this one is a refinement |
| `createdAt` | Date | |

**`outfitFeedback`**

| Field | Type | Notes |
|---|---|---|
| `id` | ObjectId | |
| `userId` | ObjectId | |
| `recommendationId` | ObjectId | |
| `outfitIndex` | number | 0 to 2 |
| `itemIds` | ObjectId[] | copied, so the vote stays meaningful if the recommendation is deleted |
| `value` | enum | `like`, `dislike` |
| `reason` | enum \| null | for a dislike: `item`, `colors`, `occasion`, `too-warm`, `too-cold`, `not-today`, or null when the user did not answer |
| `reasonItemId` | ObjectId \| null | the item the user tapped, when `reason` is `item` |
| `occasion` | string | |
| `weatherLabel` | string[] | |
| `createdAt` | Date | |

One vote per user, recommendation and outfit (unique index on `userId + recommendationId + outfitIndex`).

**`tasteProfiles`**

| Field | Type | Notes |
|---|---|---|
| `userId` | ObjectId | unique |
| `itemScores` | object | per item, and per item and occasion, e.g. `{ "i07": 2, "i12": -1, "i12:wedding": -2 }` |
| `attributeScores` | object | from likes, e.g. `{ "color:navy": 4, "pattern:floral": 1, "formality:work:smart-casual": 2 }` |
| `colorPairScores` | object | e.g. `{ "black+navy": -2 }` |
| `blockedItems` | string[] | item ids (or item id and occasion) that are no longer suggested |
| `blockedCombos` | string[] | sorted, joined item ids of disliked outfits |
| `tempOffset` | number | personal temperature, −5 to +5, starts at 0 |
| `summary` | string | the short text sent to the stylist agent |
| `updatedAt` | Date | |

**`itemTags`**

| Field | Type | Notes |
|---|---|---|
| `userId` | ObjectId | |
| `itemId` | ObjectId | unique together with `userId` |
| `places` | string[] | body places, usually one; two for a dress or swimwear |
| `warmth` | enum | `light`, `medium`, `warm` |
| `rainProof` | boolean | |
| `source` | enum | `ai` or `user` (corrected by the user) |
| `updatedAt` | Date | |

## Weather integration

The module calls the weather service itself (docs/task-split.md: each domain makes its own weather call).

- **Service:** Open-Meteo. It is free for non-commercial use, needs no API key, gives an hourly forecast up to 16 days ahead, and has a geocoding API that turns a city name ("Haifa", "חיפה") into coordinates.
- **What is read:** the temperature, the **feels-like temperature** (Open-Meteo's `apparent_temperature`, which includes wind and humidity), the wind speed and the rain chance and amount.
- **Time of day:** the occasion agent may return a part of the day ("evening"). The service then uses the hours of that part of the day, otherwise 08:00 to 20:00.
- **Mapping to the shared values:**

| Condition (for the chosen hours) | Weather label |
|---|---|
| Maximum feels-like temperature 27°C or more | `hot` |
| Maximum feels-like temperature between 16°C and 26°C | `mild` |
| Maximum feels-like temperature 15°C or less, or minimum 12°C or less (a cold evening) | `cold` |
| Rain chance 50% or more, or 2 mm of rain or more | `rain` (added to the temperature label) |

A request can get more than one label, for example `mild` and `cold` for a warm day with a cold evening.

These are the same thresholds as in Ron's packing list section, so `hot`, `mild`, `cold` and `rain` mean the same everywhere in the app. The difference is that this module applies them to the feels-like temperature, after the user's personal temperature (see "Personal temperature"). Wind of 30 km/h or more is passed to the stylist as "windy".

- **Weather the user stated:** if the message states a temperature ("תלביש אותי ל-2 מעלות בחוץ"), it is used instead of the forecast and no weather call is made (`source: message`). If it states only rain or wind ("כשיורד גשם"), the forecast is still used for the temperature, and `rain` (or "windy") is added.

- **Cache:** results are cached for one hour per city and date, so repeated requests do not call the service again.
- **When the forecast fails:** the server answers `needsWeather: true` instead of outfits. The client shows the weather question (Hot, Mild, Cold, Rainy, "I don't know") and sends the same request again with the answer in `weather`. "I don't know" sends `unknown`, and the server then uses the season guess below.
- **Season guess:** when there is no forecast and the user does not know, the weather is guessed from the month of the date, with the same seasons as Rom's wear tracking section, so the app has one definition of the seasons:

| Months | Season | Weather labels used |
|---|---|---|
| June to September | Summer | `hot`, `mild` |
| December to March | Winter | `cold`, `rain` |
| April, May, October, November | Between seasons | `mild` |

For a city in the southern hemisphere (negative latitude, for example Sydney), summer and winter are swapped. The answer then says "Based on the season, because we couldn't check the weather".
- **More than 16 days ahead:** there is no forecast yet, so the app asks the weather question, as when the forecast fails, and uses the season guess after "I don't know".

## Server pipeline

```
POST /recommendations  { message, location?, date?, weather? }
  1. Validate input (length, logged-in user, per-user rate limit)
  2. Load the user's items (mock data during development), item tags and taste profile;
     items with no tags yet are tagged in one short AI call (ItemTagService)
  3. Run the RecommendationGraph:
       Occasion agent (skipped for a plain chip) -> Weather step -> Candidate filter
       -> Stylist agent -> Checker (retry Stylist once on failure)
       if weather is given  -> the Weather step uses it and does not call Open-Meteo
       on weather failure   -> stop and return { needsWeather: true }; nothing is saved
       on AI quota/5xx error -> retry once with the fallback model (Gemma)
       on second failure     -> RuleBasedRecommender, fallback = true
  4. Save the recommendation
  5. Return it with the items' display data (name, imageUrl, category)

POST /recommendations/:id/refine  { message }
  6. Same graph, with the previous outfits in the state.
     The occasion agent extracts what to change; the stylist keeps the rest.
     Saved as a new recommendation with parentId = :id

PUT /recommendations/:id/outfits/:index/feedback  { value, reason?, reasonItemId? }
  7. Upsert the vote, update the taste profile by the rules in "Taste learning",
     return the new vote. The client sends the dislike first and the answer to
     "What didn't you like?" with a second PUT, so a closed sheet still counts.
```

## API

All endpoints require a valid JWT (`Authorization: Bearer <token>`). The server takes `userId` from the token.

The first three endpoints do the real work and are described step by step in "Server pipeline". The others only read, save or delete data, with no AI and no extra logic.

| Method | Path | Request | Response | Errors |
|---|---|---|---|---|
| POST | `/recommendations` | `{ message: string, location?: { lat: number, lon: number } \| { city: string }, date?: "YYYY-MM-DD", weather?: "hot" \| "mild" \| "cold" \| "rain" \| "unknown" }` (`weather` only after the weather question) | `201` `{ recommendation: Recommendation }`, or `200` `{ needsWeather: true }` when the forecast could not be loaded | 400 invalid input, 429 rate limit |
| POST | `/recommendations/:id/refine` | `{ message: string }` | `201` `{ recommendation: Recommendation }` (a new one, with `parentId`) | 400, 404 not found, 429 |
| PUT | `/recommendations/:id/outfits/:index/feedback` | `{ value: "like" \| "dislike", reason?: "item" \| "colors" \| "occasion" \| "too-warm" \| "too-cold" \| "not-today", reasonItemId?: string }` | `{ value, reason }` | 400 (for example `reasonItemId` not in the outfit), 404 |
| DELETE | `/recommendations/:id/outfits/:index/feedback` | | `204` (vote removed) | 404 |
| GET | `/recommendations/liked?occasion=<occasion>` | | `{ outfits: LikedOutfit[] }`: the saved looks, newest first (R-13) | |
| GET | `/recommendations/weather?lat=..&lon=..&date=YYYY-MM-DD` (or `city=`) | | `{ city, date, tempMin, tempMax, feelsMin, feelsMax, windKmh, label[], summary }`, for the weather tag shown before the user sends a message. No AI; uses the same 1 hour cache as the weather step | 503 forecast not available (the screen hides the tag) |
| GET | `/recommendations/item-tags/:itemId` | | `{ places[], warmth, rainProof, source }` | 404 |
| PUT | `/recommendations/item-tags/:itemId` | `{ places?: string[], warmth?: "light" \| "medium" \| "warm", rainProof?: boolean }` | the saved tags, with `source: "user"` (R-15) | 400, 404 |
| GET | `/recommendations?limit=20&before=<date>` | | `{ recommendations: Recommendation[] }` (history, newest first). Optional (R-14) | |

`LikedOutfit` contains the recommendation id, the outfit index, the items (`{ id, name, imageUrl, category }[]`), the occasion, the weather label and the date of the like. Removing a saved look is the same as removing the like (`DELETE .../feedback`).

`Recommendation` contains `id`, `request`, `weather`, `outfits` (each with `items: { id, name, imageUrl, category }[]`, `explanation` and the user's `vote`), `missing`, `fallback` and `createdAt`.

Because the AI may return no usable result, the API never fails only because of the AI: in the worst case it returns a rule-based recommendation with `fallback: true` (R-11).

## Error handling

| Situation | What the user sees |
|---|---|
| Message empty or too long | Inline message under the box; no request is sent |
| AI quota used up or AI error (after fallback model) | Three basic outfits from the rule-based recommender, with the note "Basic suggestion: smart suggestions are back soon" |
| Weather service unavailable | The question "We couldn't check the weather. What's it like outside?" with Hot, Mild, Cold, Rainy and "I don't know". After "I don't know", the outfits are based on the season, with the note "Based on the season, because we couldn't check the weather" |
| City not found | "We couldn't find this city. Try another spelling or choose it from the list." |
| Date more than 16 days ahead | "There's no forecast for this date yet. What do you expect the weather to be?" with the same five buttons |
| Closet missing a needed item | The best possible outfits, and a line such as "You don't have formal shoes yet" |
| Closet nearly empty (fewer than 3 items that fit) | "Add a few more items to get full outfits", with a button to add items |
| Per-user rate limit (30 recommendations per hour) | "That's a lot of outfits. Try again in a few minutes." |

## Privacy and security

- Only the items' short text tags, the occasion and the weather summary are sent to Google. No images, names of other people, email addresses or exact coordinates are sent to the model.
- Exact coordinates are sent only to the weather service, rounded to two decimal places (about 1 km), and are not stored. The recommendation stores the city name only.
- The Gemini key is kept in the server's `.env` file, never sent to the client and never committed to Git.
- The endpoints require a valid JWT, and the server always takes `userId` from the token. A user can read and vote only on their own recommendations.

## Acceptance tests (examples)

| Input | Expected result |
|---|---|
| Chip "Work", Tel Aviv, rainy day | 3 outfits with `smart-casual` or `casual` items, each with a rain-proof outer layer and closed shoes; weather label includes `rain`; no occasion AI call is made |
| "חתונה ביום שישי בחיפה" | occasion `wedding`, formality includes `formal`, city Haifa, date = next Friday; explanations in Hebrew |
| Like outfit 1, then the same request again | items with the liked colors rank higher |
| Like an outfit for work, then open saved looks and filter "Work" | the outfit appears with its occasion and date; removing it also removes the like |
| The stylist returns an outfit with two winter hats, or a scarf and a neck warmer | the checker keeps the one with the higher score; no extra AI call |
| The stylist returns gloves and rings in one outfit | the checker removes the rings |
| "תלביש אותי ל-2 מעלות בחוץ" | no weather call; `weather.source` is `message`; every outfit has a warm layer |
| "אני רוצה לבוש לצאת כשיורד גשם" (no place or time) | current location, today; the label includes `rain` even if the forecast has none |
| A day that feels like 30° | no item with warmth `warm` (for example wool trousers) |
| A day that feels like 8° | no shorts or other `light` bottoms, tops or shoes |
| Tap "I'd be too cold in it" in 3 dislikes, then a day that feels like 20° | the day is treated as 17°; the tag still shows 20° |
| A new item added to the closet, then two requests | the first request makes one tagging call; the second makes none |
| The user changes an item's warmth from `medium` to `warm` | the AI never changes this tag again |
| "Change the sneakers" in the chat | only the shoes change; no score in `tasteProfiles` changes |
| Dislike an outfit and close the question, then the same request again | the exact disliked combination does not appear; no item score changes |
| Dislike an outfit and tap the floral shirt | only the shirt gets −1; the other items keep their scores |
| Tap the same shirt in 3 dislikes | the shirt is no longer suggested |
| Dislike with "The colors together" twice for navy and black | the taste summary includes "avoid navy with black" |
| Refine: "same but darker shoes" | only the shoes change in the chosen outfit |
| Closet with no shoes of formality `formal`, request for a wedding | outfits are returned and `missing` includes formal shoes |
| Gemini and Gemma both fail | 201 with `fallback: true` and 3 valid outfits |
| Weather service down | 200 with `needsWeather: true`; nothing is saved |
| The same request again with `weather: "cold"` | 201; every outfit has a warm layer; `weather.source` is `user` |
| The same request again with `weather: "unknown"`, in December in Tel Aviv | 201; `weather.source` is `season`; labels `cold` and `rain`, so every outfit has a warm layer and a rain-proof outer layer |
| `weather: "unknown"`, in July in Sydney | labels `cold` and `rain` (seasons swapped in the southern hemisphere) |
| A request with "date" 30 days ahead | 200 with `needsWeather: true` |
| An archived item (`deletedAt` set) that fits perfectly | never appears in an outfit |
| Swimwear in the closet, request "work" | no outfit includes swimwear |

## Screen description and mockups

The screen follows the team design standards (docs/design-standards.md): the same colors, line icons and bottom bar as the home screen, and no emoji. It opens from the "Looks" tab in the bottom bar. Interactive file: [mockups/recommend-me.html](mockups/recommend-me.html).

| Start | Three outfits |
|---|---|
| ![Start](mockups/screen-rec-start.png) | ![Three outfits](mockups/screen-rec-results.png) |

| What didn't you like? | Weather question | Saved looks | Item tags |
|---|---|---|---|
| ![What didn't you like?](mockups/screen-rec-dislike.png) | ![Weather question](mockups/screen-rec-weather.png) | ![Saved looks](mockups/screen-rec-saved.png) | ![Item tags](mockups/screen-rec-tags.png) |

- **Start:** the title "Recommend me", a light blue weather tag with the city, day and feels-like temperature, and a "City and date" button to change them. Below the greeting are the quick-occasion chips, and at the bottom the message box. A clock icon at the top opens the history (optional, R-14).
- **Three outfits:** the user's message appears as a dark bubble, then the weather tag for the chosen city and day, with the feels-like temperature and "windy" when there is strong wind. Tapping the tag lets the user correct the place, the day or the weather. The three outfits are cards that swipe sideways, with dots that show which card is open. Each card shows the item photos with their names, a short explanation in Hebrew, and the "Liked it" and "Didn't like it" buttons. Below the cards, "Want to change something?" offers quick refinements, and the message box accepts free text.
- **What didn't you like?:** after "Didn't like it", a sheet slides up from the bottom. It has a photo button for each item in the outfit, and the buttons "The colors together", "Not right for the occasion", "I'd be too warm in it", "I'd be too cold in it" and "Just not today". These are buttons, not free text, so no AI call is needed to understand the answer.
- **Weather question:** when the forecast fails, the chat asks "How is it outside?" with five buttons: Hot, Mild, Cold, Rainy, "I don't know". A small note says that after "I don't know" the app guesses by the season. After that, the weather tag says "Based on the season".
- **Saved looks:** the outfits the user liked, newest first, with occasion chips to filter them (for example "Work", for the looks a user wears again and again). Each card shows the item photos, the occasion and the date. A star button removes the look, which also removes the like. The star is used and not a heart, because in the team design the heart is only for favorite items.
- **Item tags:** tapping an item photo in an outfit card opens a sheet with the item's three tags: body place, warmth (Light, Medium, Warm) and rain-proof (Yes, No). The user taps to correct a tag and saves (R-15).

## Data source

This feature does not train or fine-tune any model, so it needs no dataset. It uses the pretrained Gemini model through its API, the user's own items and votes, and public forecast data from Open-Meteo. During development the module works against the team's shared mock data file (about 30 items) and a fixed test user (docs/task-split.md).

## References

See [04-architecture-paragraph.md](04-architecture-paragraph.md#references-for-section-8).
