# AI: Add a clothing item from a text description

*Owner: Liron Atzmon · Domain: Digital Closet & Users · Jira: SCRUM-10*

> Where each part goes in the Moodle template, for the merge on 27.12:
>
> | Part of this file | Template section |
> |---|---|
> | Purpose, Functional requirements | 3. Functional Description / Requirements |
> | Architecture of this feature, Server modules, How the AI call works, Item image, Cost design, Data source | 4. Architecture and 4.1 Each Module description |
> | Usage scenarios | 6.1 Usage Illustration |
> | Mockups | 6.2 Mockup |
> | Server pipeline, Error handling, Privacy and security | 7. Server Side |
> | API | 7.1 API |
> | References | 8. References |

## Purpose

Not every item is easy to photograph: clothes at the laundry, items stored at a parent's home, or a user who wants to build the closet quickly while commuting. Lookey therefore lets the user add an item by **typing a short free-text description**, in Hebrew or English, for example:

> "Navy cotton button-down shirt with long sleeves, I wear it to the office"
>
> "חצאית מידי פליסה בצבע בז', לערב"

A language model turns the description into a structured `ClothingItem` with tags. The item is saved in the user's closet exactly like an item that was added from a photo, so every other feature (closet view, search, statistics, recommendations, packing) can use it with no extra work.

## Usage scenarios

**Scenario 1: an item that is not at home.** Noa is on the train and wants to finish building her closet before a trip. Her black leather boots are at her parents' home, so she cannot photograph them. She taps "+", chooses "Describe an item" and types "Black leather ankle boots from Zara, good for winter". A few seconds later the review screen shows "Black leather boots", category Shoes, color black, material leather, weather Cold and Rain, and a product photo found online. The first photo is a different model, so she flips to the second one, which is her boots, and taps "Yes, that's it". She changes the style from Casual to Smart-casual and taps "Save to closet". The boots now appear in her closet, and from now on recommendations and packing lists can use them without any further AI call.

**Scenario 2: the search does not find the item.** Dan describes "light grey wool coat my grandmother knitted". The review screen fills in the details (Outerwear, grey, wool, Cold), but none of the four photos is his coat, because it is handmade. He taps "Photo", takes a picture of the coat on a hanger and saves it. The photo is stored as is, without another AI call.

**Scenario 3: a bought-online item and a text that is not clothing.** Maya bought a dress online and describes it, but the suggested photos show similar dresses only. She taps "Store link", pastes the product page from the store, and the exact product photo appears. Later, by mistake, she types "pick up the dry cleaning" in the description box. The app answers "This doesn't look like a clothing item" and nothing is saved.

## User flow

1. The user taps "+" in the bottom bar. An add menu opens with two options, "Take a photo" and "Describe an item", and the user chooses **"Describe an item"**.
2. The user types a description (3 to 300 characters) and taps **"Continue"**.
3. The server sends **one** request to the AI model and receives a structured result.
4. The app shows a **review screen** with the detected fields (name, category, colors, pattern, material, weather, formality, tags). Every field is editable with chips and pickers, so the user can fix anything the model got wrong.
5. On the same screen the app shows an **image of the item found automatically** online, and asks "Is this your item?". If not, the user can take a photo, paste a store link or add it later (see "Item image" below).
6. The user taps **"Save to closet"**. The item is saved with `source: "text"` and appears in the closet.

## Functional requirements

| ID | Requirement |
|---|---|
| T-1 | The user can add an item by entering a free-text description of 3 to 300 characters, in Hebrew or English. |
| T-2 | The system makes exactly one AI call per description and returns a proposed `ClothingItem` within 5 seconds in normal conditions. |
| T-3 | The proposed item fills every AI field of the shared schema (marked "AI" below). Fields the model cannot infer are left empty for the user, never invented. |
| T-4 | Category, weather and formality values are always one of the allowed values below. Invalid values from the model are dropped. |
| T-5 | The user reviews and can edit every field before saving. Nothing is saved without the user's confirmation. |
| T-6 | The system first searches for an image of the item automatically and shows up to 4 results for the user to confirm. If the user rejects them, they can upload a photo or paste a store link. None of these calls the AI. |
| T-6a | An item saved without an image shows a line icon of its category and a small "Missing photo" label. The closet has a "Missing photo" filter so the user can complete these items later. |
| T-7 | If the description is not a clothing item ("buy milk"), the system says so and does not save anything. |
| T-8 | If the AI service is unavailable or the quota is used up, the user can still add the item manually through the same review screen with empty fields. |
| T-9 | After saving, no feature calls the AI again for this item. All later reads come from the database. |

## Data: the shared ClothingItem schema

The item follows the team's shared schema (docs/task-split.md) with no new fields. The model fills the fields marked "AI". Stored values are in English; the app shows them with Hebrew labels (for example `accessory` is shown as "תכשיטים" and `smart-casual` as "חצי־אלגנטי").

> The shared schema did not fix the category values. This spec proposes the list below, which adds `outerwear`, `bag` and `swimwear` (suggested by Ron for vacation packing lists) to the home screen categories. It must be confirmed with the team so all members use the same values.

| Field | Type | Filled by | Allowed values / notes |
|---|---|---|---|
| `id` | ObjectId | server | |
| `userId` | ObjectId | server | from the logged-in user |
| `imageUrl` | string \| null | AI + image search, user confirms | the AI writes an image search query in the same call, the server finds up to 4 images, and the user picks one (or uploads a photo / store link instead) |
| `name` | string | AI | short display name, in the language of the description, e.g. "Navy shirt" |
| `category` | enum | AI | `top`, `bottom`, `dress`, `outerwear`, `swimwear`, `shoes`, `bag`, `accessory` |
| `colors` | string[] | AI | 1 to 3 basic color names in English, e.g. `navy`, `beige` |
| `pattern` | string | AI | e.g. `solid`, `striped`, `checked`, `floral`, `dotted` |
| `material` | string | AI | e.g. `cotton`, `denim`, `wool`, `leather`, or empty |
| `weather` | enum[] | AI | `hot`, `mild`, `cold`, `rain` |
| `formality` | enum | AI | `sport`, `casual`, `smart-casual`, `formal` |
| `tags` | string[] | AI | up to 8 free tags, e.g. `office`, `long sleeves`, `button-down` |
| `source` | enum | server | `text` (or `photo` for Rom's flow) |
| `createdAt` | Date | server | |

## Architecture of this feature

![Add an item from text: components and data flow](mockups/architecture-add-from-text.png)

## Server modules

The feature lives in the server's **Items module** (NestJS), owned by the closet domain. It is built from small services, each with one responsibility:

| Sub-module | Responsibility |
|---|---|
| `ItemsController` | The REST endpoints of the API below. Checks the JWT, takes `userId` from the token and validates request bodies. |
| `AiTaggingService` | Builds the prompt and the response schema, makes the single Gemini call, falls back to Gemma when the quota is used up, and validates the answer against the allowed values. |
| `ImageSearchService` | Sends the AI's `imageSearchQuery` to the image search API and returns up to 4 image URLs. Failure returns an empty list and never blocks the flow. |
| `ImageStorageService` | Stores uploaded photos and chosen images once in file storage, and reads the `og:image` of a store link. |
| `ItemsRepository` | Reads and writes the `items` collection in MongoDB with the shared `ClothingItem` schema. |

The AI and search keys are read from environment variables by `AiTaggingService` and `ImageSearchService` only.

## How the AI call works

### Model

The team's chosen model is **Gemini 3.5 Flash Lite** on the free tier (15 requests per minute, 500 per day per key). If the quota is exhausted, the server falls back to **Gemma 4 31B** (30 requests per minute, 14,400 per day). If the fallback model does not support a response schema, the JSON format is described in the prompt instead, and the same validation (step 3 below) protects the data. Text input is short, so one call costs a few hundred tokens.

### Structured output

The server uses the Gemini API's **structured output** feature: the request includes a JSON schema of the fields above (with the enums), and the model must answer with JSON that matches it. This removes free-text parsing and most invalid answers.

Prompt outline (system instruction):

> You convert a user's description of one clothing item into JSON that matches the given schema. Use only information stated or clearly implied by the description. If a field cannot be inferred, return an empty value. Write `name` in the language of the description; write all other values in English. Also write `imageSearchQuery`: a short English query that would find a product photo of this exact item, including the brand if given. If the text does not describe a clothing item, shoes or an accessory, return `{"isClothing": false}`.

The response schema adds two helper fields that are not stored: `isClothing` (boolean), used for requirement T-7, and `imageSearchQuery` (string), a short English search query for a product photo of the item, including the brand if the user mentioned one (for example "navy cotton t-shirt vintage car print"). Both come from the same single call, so finding the image costs no extra AI call.

### Server pipeline

```
POST /items/from-text  { description }
  1. Validate input (length, user is logged in, per-user rate limit)
  2. Call Gemini once with the description + response schema
       on quota/5xx error -> retry once with the fallback model
       on second failure  -> return 503 "AI unavailable", client opens manual form
  3. Validate the JSON (class-validator DTO): drop values outside the enums,
     trim strings, cap tags at 8, colors at 3
  4. If isClothing = false -> 422 "not a clothing item"
  5. Search images once with the AI's imageSearchQuery (Brave Image Search)
       on failure -> continue with no suggestions
  6. Return the proposed item + up to 4 image suggestions (NOT saved yet)

POST /items/image-from-link  { url }
  7. Fetch the product page, read its og:image, store the image once in file storage
       on failure (blocked, no image) -> 422, client asks for a photo instead
  8. Return the stored imageUrl

POST /items/image  (multipart photo)
  9. Store the photo in file storage and return its imageUrl

POST /items  { ...reviewed item, imageUrl, source: "text" }
  10. Download the chosen image once to file storage (if it came from search or a link),
      save the item to MongoDB (items collection) and return it
```

Saving is a separate request on purpose: the AI call proposes, the user decides (T-5), and an item is never stored with tags the user did not see.

## API

All endpoints require a valid JWT (`Authorization: Bearer <token>`). The server takes `userId` from the token.

| Method | Path | Request | Response | Errors |
|---|---|---|---|---|
| POST | `/items/from-text` | `{ description: string }` (3 to 300 chars) | `{ item: ProposedClothingItem, imageSuggestions: string[] }` (up to 4 image URLs; nothing is saved) | 400 invalid length, 422 not a clothing item, 429 rate limit, 503 AI unavailable |
| POST | `/items/image-from-link` | `{ url: string }` (store product page) | `{ imageUrl: string }` (image stored in file storage) | 400 invalid URL, 422 no image found or site blocked |
| POST | `/items/image` | multipart `photo` (JPEG/PNG/WebP, up to 5 MB) | `{ imageUrl: string }` | 400 invalid file, 413 file too large |
| POST | `/items` | `ClothingItem` without `id`, `userId`, `createdAt`; `source: "text"` | `201` with the saved `ClothingItem` | 400 validation error |

`ProposedClothingItem` has the AI fields of the schema (`name`, `category`, `colors`, `pattern`, `material`, `weather`, `formality`, `tags`). The closet endpoints (list, edit, delete, filter, search) are specified in the closet screens and backend section (SCRUM-11).

## Item image

Every item in the closet should show an image of the item. Lookey first **tries to find the image automatically**, and only if that fails asks the user for one. None of these steps calls the AI model again.

| Step | How it works | Cost |
|---|---|---|
| 1. Automatic image search (first) | In the same AI call, the model also writes `imageSearchQuery`, the best search query for a photo of this item (for example "navy cotton t-shirt car print", plus the brand if the user wrote one). The server sends it to an image search API (Brave Search API). The review screen shows the top 4 results as "Is this your item?". The user flips between them and taps "Yes, that's it". | Free: Brave's monthly free credit covers about 1,000 searches |
| 2. Take or choose a photo | If none of the results is the item, the user uploads a photo. It is stored as is, with no AI recognition, because the tags already came from the text. | Free |
| 3. Paste a store link | The user pastes the product page where the item was bought. The server reads the page's preview image (the `og:image` meta tag, the image messaging apps show for a shared link). | Free |
| 4. "Later" | The item is saved with a category icon and a "Missing photo" label, and the closet has a "Missing photo" filter to complete it later. | Free |

The chosen image is downloaded once to file storage, and `imageUrl` points to the stored copy, so displaying the closet never depends on the store or the search service. Images from search or a store link are presented as an illustration of the item. The shared schema is not changed: only `imageUrl` is stored.

**Known risks, to be tested in the POC:**
- A search result shows a *similar* product, not always the user's exact item. That is why the user confirms it and can replace it at any time.
- Some large store websites block automated requests, which can break step 3. The user can then save the product image to the gallery and use step 2.
- If automatic search turns out to give poor results, we will choose another way and update this section.

## Data source

This feature does not train or fine-tune any model, so it needs no dataset. It uses the pretrained Gemini model through its API, and the only data it stores is the user's own items. The example items used during development come from the team's shared mock data file (about 30 items, see docs/task-split.md).

## Cost design: the AI is called once, on upload

This is the main cost principle of Lookey, and the text flow follows it fully:

- **One call per item, at the moment it is added.** The result is stored in MongoDB together with the item.
- **Every later use reads from the database.** The closet view, filters, search, Rom's statistics, Roi's recommendations and Ron's packing lists all read the stored fields. None of them sends the description to the AI again.
- **Recommendations send text only.** When another feature does need the model (e.g. outfit recommendations), it sends the short stored tags of the items, never images and never the full closet history.
- **Editing does not call the AI.** When the user changes a tag, the server updates the database directly.
- **Budget.** Even an active user adds only a few items a day, so the 500 requests per day of the free tier are more than enough during development and the demo. Each team member uses a separate API key, so the quotas do not collide.

## Error handling

| Situation | What the user sees |
|---|---|
| Description too short or too long | Inline message under the text box; no AI call is made |
| Text is not a clothing item | "This doesn't look like a clothing item. Try describing it again." |
| AI timeout, error or quota used up (after fallback) | "We couldn't fill in the details right now. You can add them yourself." The review screen opens with empty fields. |
| Model returns invalid values | Invalid values are dropped silently and the field is left for the user to fill |
| Per-user rate limit (20 text additions per hour) | "You've added a lot of items. Try again in a few minutes." |

## Privacy and security

- The description is sent to Google only to generate the tags. It is not stored apart from the resulting item.
- Only the short `imageSearchQuery` is sent to the image search service, with no user details.
- The API keys (Gemini, image search) are kept in the server's `.env` file, never sent to the client and never committed to Git.
- The endpoint requires a valid JWT. The server always sets `userId` from the token, never from the request body.

## Acceptance tests (examples)

| Input | Expected result |
|---|---|
| "Black leather ankle boots, good for winter" | category `shoes`, colors [`black`], material `leather`, weather includes `cold` |
| "שמלת ערב ארוכה מסאטן בצבע ירוק בקבוק" | name in Hebrew, category `dress`, colors [`green`], material `satin`, formality `formal` |
| "Grey hoodie" | category `top`, colors [`grey`], formality `casual`, material may be empty |
| "Buy milk tomorrow" | 422, nothing saved |
| "Zara white linen shirt" | `imageSearchQuery` includes "Zara" and "white linen shirt"; the review screen shows up to 4 image suggestions |
| Image search service is down | The review screen opens with no suggestions and the photo / store link / later options; the item can still be saved |
| Gemini quota used up and fallback fails | 503; the review screen opens empty for manual entry |

## Mockups

The screens of this flow follow the team design standards (docs/design-standards.md) and the home screen design. Interactive file: [mockups/add-item-from-text.html](mockups/add-item-from-text.html).

The flow starts from the "+" button in the bottom bar, which opens an add menu over the home screen with two large tiles: "Take a photo" (leads to the photo recognition flow) and "Describe an item" (this flow). Below them, a "N items are waiting for a photo" card leads to the items saved without an image (T-6a). Interactive file: [mockups/add-menu.html](mockups/add-menu.html).

| Add menu | Describe an item (step 1 of 2) | Review details (step 2 of 2) |
|---|---|---|
| ![Add menu](mockups/screen-add-menu.png) | ![Describe an item](mockups/screen-describe.png) | ![Review details](mockups/screen-review-full.png) |

## References

1. Google, "Structured output", Gemini API documentation. https://ai.google.dev/gemini-api/docs/structured-output
2. Google, "Rate limits", Gemini API documentation. https://ai.google.dev/gemini-api/docs/rate-limits
3. Google, "Gemini Developer API pricing" (image generation models have no free tier, which is why Lookey does not generate item images). https://ai.google.dev/pricing
4. Brave, "Brave Search API" (image search, monthly free credit). https://brave.com/search/api/
5. Brave, "Alternatives to the Google Search API: your options before the 2027 shutdown" (Google Custom Search JSON API closed to new customers and retired on 1.1.2027). https://brave.com/learn/google-api-shutdown/
6. "The Open Graph protocol" (the `og:image` tag used to read a product image from a store link). https://ogp.me/
7. NestJS, "Validation" (class-validator DTOs). https://docs.nestjs.com/techniques/validation
