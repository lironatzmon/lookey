# AI: Add a clothing item from a text description

*Owner: Liron Atzmon · Domain: Digital Closet & Users · Jira: SCRUM-10*

> This part goes into the spec under section 3 (Functional requirements), section 4.1 (Closet module) and section 7.1 (API). It is written as one block so the merge on 27.12 can place it.

## Purpose

Not every item is easy to photograph: clothes at the laundry, items stored at a parent's home, or a user who wants to build the closet quickly while commuting. Lookey therefore lets the user add an item by **typing a short free-text description**, in Hebrew or English, for example:

> "Navy cotton button-down shirt with long sleeves, I wear it to the office"
>
> "חצאית מידי פליסה בצבע בז', לערב"

A language model turns the description into a structured `ClothingItem` with tags. The item is saved in the user's closet exactly like an item that was added from a photo, so every other feature (closet view, search, statistics, recommendations, packing) can use it with no extra work.

## User flow

1. The user taps "+" in the bottom bar and chooses **"Describe an item"**.
2. The user types a description (3 to 300 characters) and taps **"Continue"**.
3. The server sends **one** request to the AI model and receives a structured result.
4. The app shows a **review screen** with the detected fields (name, category, colors, pattern, material, weather, formality, tags). Every field is editable with chips and pickers, so the user can fix anything the model got wrong.
5. On the same screen the user adds a **real image of the item** (see "Item image" below): take or choose a photo, paste a link to the product page in the store, or choose "I'll add it later".
6. The user taps **"Save to closet"**. The item is saved with `source: "text"` and appears in the closet.

## Functional requirements

| ID | Requirement |
|---|---|
| T-1 | The user can add an item by entering a free-text description of 3 to 300 characters, in Hebrew or English. |
| T-2 | The system makes exactly one AI call per description and returns a proposed `ClothingItem` within 5 seconds in normal conditions. |
| T-3 | The proposed item fills every field of the shared schema. Fields the model cannot infer are left empty for the user, never invented. |
| T-4 | Category, weather and formality values are always one of the allowed values below. Invalid values from the model are dropped. |
| T-5 | The user reviews and can edit every field before saving. Nothing is saved without the user's confirmation. |
| T-6 | The saved item has `source: "text"`. The user can give it a real image of the item itself: a photo from the camera or gallery, or the main product image from a store link. Neither option calls the AI. |
| T-6a | An item saved without an image shows a line icon of its category and a small "Missing photo" label. The closet has a "Missing photo" filter so the user can complete these items later. |
| T-7 | If the description is not a clothing item ("buy milk"), the system says so and does not save anything. |
| T-8 | If the AI service is unavailable or the quota is used up, the user can still add the item manually through the same review screen with empty fields. |
| T-9 | After saving, no feature calls the AI again for this item. All later reads come from the database. |

## Data: the shared ClothingItem schema

The item follows the team's shared schema (docs/task-split.md). The model fills the fields marked "AI".

| Field | Type | Filled by | Allowed values / notes |
|---|---|---|---|
| `id` | ObjectId | server | |
| `userId` | ObjectId | server | from the logged-in user |
| `imageUrl` | string \| null | user | the item's own image (uploaded photo or store product image); empty until added |
| `name` | string | AI | short display name, in the language of the description, e.g. "Navy shirt" |
| `category` | enum | AI | `top`, `bottom`, `dress`, `outerwear`, `shoes`, `bag`, `accessory` |
| `colors` | string[] | AI | 1 to 3 basic color names in English, e.g. `navy`, `beige` |
| `pattern` | string | AI | e.g. `solid`, `striped`, `checked`, `floral`, `dotted` |
| `material` | string | AI | e.g. `cotton`, `denim`, `wool`, `leather`, or empty |
| `weather` | enum[] | AI | `hot`, `mild`, `cold`, `rain` |
| `formality` | enum | AI | `sport`, `casual`, `smart-casual`, `formal` |
| `tags` | string[] | AI | up to 8 free tags, e.g. `office`, `long sleeves`, `button-down` |
| `source` | enum | server | `text` (or `photo` for Rom's flow) |
| `createdAt` | Date | server | |

## How the AI call works

### Model

The team's chosen model is **Gemini 3.5 Flash Lite** on the free tier (15 requests per minute, 500 per day per key). If the quota is exhausted, the server falls back to **Gemma 4 31B** (30 requests per minute, 14,400 per day). Text input is short, so one call costs a few hundred tokens.

### Structured output

The server uses the Gemini API's **structured output** feature: the request includes a JSON schema of the fields above (with the enums), and the model must answer with JSON that matches it. This removes free-text parsing and most invalid answers.

Prompt outline (system instruction):

> You convert a user's description of one clothing item into JSON that matches the given schema. Use only information stated or clearly implied by the description. If a field cannot be inferred, return an empty value. Write `name` in the language of the description; write all other values in English. If the text does not describe a clothing item, shoes or an accessory, return `{"isClothing": false}`.

The response schema adds one helper field, `isClothing` (boolean), that is used for requirement T-7 and is not stored.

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
  5. Return the proposed item (NOT saved yet)

POST /items/image-from-link  { url }
  6. Fetch the product page, read its og:image, store the image once in file storage
       on failure (blocked, no image) -> 422, client asks for a photo instead
  7. Return the stored imageUrl

POST /items/image  (multipart photo)
  8. Store the photo in file storage and return its imageUrl

POST /items  { ...reviewed item, imageUrl, source: "text" }
  9. Save to MongoDB (items collection) and return the saved item
```

Saving is a separate request on purpose: the AI call proposes, the user decides (T-5), and an item is never stored with tags the user did not see.

## Item image

Every item in the closet should show an image of **the item itself**. An AI model cannot know what the user's own item looks like, so the image always comes from the user, in the cheapest way possible, with no AI call:

| Option | How it works | Cost |
|---|---|---|
| 1. Take or choose a photo | The photo is uploaded as is to file storage and its URL is saved in `imageUrl`. There is no AI recognition here, because the tags already came from the text. | Free |
| 2. Paste a store link | The user pastes the link to the product page where the item was bought (Zara, Bershka, any store). The server reads the page's preview image (the `og:image` meta tag, the same image messaging apps show for a shared link), downloads it once to file storage and saves its URL and the source link. | Free |
| 3. "I'll add it later" | The item is saved with a category icon and a "Missing photo" label, and can be completed later from the item screen. | Free |

**Known risk (option 2):** some large store websites block automated requests. We will test option 2 on several stores during the POC. If a store blocks it, the user saves the product image from the store to the gallery and uses option 1. If option 2 does not work on most stores, we will choose another way and update this section.

The image is stored once, like any photo in Lookey. Displaying the closet loads it from its URL and never involves the AI.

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
- The API key is kept in the server's `.env` file, never sent to the client and never committed to Git.
- The endpoint requires a valid JWT. The server always sets `userId` from the token, never from the request body.

## Acceptance tests (examples)

| Input | Expected result |
|---|---|
| "Black leather ankle boots, good for winter" | category `shoes`, colors [`black`], material `leather`, weather includes `cold` |
| "שמלת ערב ארוכה מסאטן בצבע ירוק בקבוק" | name in Hebrew, category `dress`, colors [`green`], material `satin`, formality `formal` |
| "Grey hoodie" | category `top`, colors [`grey`], formality `casual`, material may be empty |
| "Buy milk tomorrow" | 422, nothing saved |
