# AI: Smart packing list by destination, days and weather

*Owner: Ron Hefetz · Domain: Packing & Sharing · Jira: SCRUM-26*

> Where each part goes in the Moodle template, for the merge on 27.12:
>
> | Part of this file | Template section |
> |---|---|
> | Purpose, User flow, Functional requirements | 3. Functional Description / Requirements |
> | Architecture of this feature, Server modules, Weather, How the AI call works, Cost design, Data source | 4. Architecture and 4.1 Each Module description |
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

The list is built with **one AI call** that sends text only. Packing, editing and checking items off never call the AI.

## Usage scenarios

**Scenario 1: a weekend in Eilat.** Noa is going to Eilat with friends from Thursday 24 to Saturday 26 December. She taps "New trip", types "Eilat", picks the dates and the activities "Walking" and "Restaurants", and chooses "Backpack". The form already shows the forecast: 22° during the day and 12° in the evening. She taps "Make my packing list". A few seconds later she gets 5 items and a look for each of the 3 days: the navy t-shirt and grey trousers for walking, the polka dot dress with the heart necklace for dinner, and the green sneakers for all three days. The list also says "Evenings drop to 12°, and there is no light jacket in your closet". Under it, Lookey shows that her friend Maya has a denim jacket open for lending, and Noa sends a borrow request from the same screen.

**Scenario 2: a trip that is still far away.** Dan is planning a work trip to Berlin in March, two months ahead. There is no forecast that far ahead, so Lookey uses the average weather of the same dates in the last three years and marks the list "Based on average weather". Dan saves the list. Ten days before the trip, he gets a notification that a real forecast is available. He opens the trip and taps "Refresh with the forecast". This uses one of the trip's 3 new lists: the items he already marked as packed stay in the list, and only the rest is rebuilt with the real forecast.

**Scenario 3: editing and the limits.** Maya gets a list for a beach week in Greece. She removes a shirt she does not like and adds her straw bag from the closet. Neither action calls the AI. The list also says "No swimwear in your closet", and since none of her friends has swimwear open for lending, it stays a reminder. She taps "Make a new list" twice to see other options. Each time the screen shows how many new lists are left for this trip.

## User flow

1. The user opens the **Plan** tab and taps **"New trip"**.
2. The user enters a **destination** (with autocomplete), **dates**, **activities** (chips: Walking, Restaurants, Beach, Work, Sport, Formal event) and a **bag size** (Backpack, Carry-on, Large suitcase).
3. As soon as destination and dates are set, the form shows a **weather preview**: a forecast for every day that is within 16 days from today, and "Average weather" for the days further away (a trip can have both). No AI call is made.
4. The user taps **"Make my packing list"**. The server filters the closet, sends **one** request to the AI model and receives the list as structured data.
5. The app shows the **packing list**: a summary (items, looks, weather), the items to pack with a checkbox each, the **missing items** with friend suggestions, and a **look for every day**.
6. The user edits freely: marks items as packed, removes items, adds items from the closet, or swaps an item inside a day's look. **None of these calls the AI.**
7. If the user wants a different list, **"Make a new list"** sends one more AI call, up to **3 times per trip**. Items the user marked as packed or added by hand are kept.
8. The list is saved automatically and stays in the Plan tab until after the trip.

## Functional requirements

| ID | Requirement |
|---|---|
| P-1 | The user can create a trip with a destination (city or place), a start and end date (1 to 14 days), one or more activities, and a bag size. |
| P-2 | The destination is resolved to coordinates with an autocomplete list, so the weather is looked up for the right place. |
| P-3 | The system shows the weather for the trip dates before any AI call: for each day of the trip, a forecast when the day is within 16 days from today, otherwise the average of the same date in the previous 3 years, clearly labeled as an average. A trip can have both kinds of days. |
| P-4 | The system makes exactly one AI call to build the list and returns it within 8 seconds in normal conditions. |
| P-5 | Every item in the list and in the looks is an item from the user's own closet. Any ID the model returns that is not in the filtered closet is dropped. |
| P-6 | The list is as small as possible: the number of items never exceeds the bag size limit (Backpack 8, Carry-on 14, Large suitcase 22), and items are chosen so they combine into different looks. |
| P-7 | The list includes one look for every day of the trip. Every look is complete: a top and a bottom, or a dress, plus shoes, and a warm layer on days the weather is cold or rainy when the closet has one (otherwise it is listed as missing, see P-8). |
| P-8 | The system lists what is missing for the trip (for example swimwear for a beach trip, or a warm layer for cold evenings) as a category and a reason. It never invents an item that is not in the closet. |
| P-9 | For each missing entry, the system shows up to 2 matching items that friends have opened for lending, with a "Request to borrow" button. This search does not call the AI. |
| P-10 | The user can mark items as packed, remove items, add items from the closet and swap items in a look. None of these actions calls the AI. |
| P-11 | The user can make a new list up to 3 times per trip. Each new list is one AI call, and items marked as packed or added by hand are kept. |
| P-12 | If some days of the trip used average weather and they come within 16 days, the user is notified that a forecast is available and can refresh the list (notification delivery is specified in SCRUM-27). A refresh is a new list (P-11): it uses one of the 3, with the same kept items. If no new lists are left, the trip shows the new forecast and the user can edit the list by hand. |
| P-13 | If the AI model is unavailable, fails or does not answer in time, the system still returns a basic list built by fixed rules, labeled as such. |
| P-14 | If the closet has too few items to build complete looks for the trip, the system says so, shows what it could build and lists the missing categories. |
| P-15 | If the weather service does not answer, the trip still gets weather for every day, and the user is told. A day in the forecast range that cannot get a forecast uses the 3-year average. A day that cannot get the average either uses the usual weather for the season at that place, from a built-in table (see "When the weather service does not answer"). Every such day is labeled. |
| P-16 | If the destination search does not answer, the user is told and can choose a country from a built-in list instead. The trip then uses the coordinates of that country's capital. |
| P-17 | If a list was built with season weather and the weather service answers again before the trip, the user is notified and can refresh the list. The refresh is a new list (P-11). |

## Data

### What the feature reads

The feature reads the user's items in the shared `ClothingItem` schema (docs/task-split.md) and **does not change it**. It uses the fields that are already stored: `id`, `name`, `category`, `colors`, `pattern`, `material`, `weather`, `formality` and `tags`. Images are never sent to the AI.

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
| `summary` | string | one sentence in Hebrew from the AI, shown on top of the list (empty for the basic list) |
| `listSource` | enum | `ai` or `rules` (the fallback list) |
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

The feature lives in the server's **Trips module** (NestJS), owned by the Packing & Sharing domain. It reads closet items directly from the `items` collection and does not call the code of other domains. Everything about friends and lending comes from the `LendingModule` of the same domain (SCRUM-27), which is the one place that checks what a user may see; the Trips module never reads the sharing collections itself.

| Sub-module | Responsibility |
|---|---|
| `TripsController` | The REST endpoints of the API below. Checks the JWT, takes `userId` from the token and validates request bodies. |
| `TripWeatherService` | Resolves the destination to coordinates, gets the forecast or the average of past years, and turns each day into weather tags. When the weather service does not answer, falls back to the average or to the built-in season table. Has its own weather calls, shared with no other module. |
| `ClosetFilterService` | Reads the user's items from MongoDB and keeps only the ones that fit the trip's weather and activities (the deterministic filter before the AI). |
| `PackingAiService` | Builds the prompt and the response schema, makes the single call to the local model in Ollama, and validates the answer. |
| `PackingRulesService` | Builds the basic list by fixed rules when the AI is not available (P-13). |
| `BorrowSuggestionService` | Asks `LendingModule` (SCRUM-27) for the items that the user's friends have opened for lending, and keeps the ones that match a missing entry. |
| `PackingListsRepository` | Reads and writes the `packingLists` collection. |

The address of the Ollama server and the model name are read from environment variables (`OLLAMA_URL`, `OLLAMA_MODEL`) by `PackingAiService` only. Neither the model nor the weather service needs an API key.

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

## How the AI call works

### Model

The model runs **locally in Ollama**, on the same computer as the NestJS server (`http://localhost:11434` by default). The feature does not call any external AI API. In development each team member runs Ollama on their own computer, and in the demo it runs on the demo computer.

The model is an open model from the Ollama library, and its name comes from `OLLAMA_MODEL`, so the team can try other models without changing code. The exact model will be chosen in the POC by the quality of the lists and the response time on the demo computer. Whichever model is chosen must support structured outputs (see below).

There is only one model. If it is not running, fails, or does not answer within the time limit, the server builds the basic list by fixed rules (see "Fallback without AI").

### Filter first, then ask the model

Before the AI call, `ClosetFilterService` removes every item that cannot be used on this trip, with plain database queries:

0. **Availability:** leave out items that the user has lent to a friend during the trip dates (approved borrow requests, asked from `LendingModule`, SCRUM-27).
1. **Weather:** keep an item only if its `weather` values overlap the trip's weather tags. Accessories and bags with no weather values are kept.
2. **Activities:** keep an item only if its `formality` fits at least one planned activity:

| Activity | Formality kept |
|---|---|
| Walking | `sport`, `casual` |
| Restaurants | `casual`, `smart-casual` |
| Beach | `casual`, plus items tagged as swimwear |
| Work | `smart-casual`, `formal` |
| Sport | `sport` |
| Formal event | `formal` |

3. **Size:** if more than 80 items are left, keep the 80 that match the most trip weather tags.

This keeps the request small and means the model can only choose from items that already fit the trip.

### What is sent to the model

Each remaining item is sent as one short line of its stored fields. No images, no history and no personal details:

```
i07 | top | navy | cotton | casual | hot,mild | t-shirt, short sleeves
i12 | bottom | grey | wool blend | smart-casual | mild,cold | wide leg
i19 | shoes | green | suede | casual | mild,cold,rain | sneakers
```

Together with the item lines, the request includes the trip: destination, number of days, each day's weather tags with minimum and maximum temperature, the activities, and the item limit of the chosen bag size.

### Structured output

The server uses Ollama's **structured outputs** feature: the request's `format` field carries this JSON schema, and Ollama restricts the model's answer to JSON that matches it:

```
{
  items: [{ itemId: string, reason: string }],  // the items to pack, each with a short reason
  looks: [{ day: number, itemIds: string[], note: string }],
  missing: [{ category: string, label: string, reason: string }],
  summary: string
}
```

`category` in `missing` uses the shared category values. `reason` (of an item and of a missing entry), `note`, `label` and `summary` are written in Hebrew, the language of the app. Everything else is in English, like the stored item fields.

Prompt outline (system instruction):

> You plan the clothes for one trip from the user's own closet. You may use only the item IDs in the list. Choose the smallest set of items that gives a complete look for every day: a top and a bottom, or a dress, plus shoes, and a warm layer on cold or rainy days. Prefer items that combine with many others, so each item appears in more than one look. Give every chosen item a short reason. Do not choose more items than the given limit. If the closet is missing something this trip needs, add it to `missing` with a short reason, and never invent an item. Every look must include shoes. Write the notes, labels, reasons and the summary in Hebrew.

When the user asks for a new list, the request also includes the items that must stay (marked as packed or added by hand), and the items of the previous list, so the model offers different choices.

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
  7. Call the local model in Ollama once with the trip, the item lines and the response schema
       on error, timeout or invalid JSON -> build the basic list by rules (PackingRulesService)
  8. Validate the answer:
       drop any item ID that is not in the filtered closet
       keep only looks whose items are all in items; add the missing ones to items
       cut the list to the bag size limit
       if a day has no complete look -> fill it by rules from the packed items
  9. Save the list (items with their reasons, looks, missing, summary) in packingLists and return it with friend suggestions (BorrowSuggestionService)

PATCH, POST, DELETE /trips/:id/items...
  10. Update the saved list directly in MongoDB (no AI)

POST /trips/:id/regenerate          ("Make a new list" and "Refresh with the forecast")
  11. If regenerationsLeft = 0 -> 429
  12. Steps 5-9 again, keeping packed and user-added items; regenerationsLeft - 1
```

## Fallback without AI

When the AI cannot be used, `PackingRulesService` builds a basic list from the filtered closet, so the user is never left without a list:

| Category | How many |
|---|---|
| Tops | one per day, at most 5; on trips of 4 days or more, each top is planned for two days |
| Bottoms | one per two days, at most 3 |
| Dresses | instead of a top and a bottom, when the user's closet and activities include them |
| Shoes | one pair, plus a second pair for Sport, Beach or a Formal event |
| Warm layer | one, if any day is tagged `cold` or `rain` |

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

- **Text only.** The request sends short lines of stored tags, never images. With up to 80 items, a request is about 2,500 tokens in and 600 tokens out.
- **One call per list.** Weather, filtering, friend suggestions and every edit run without the AI.
- **A hard limit per trip.** One list plus at most 3 new lists (a refresh with the forecast counts as a new list), so a trip costs at most 4 calls.
- **Why a limit without a quota.** The model runs on the server computer, so there is no quota and no price per call. Each call still takes several seconds of that computer's processor and memory, and while it runs other users wait. The limit keeps one user from loading the server, especially on the demo computer.

## Data source

This feature does not train or fine-tune any model, so it needs no dataset. It uses a pretrained open model that runs locally in Ollama, Open-Meteo for weather, and the user's own items. During development it uses the team's shared mock data file.

## Error handling

| Situation | What the user sees |
|---|---|
| Destination not found | "We couldn't find this place. Try a nearby city." |
| End date before start date, or a trip longer than 14 days | Inline message under the dates; no request is sent |
| Destination search does not answer | "We can't search places right now. Choose a country instead." The form shows the country list (P-16). |
| Forecast service does not answer, past-weather service works | "We couldn't get the forecast, so these days use the average weather." Those days are labeled "Average weather". |
| Weather service does not answer at all | "We couldn't get the weather right now, so the list uses the usual weather for this season. We'll let you know when the real weather is available." The days are labeled "Usual for the season", and the list is built as usual (P-15). |
| AI timeout, error, invalid answer, or Ollama not running | The basic list, with the label "Basic list. You can try a smarter list again later." |
| Model returns an item that is not in the closet | The item is dropped silently |
| Closet too small for the trip | "Your closet doesn't have enough for every day yet." The looks that could be built are shown, with the missing categories. |
| No new lists left for this trip | "You've used the new lists for this trip. You can still edit this one." |
| Per-user rate limit (10 new trips per hour) | "You've planned a lot of trips. Try again in a few minutes." |

## Privacy and security

- The AI model runs on the server computer, so the trip details and the item lines never leave it, and no data is sent to an outside AI service. The request still holds only the short tag lines, with no names, no photos and no location history.
- Only the destination name and its coordinates are sent to Open-Meteo, with no user details.
- Friend suggestions show only items the friend opened for lending, using the permissions of the sharing feature (SCRUM-27).
- Ollama listens only on the server computer (`localhost`) and is never open to the client or to the internet. Its address and the model name are kept in the server's `.env` file, which is never committed to Git.
- Every endpoint requires a valid JWT. The server always sets `userId` from the token, never from the request body, and a user can read and change only their own trips.

## Acceptance tests (examples)

| Input | Expected result |
|---|---|
| Eilat, 3 days within the forecast range, Walking + Restaurants, Backpack, mock closet | at most 8 items, 3 complete looks with shoes, every item ID exists in the test user's closet, every weather day has `source` `forecast` |
| Berlin, 5 days starting in 2 months | every weather day has `source` `average`, the list is labeled "Based on average weather" |
| A trip that starts in 15 days and lasts 4 days | the first days have `source` `forecast` and the last days `average`, and the screen shows both labels |
| An average day where one of the 3 previous years had 5 mm of rain on that date | the day has the `rain` tag |
| Beach activity and no swimwear in the closet | `missing` includes a swimwear entry; no invented item in the list |
| Model answer includes an ID that is not in the filtered closet | the ID is not in the saved list or looks |
| A cold day and a warm layer in the closet | that day's look includes the warm layer |
| Ollama is stopped, or the model does not answer within the time limit | `listSource` is `rules`, every day has a look when the closet allows it |
| Eilat, 3 days within the forecast range; the forecast service is down, the past-weather service works | every day has `source` `average`, the list is built, and the screen shows the forecast message |
| Eilat, 24 to 26 December; both weather services are down | every day has `source` `season` with the tags `mild` and `cold`, the list is built, and the days are labeled "Usual for the season" |
| The destination search is down | `GET /trips/destinations` returns 503, the form shows the country list, and a trip to "Italy" uses the coordinates of Rome |
| A list built with season days, and the weather service answers again before the trip | the user gets one notification; "Refresh with the real weather" rebuilds the list and `regenerationsLeft` goes down by 1 |
| A fourth "Make a new list" for the same trip | 429, the current list stays unchanged |
| "Refresh with the forecast" after 1 new list was used | the list is rebuilt with `source` `forecast` for those days, packed items stay, `regenerationsLeft` goes from 2 to 1 |
| Marking an item as packed, removing an item, adding an item | no AI call is made (checked in the server log) |
| A friend has a denim jacket open for lending and the list is missing a light jacket | the jacket appears as a suggestion under the missing entry |

## Mockups

The screens follow the team design standards (docs/design-standards.md) and the home screen design. Interactive file: [mockups/packing-list.html](mockups/packing-list.html).

| New trip | Packing list | Looks for every day |
|---|---|---|
| ![New trip](mockups/screen-new-trip.png) | ![Packing list](mockups/screen-packing-list.png) | ![Looks for every day](mockups/screen-trip-looks.png) |

The mockups use the team's five product photos. An item without a real photo (the friend's jacket) is shown with a category icon, the same way the closet shows items that are still missing a photo.

## Open points for the team

- **Category values.** This section uses the category list proposed in the add-item section (SCRUM-10), including `outerwear` and `bag`. It must be confirmed so all domains use the same values.
- **Activities to formality.** The table above is a first proposal and will be tuned in the POC against the mock data.
- **The season table.** The table above is a first proposal. It does not cover height above sea level (a mountain resort is colder than its latitude suggests), and a country that spans several bands gets the band of its capital when the user picks it from the country list.
- **Which local model.** The model in Ollama is not chosen yet. The POC will compare models by list quality and by response time on the demo computer, and P-4 (8 seconds) and the time limit will be checked against the chosen model.

## References

1. Ollama, "Structured outputs" (a JSON schema in the `format` field). https://docs.ollama.com/capabilities/structured-outputs
2. Ollama, "Models library" (open models that run locally). https://ollama.com/library
3. Open-Meteo, "Weather Forecast API" (daily forecast up to 16 days). https://open-meteo.com/en/docs
4. Open-Meteo, "Historical Weather API" (past weather used for the average). https://open-meteo.com/en/docs/historical-weather-api
5. Open-Meteo, "Geocoding API" (destination search). https://open-meteo.com/en/docs/geocoding-api
6. Open-Meteo, "Terms of use" (free for non-commercial use, no API key). https://open-meteo.com/en/terms
7. NestJS, "Validation" (class-validator DTOs). https://docs.nestjs.com/techniques/validation
