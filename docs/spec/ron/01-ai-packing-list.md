# AI: Smart packing list by destination, days and weather

*Owner: Ron Hefetz · Domain: Packing & Sharing · Jira: SCRUM-26*

> Where each part goes in the Moodle template, for the merge on 27.12:
>
> | Part of this file | Template section |
> |---|---|
> | Purpose, User flow, Functional requirements | 3. Functional Description / Requirements |
> | Architecture of this feature, Server modules, Weather, How the looks are built, Cost design, Data source | 4. Architecture and 4.1 Each Module description |
> | Usage scenarios | 6.1 Usage Illustration |
> | Mockups | 6.2 Mockup |
> | Data, Server pipeline, Fallback without AI, Error handling, Privacy and security | 7. Server Side |
> | API | 7.1 API |
> | References | 8. References |

## Purpose

Packing for a trip is a small task that goes wrong in familiar ways: people pack "just in case" and carry half of it back unworn, forget the one item the weather called for, or find out at the destination that nothing they brought goes together.

Lookey already knows what is in the user's closet. The packing list turns that knowledge into a short, practical list for a specific trip. The user enters **where**, **when** and **what they plan to do**, and Lookey:

- checks the weather at the destination for those dates,
- picks the **smallest set of items from the user's own closet** that covers every day,
- shows **a look for every day** built from those items,
- points out what is **missing** from the closet for this trip, and, when a friend has a matching item open for lending, offers to borrow it.

The work is split between two modules. **This feature plans the trip**: the weather, which closet items can come along, the bag limit, the packing list, and borrowing what is missing. **The outfit engine of the recommendations module (Roei) builds the looks**: it gets all the days of the trip in one request and returns a look for every day, with **one AI call** that sends text only. The packing list is the set of items those looks use. Packing, editing and checking items off never call the AI.

## Usage scenarios

**Scenario 1: a weekend in Eilat.** Noa is going to Eilat with friends from Thursday 24 to Saturday 26 December. She taps "New trip", types "Eilat", picks the dates and the activities "Walking" and "Restaurants", and chooses "Backpack". The form already shows the forecast: 22° during the day and 12° in the evening. She taps "Make my packing list". A few seconds later she gets 5 items and a look for each of the 3 days: the navy t-shirt and grey trousers for walking, the polka dot dress with the heart necklace for dinner, and the green sneakers for all three days. The list also says "Evenings drop to 12°, and there is no light jacket in your closet". Under it, Lookey shows that her friend Maya has a denim jacket open for lending, and Noa sends a borrow request from the same screen.

**Scenario 2: a trip that is still far away.** Dan is planning a work trip to Berlin in March, two months ahead. There is no forecast that far ahead, so Lookey uses the average weather of the same dates in the last three years and marks the list "Based on average weather". Dan saves the list. Ten days before the trip, he gets a notification that a real forecast is available. He opens the trip and taps "Refresh with the forecast". This uses one of the trip's 3 new lists: the items he already marked as packed stay in the list, and only the rest is rebuilt with the real forecast.

**Scenario 3: editing and the limits.** Maya gets a list for a beach week in Greece. She removes a shirt she does not like and adds her straw bag from the closet. Neither action calls the AI. The list also says "No swimwear in your closet", and since none of her friends has swimwear open for lending, it stays a reminder. She taps "Make a new list" twice to see other options. Each time the screen shows how many new lists are left for this trip.

## User flow

1. The user opens the **Plan** tab and taps **"New trip"**.
2. The user enters a **destination** (with autocomplete), **dates**, **activities** (chips: Walking, Restaurants, Beach, Work, Sport, Formal event) and a **bag size** (Backpack, Carry-on, Large suitcase).
3. As soon as destination and dates are set, the form shows a **weather preview**: a forecast for every day that is within 16 days from today, and "Average weather" for the days further away (a trip can have both). No AI call is made.
4. The user taps **"Make my packing list"**. The server filters the closet and sends **one** request, with all the days, to the outfit engine. The engine returns a look for every day, and the server turns the items of all the looks into the packing list.
5. The app shows the **packing list**: a summary (items, looks, weather), the items to pack with a checkbox each, the **missing items** with friend suggestions, and a **look for every day**.
6. The user edits freely: marks items as packed, removes items, adds items from the closet, or swaps an item inside a day's look. **None of these calls the AI.**
7. If the user wants a different list, **"Make a new list"** sends one more request to the engine, up to **3 times per trip**. Items the user marked as packed or added by hand are kept.
8. The list is saved automatically and stays in the Plan tab until after the trip.

## Functional requirements

| ID | Requirement |
|---|---|
| P-1 | The user can create a trip with a destination (city or place), a start and end date (1 to 14 days), one or more activities, and a bag size. |
| P-2 | The destination is resolved to coordinates with an autocomplete list, so the weather is looked up for the right place. |
| P-3 | The system shows the weather for the trip dates before any AI call: for each day of the trip, a forecast when the day is within 16 days from today, otherwise the average of the same date in the previous 3 years, clearly labeled as an average. A trip can have both kinds of days. |
| P-4 | The looks of all the days are built together, in one request to the outfit engine of the recommendations module and with one AI call, and the list is returned within 8 seconds in normal conditions. The number of days does not change the number of calls. |
| P-5 | Every item in the list and in the looks is an item from the user's own closet. Any ID in the answer that was not sent to the engine is dropped. |
| P-6 | The list is as small as possible: the number of items never exceeds the bag size limit (Backpack 8, Carry-on 14, Large suitcase 22), and items are chosen so they combine into different looks. The same item can appear on several days. |
| P-7 | The list includes one look for every day of the trip. Every look is complete: a top and a bottom, or a dress or a jumpsuit, plus shoes, with a warm layer on a cold day and an outer layer for rain on a rainy day when the closet has one (otherwise it is listed as missing, see P-8). These are the same rules the recommendations module checks for every outfit. The packing list is exactly the items the looks use, plus the items the user keeps (P-11). |
| P-8 | The system lists what is missing for the trip (for example swimwear for a beach trip, or a warm layer for cold evenings) as a category and a reason. It never invents an item that is not in the closet. |
| P-9 | For each missing entry, the system shows up to 2 matching items that friends have opened for lending, with a "Request to borrow" button. This search does not call the AI. |
| P-10 | The user can mark items as packed, remove items, add items from the closet and swap items in a look. None of these actions calls the AI. |
| P-11 | The user can make a new list up to 3 times per trip. Each new list is one request to the engine, and items marked as packed or added by hand are kept. |
| P-12 | If some days of the trip used average weather and they come within 16 days, the user is notified that a forecast is available and can refresh the list (notification delivery is specified in SCRUM-27). A refresh is a new list (P-11): it uses one of the 3, with the same kept items. If no new lists are left, the trip shows the new forecast and the user can edit the list by hand. |
| P-13 | If the AI model is unavailable, fails or does not answer in time, the engine still returns looks built by fixed rules, and the list is labeled as a basic list. |
| P-14 | If the closet has too few items to build complete looks for the trip, the system says so, shows what it could build and lists the missing categories. |
| P-15 | If the weather service does not answer, the trip still gets weather for every day, and the user is told. A day in the forecast range that cannot get a forecast uses the 3-year average. A day that cannot get the average either uses the usual weather for the season at that place, from a built-in table (see "When the weather service does not answer"). Every such day is labeled. |
| P-16 | If the destination search does not answer, the user is told and can choose a country from a built-in list instead. The trip then uses the coordinates of that country's capital. |
| P-17 | If a list was built with season weather and the weather service answers again before the trip, the user is notified and can refresh the list. The refresh is a new list (P-11). |

## Data

### What the feature reads

The feature reads the user's items in the shared `ClothingItem` schema (docs/task-split.md) and **does not change it**. It uses the fields that are already stored: `id`, `name`, `category`, `colors`, `pattern`, `material`, `weather`, `formality` and `tags`, and `deletedAt` to leave out archived items. The engine also reads the item's `bodyPlaces`. Images are never sent to the AI. The feature does not read the collections of the recommendations module (such as `tasteProfiles`): the engine uses them on its own side.

During development, the feature works against the team's shared mock data file (about 30 items) and a fixed test user, as agreed in the task split.

### What the feature stores: the `packingLists` collection

Packing lists are stored in a collection of their own, so no other domain depends on them.

| Field | Type | Notes |
|---|---|---|
| `id` | ObjectId | |
| `userId` | ObjectId | from the logged-in user |
| `destination` | object | `{ name, country, lat, lon }` from the geocoding service, or the capital of a country from the built-in list when the search does not answer (P-16) |
| `startDate`, `endDate` | Date | 1 to 14 days |
| `activities` | enum[] | `walking`, `restaurants`, `beach`, `work`, `sport`, `formal-event` |
| `bagSize` | enum | `backpack`, `carry-on`, `large` |
| `weather` | object | `{ days: [{ date, source, minC, maxC, rainMm, rainChance, tags }], tripTags }`. `source` is `forecast`, `average` or `season` for each day. `rainChance` (percent) exists only for forecast days. A `season` day has tags only, with no temperatures or rain amount. |
| `items` | array | `[{ itemId, reason, packed, addedByUser }]` |
| `looks` | array | `[{ day, date, itemIds, note }]` |
| `missing` | array | `[{ category, label, reason, borrowRequestId? }]`. `borrowRequestId` links an entry to the borrow request that answers it (SCRUM-27) |
| `summary` | string | one sentence in Hebrew from the engine, shown on top of the list (empty for the basic list) |
| `listSource` | enum | `ai`, or `rules` when the engine answered with `fallback: true` |
| `regenerationsLeft` | number | starts at 3 |
| `createdAt`, `updatedAt` | Date | |

Friend suggestions for missing items are not stored. They are looked up each time the list is opened, because friends can change what they lend.

### Weather tags

The trip weather is turned into the same values the `ClothingItem.weather` field uses, so the closet can be filtered without the AI:

| Tag | Rule for a day |
|---|---|
| `hot` | maximum temperature 27° or more |
| `mild` | maximum temperature between 16° and 26° |
| `cold` | maximum temperature 15° or less, or minimum temperature 12° or less (a cold evening) |
| `rain` | forecast day: rain chance 50% or more, or 2 mm of rain or more. Average day: 2 mm of rain or more on that date in at least one of the 3 previous years |

The historical weather data has rain amounts but no rain chance, so average days use the amount only. A day can have more than one tag (for example `mild` and `cold` for a warm day with a cold evening). `tripTags` is the set of all the tags of all the days. A `season` day takes its tags straight from the season table below.

## Architecture of this feature

![Smart packing list: components and data flow](mockups/architecture-packing-list.png)

## Server modules

The feature lives in the server's **Trips module** (NestJS), owned by the Packing & Sharing domain. It reads closet items directly from the `items` collection. It uses **one** service of another domain: `TripLooksService`, which the recommendations module (Roei) exports, and only through the fixed contract below. It calls no other code of that module and reads none of its collections. Everything about friends and lending comes from the `LendingModule` of the same domain (SCRUM-27), which is the one place that checks what a user may see; the Trips module never reads the sharing collections itself.

| Sub-module | Responsibility |
|---|---|
| `TripsController` | The REST endpoints of the API below. Checks the JWT, takes `userId` from the token and validates request bodies. |
| `TripWeatherService` | Resolves the destination to coordinates, gets the forecast or the average of past years, and turns each day into weather tags. When the weather service does not answer, falls back to the average or to the built-in season table. Has its own weather calls, shared with no other module. |
| `ClosetFilterService` | Reads the user's items from MongoDB and keeps only the ones that fit the trip's weather and activities (the deterministic filter before the AI). |
| `PackingListService` | Builds the request for the outfit engine, calls `TripLooksService.buildTripLooks` once, and turns the looks into the packing list: unites the items, adds the kept items and drops any ID that was not sent. No prompt and no model call. |
| `BorrowSuggestionService` | Asks `LendingModule` (SCRUM-27) for the items that the user's friends have opened for lending, and keeps the ones that match a missing entry. |
| `PackingListsRepository` | Reads and writes the `packingLists` collection. |

The Trips module has no AI settings of its own. The address of the Ollama server and the model name are used only by the engine. Neither the model nor the weather service needs an API key.

**During development** each member works without waiting for the others, as agreed in the task split. Until the engine is ready, `PackingListService` works against a stub of `TripLooksService`: the same contract, with simple looks built by the quantities in "Fallback without AI". The stub is replaced by the real service with no other change in this module.

**In the POC** the feature shows a packing list for a trip, with the forecast and a look for every day. Because the list is built from the looks, the trip part of the outfit engine is needed for the POC too. Friends, lending and notifications come after the POC.

## Weather

Lookey uses **Open-Meteo**, which is free for non-commercial use and needs no API key:

| Need | Open-Meteo API | When |
|---|---|---|
| Destination to coordinates | Geocoding API | When the user types a destination |
| Daily forecast | Forecast API (up to 16 days ahead) | Every trip day that is within 16 days from today |
| Average weather | Historical Weather API | Every trip day that is further away: the same calendar date in each of the last 3 years. Temperatures are averaged, rain is counted as in the table above |

The server decides per day, so a trip that starts in 14 days and ends in 17 gets a forecast for the first days and an average for the last ones. It asks only for the daily values it needs: maximum and minimum temperature and rain amount, plus the rain chance for forecast days. Results are cached per destination and date for 6 hours, so opening the same trip again does not call the weather service again.

### When the weather service does not answer

There are two different cases, and they are handled differently:

- **A day that is too far away for a forecast** (more than 16 days from today) is not a failure. It always uses the 3-year average, as described above.
- **The weather service itself does not answer** (an error, or no answer within the time limit set in `.env`). The trip still gets weather for every day, with this order for each day:

| Day | First choice | If it does not answer | If that does not answer either |
|---|---|---|---|
| Within 16 days | Forecast | 3-year average | Season table |
| More than 16 days away | 3-year average | Season table | |

The forecast and the past-weather data are separate Open-Meteo services, so one can work while the other is down. The client gets the `source` of each day and shows a message (see Error handling). Season results are not cached, so the next request tries the service again.

**The season table.** It is a fixed table inside the server and needs no outside service. The latitude of the destination gives the hemisphere and a climate band, and the date gives the season. South of the equator the seasons are flipped (December is summer).

| Climate band | Latitude (north or south) | Winter (Dec to Feb) | Spring and autumn (Mar to May, Sep to Nov) | Summer (Jun to Aug) |
|---|---|---|---|---|
| Tropical | below 23.5° | `hot` | `hot` | `hot` |
| Warm | 23.5° to 35° | `mild`, `cold` | `mild`, `hot` | `hot` |
| Temperate | 35° to 55° | `cold`, `rain` | `mild`, `cold` | `mild`, `hot` |
| Cold | above 55° | `cold`, `rain` | `cold` | `mild`, `cold` |

For example, Eilat (29.5° north) in December is in the warm band in winter, so it gets `mild` and `cold`. Berlin (52.5° north) in March gets `mild` and `cold`. A season day has no temperatures, so the screen shows "Usual for the season" in place of the numbers.

**When the destination search does not answer.** The new trip form shows a message and a list of countries instead of the search. The list is built into the server, with the coordinates of each country's capital, and is served by `GET /trips/countries` without any outside call. The trip uses the capital's coordinates both for the season table and, when the service works again, for the real weather.

**When the service works again.** For a trip whose days used the season table, the daily job of the notifications module (SCRUM-27) tries the weather again each morning until the trip starts. When it gets real weather, the user gets a notification and can tap "Refresh with the real weather". Like "Refresh with the forecast", this is a new list (P-11) and uses one of the trip's 3.

## How the looks are built

### Who does what

| Step | Who | What |
|---|---|---|
| 1 | Trips module | Gets the destination, dates, activities and bag size, and the weather tags of every day |
| 2 | Trips module | Filters the closet: lent items, weather, activities |
| 3 | Outfit engine (recommendations module) | Builds one look for every day, all in one AI call, and checks them by code |
| 4 | Trips module | Unites the items of the looks into the packing list, shows what is missing and offers friends' items |
| 5 | Trips module | Saves the list. Packed marks, adding, removing and swapping, with no AI |

**Why one request for the whole trip, and not one per day.** A separate request per day would mean up to 14 AI calls for one trip, and each day would be planned without knowing the others, so the user would carry too many items. When all the days are planned together, the same trousers and shoes can serve several days, and the bag limit can be kept.

**Why the outfit engine and not a model call of our own.** The engine already knows how to build a complete outfit from the user's closet: it knows where each item is worn (`bodyPlaces`) and which weather it fits (`weather`), and it has the taste profile, the style guidelines and the checker. Using it means that a look on a trip follows the same rules as a look at home, and that there is one place in Lookey that builds outfits.

### Filter first

Before the request, `ClosetFilterService` removes every item that cannot be used on this trip, with plain database queries:

0. **Availability:** leave out archived items (`deletedAt`), and items that the user has lent to a friend during the trip dates (approved borrow requests, asked from `LendingModule`, SCRUM-27).
1. **Weather:** keep an item only if its `weather` values overlap the trip's weather tags. Accessories and bags with no weather values are kept.
2. **Activities:** keep an item only if its `formality` fits at least one planned activity:

| Activity | Formality kept |
|---|---|
| Walking | `sport`, `casual` |
| Restaurants | `casual`, `smart-casual` |
| Beach | `casual`, plus every item in the category `swimwear` |
| Work | `smart-casual`, `formal` |
| Sport | `sport` |
| Formal event | `formal` |

3. **Size:** if more than 80 items are left, keep the 80 that match the most trip weather tags.

This keeps the request small and means the engine can only choose from items that already fit the trip. The engine then removes items the user has blocked, and orders the rest by the user's taste.

### Contract with the recommendations module

This is the only connection between the two modules. It is a call inside the server, not a REST endpoint, and it is agreed by both owners before development starts.

```ts
buildTripLooks({
  userId,
  days: [{ date, weatherTags, minC?, maxC? }],  // 1 to 14 days, in order
  activities,          // walking, restaurants, beach, work, sport, formal-event
  candidateItemIds,    // the closet after our filter, at most 80
  maxItems,            // 8, 14 or 22, by the bag size
  keepItemIds,         // packed or added by hand; empty for a first list
  previousItemIds      // the items of the previous list; empty for a first list
}) => {
  looks:   [{ date, itemIds, note }],       // one look per day, in the order of the days
  items:   [{ itemId, reason }],            // every item the looks use, with a short reason
  missing: [{ category, label, reason }],
  summary,                                  // one sentence
  fallback                                  // true when the looks were built by rules
}
```

What each side can count on:

- **The weather comes from us.** The engine does not look up a forecast and does not ask the user about the weather. `minC` and `maxC` are missing on a `season` day, which has tags only.
- **The activities come from us,** so there is no message to understand and no AI call for it. Each look fits at least one of the activities.
- **One look per day,** each a complete outfit by the rules in P-7. The same item, and even the same look, may appear on more than one day.
- **The bag limit counts different items** in all the looks together, including the kept items.
- **Kept items stay.** Everything in `keepItemIds` is in `items`, even if it is not in `candidateItemIds` (the user may add an item by hand that our filter left out).
- **`previousItemIds` is a request for variety,** not a rule: the engine prefers other items when it can.
- **`missing` uses the shared category values,** because the friend suggestions search by category.
- **An answer always comes back.** If the AI fails, the looks are built by rules and `fallback` is `true`. If the closet is too small, `looks` holds only the days that could be built, and `missing` says why (P-14).
- **Language.** `note`, `reason`, `label` and `summary` are in Hebrew, the language of the app.

Inside the engine, the model gets each item as one short text line of its stored tags, with no images and no personal details. The model, the prompt and the checker are described in the recommendations section.

### From looks to a packing list

`PackingListService` does the rest with plain code: it drops any ID that was not in the request, unites the items of all the looks (each item once, with its reason), adds the kept items with their packed marks, links the missing entries to friend suggestions and saves the list.

## Server pipeline

```
GET /trips/destinations?q=eil
  1. Geocoding search (Open-Meteo), return up to 5 places
       on error or timeout -> 503; the client shows the country list (GET /trips/countries)

GET /trips/weather?lat=..&lon=..&start=..&end=..
  2. Per day: forecast if the day is within 16 days, otherwise the 3-year average
       forecast service does not answer -> the 3-year average for those days
       past-weather service does not answer -> the season table for those days
  3. Turn each day into weather tags and return them with the source of each day
     (no AI; cached 6 hours, except season days)

POST /trips  { destination, startDate, endDate, activities, bagSize }
  4. Validate the input (dates, 1 to 14 days, known activities, per-user rate limit)
  5. Get the trip weather (step 2-3, from the cache when possible, with the same fallbacks)
  6. Filter the user's closet by weather and activities (ClosetFilterService)
       fewer than 2 complete looks possible -> continue, the result will list the gaps (P-14)
  7. Call the outfit engine once with all the days (TripLooksService.buildTripLooks,
     recommendations module). It makes one AI call and checks the looks by code
       AI fails -> the engine builds the looks by rules and returns fallback = true
  8. Turn the looks into the list (PackingListService):
       drop any item ID that was not in the request
       unite the items of all the looks, each item once, with its reason
       add the kept items; listSource = fallback ? "rules" : "ai"
  9. Save the list (items with their reasons, looks, missing, summary) in packingLists and return it with friend suggestions (BorrowSuggestionService)

PATCH, POST, DELETE /trips/:id/items...
  10. Update the saved list directly in MongoDB (no AI)

POST /trips/:id/regenerate          ("Make a new list" and "Refresh with the forecast")
  11. If regenerationsLeft = 0 -> 429
  12. Steps 5-9 again, keeping packed and user-added items; regenerationsLeft - 1
```

## Fallback without AI

When the AI cannot be used, the engine first tries its fallback model once, and then its `RuleBasedRecommender` builds the looks from the same candidate items, so the user is never left without a list. For a trip it uses these quantities, which this section defines because they set how much the user packs:

| Category | How many |
|---|---|
| Tops | one per day, at most 5; on trips of 4 days or more, each top is planned for two days |
| Bottoms | one per two days, at most 3 |
| Dresses and jumpsuits | instead of a top and a bottom, when the user's closet and activities include them |
| Shoes | one pair, plus a second pair for Sport, Beach or a Formal event |
| Warm layer | one, if any day is tagged `cold` or `rain`; on a trip with a rainy day, one that fits `rain` when the closet has it |

Inside each category, items that fit the most trip weather tags come first. The list is marked "Basic list" (`listSource: "rules"`), and the user can try "Make a new list" again later.

## API

All endpoints require a valid JWT (`Authorization: Bearer <token>`). The server takes `userId` from the token.

| Method | Path | Request | Response | Errors |
|---|---|---|---|---|
| GET | `/trips/destinations` | `?q=` (2 characters or more) | up to 5 places `{ name, country, lat, lon }` | 400 query too short, 503 search unavailable (the client shows the country list) |
| GET | `/trips/countries` | | the built-in list of countries, each with its capital `{ name, country, lat, lon }` | |
| GET | `/trips/weather` | `?lat&lon&start&end` | `{ days: [{ date, source, minC, maxC, rainMm, rainChance, tags }], tripTags }`. `source` is `forecast`, `average` or `season` | 400 invalid dates |
| POST | `/trips` | `{ destination, startDate, endDate, activities, bagSize }` | `201` with the saved `PackingList` and friend suggestions | 400 validation error, 429 rate limit |
| GET | `/trips` | | the user's trips, newest first | |
| GET | `/trips/:id` | | `PackingList` with fresh friend suggestions | 404 |
| PATCH | `/trips/:id/items/:itemId` | `{ packed: boolean }` | the updated `PackingList` | 404 |
| POST | `/trips/:id/items` | `{ itemId }` (an item from the closet) | the updated `PackingList` | 404 item not in closet |
| DELETE | `/trips/:id/items/:itemId` | | the updated `PackingList` (the item is also removed from the looks) | 404 |
| PUT | `/trips/:id/looks/:day` | `{ itemIds }` | the updated `PackingList` | 400 item not in the list |
| POST | `/trips/:id/regenerate` | | the new `PackingList`, with fresh weather. Used by "Make a new list" and by "Refresh with the forecast" | 429 no new lists left |
| DELETE | `/trips/:id` | | `204` | 404 |

The borrow request itself (`POST /borrow-requests`) and the trip notifications are specified in the sharing and notifications section (SCRUM-27).

## Cost design

The packing list follows the team's main cost principle: the AI tags each item once, when it is added, and every later feature reads the stored tags.

- **Text only.** The engine sends the model short lines of stored tags, never images. With up to 80 items, a request is about 2,500 tokens in. The answer grows with the number of days, and will be measured in the POC for 3, 7 and 14 days.
- **One call per list, not per day.** All the days are planned in one AI call. The occasion agent and the weather step of the recommendations module are skipped, and a look that fails a check is fixed by rules and not by another call. Weather, filtering, friend suggestions and every edit run without the AI.
- **One exception.** If the main model fails, the same call is tried once with the fallback model. There is no separate tagging call: `weather` and `bodyPlaces` are filled when the item is added, and a missing body place is set by fixed rules.
- **A hard limit per trip.** One list plus at most 3 new lists (a refresh with the forecast counts as a new list), so a trip builds its list at most 4 times.
- **Why a limit without a quota.** The model runs on the server computer, so there is no quota and no price per call. Each call still takes several seconds of that computer's processor and memory, and while it runs other users wait. The limit keeps one user from loading the server, especially on the demo computer.

## Data source

This feature does not train or fine-tune any model, so it needs no dataset. It uses the outfit engine of the recommendations module (a pretrained open model that runs locally in Ollama), Open-Meteo for weather, and the user's own items. During development it uses the team's shared mock data file.

## Error handling

| Situation | What the user sees |
|---|---|
| Destination not found | "We couldn't find this place. Try a nearby city." |
| End date before start date, or a trip longer than 14 days | Inline message under the dates; no request is sent |
| Destination search does not answer | "We can't search places right now. Choose a country instead." The form shows the country list (P-16). |
| Forecast service does not answer, past-weather service works | "We couldn't get the forecast, so these days use the average weather." Those days are labeled "Average weather". |
| Weather service does not answer at all | "We couldn't get the weather right now, so the list uses the usual weather for this season. We'll let you know when the real weather is available." The days are labeled "Usual for the season", and the list is built as usual (P-15). |
| AI timeout, error, invalid answer, or Ollama not running | The basic list, with the label "Basic list. You can try a smarter list again later." |
| The answer has an item that was not sent to the engine | The item is dropped silently |
| Closet too small for the trip | "Your closet doesn't have enough for every day yet." The looks that could be built are shown, with the missing categories. |
| No new lists left for this trip | "You've used the new lists for this trip. You can still edit this one." |
| Per-user rate limit (10 new trips per hour) | "You've planned a lot of trips. Try again in a few minutes." |

## Privacy and security

- The AI model runs on the server computer, so the trip details and the item lines never leave it, and no data is sent to an outside AI service. The request still holds only the short tag lines, with no names, no photos and no location history.
- Only the destination name and its coordinates are sent to Open-Meteo, with no user details.
- Friend suggestions show only items the friend opened for lending, using the permissions of the sharing feature (SCRUM-27).
- `buildTripLooks` is a call inside the server and not an endpoint, so it cannot be called from outside. It gets the `userId` that the Trips module took from the token.
- Every endpoint requires a valid JWT. The server always sets `userId` from the token, never from the request body, and a user can read and change only their own trips.

## Acceptance tests (examples)

| Input | Expected result |
|---|---|
| Eilat, 3 days within the forecast range, Walking + Restaurants, Backpack, mock closet | at most 8 items, 3 complete looks with shoes, every item ID exists in the test user's closet, every weather day has `source` `forecast` |
| Berlin, 5 days starting in 2 months | every weather day has `source` `average`, the list is labeled "Based on average weather" |
| A trip that starts in 15 days and lasts 4 days | the first days have `source` `forecast` and the last days `average`, and the screen shows both labels |
| An average day where one of the 3 previous years had 5 mm of rain on that date | the day has the `rain` tag |
| Beach activity and no swimwear in the closet | `missing` includes a swimwear entry; no invented item in the list |
| The engine's answer includes an ID that was not in the request | the ID is not in the saved list or looks |
| A 14-day trip | one call to `buildTripLooks`, 14 looks, and no more different items than the bag limit |
| Any saved list | every item in the looks is in `items`, and every item in `items` is in a look or was kept by the user |
| "Make a new list" after an item was added by hand that the filter leaves out | the item is in `keepItemIds` and stays in the new list |
| A cold day and a warm layer in the closet | that day's look includes the warm layer |
| A rainy day and a rain jacket in the closet | that day's look includes the rain jacket |
| Ollama is stopped, or the model does not answer within the time limit | `listSource` is `rules`, every day has a look when the closet allows it |
| Eilat, 3 days within the forecast range; the forecast service is down, the past-weather service works | every day has `source` `average`, the list is built, and the screen shows the forecast message |
| Eilat, 24 to 26 December; both weather services are down | every day has `source` `season` with the tags `mild` and `cold`, the list is built, and the days are labeled "Usual for the season" |
| The destination search is down | `GET /trips/destinations` returns 503, the form shows the country list, and a trip to "Italy" uses the coordinates of Rome |
| A list built with season days, and the weather service answers again before the trip | the user gets one notification; "Refresh with the real weather" rebuilds the list and `regenerationsLeft` goes down by 1 |
| A fourth "Make a new list" for the same trip | 429, the current list stays unchanged |
| "Refresh with the forecast" after 1 new list was used | the list is rebuilt with `source` `forecast` for those days, packed items stay, `regenerationsLeft` goes from 2 to 1 |
| Marking an item as packed, removing an item, adding an item | no call to the engine and no AI call is made (checked in the server log) |
| A friend has a denim jacket open for lending and the list is missing a light jacket | the jacket appears as a suggestion under the missing entry |

## Mockups

The screens follow the team design standards (docs/design-standards.md) and the home screen design. Interactive file: [mockups/packing-list.html](mockups/packing-list.html).

| New trip | Packing list | Looks for every day |
|---|---|---|
| ![New trip](mockups/screen-new-trip.png) | ![Packing list](mockups/screen-packing-list.png) | ![Looks for every day](mockups/screen-trip-looks.png) |

The mockups use the team's five product photos. An item without a real photo (the friend's jacket) is shown with a category icon, the same way the closet shows items that are still missing a photo.

## Open points for the team

- **Activities to formality.** The table above is a first proposal and will be tuned in the POC against the mock data.
- **The season table.** The table above is a first proposal. It does not cover height above sea level (a mountain resort is colder than its latitude suggests), and a country that spans several bands gets the band of its capital when the user picks it from the country list.
- **The contract with the recommendations module.** `buildTripLooks` has to be confirmed with Roei before development starts, together with the one exception it needs to the rule that no module calls the code of another domain.
- **Who writes the trip prompt.** Each member shows and measures an AI feature of their own in the POC. The proposal is that Ron writes and measures the trip part of the engine (its prompt and its trip checks) inside the recommendations module, and Roei owns the engine itself. To be confirmed with Roei and with the supervisor.
- **A long trip in one answer.** Up to 14 looks from up to 80 items is a lot for a small local model. The POC will check the quality and the time for 3, 7 and 14 days against P-4 (8 seconds), and whether the limit of 80 items should be lower.
- **Taste on a trip.** The engine uses the user's taste profile for trip looks. Liking or disliking a look inside a trip, and using the personal temperature for trip days, are not part of the first version.

## References

1. Ollama, "Models library" (open models that run locally). https://ollama.com/library
2. Open-Meteo, "Weather Forecast API" (daily forecast up to 16 days). https://open-meteo.com/en/docs
3. Open-Meteo, "Historical Weather API" (past weather used for the average). https://open-meteo.com/en/docs/historical-weather-api
4. Open-Meteo, "Geocoding API" (destination search). https://open-meteo.com/en/docs/geocoding-api
5. Open-Meteo, "Terms of use" (free for non-commercial use, no API key). https://open-meteo.com/en/terms
6. NestJS, "Validation" (class-validator DTOs). https://docs.nestjs.com/techniques/validation
7. NestJS, "Modules" (a module that exports a service to another module). https://docs.nestjs.com/modules
