# AI: Recognize and tag a clothing item from a photo

*Owner: Rom Nissim · Domain: Photo Recognition & Usage Tracking · Jira: SCRUM-16*

> Where each part goes in the Moodle template, for the merge on 27.12:
>
> | Part of this file | Template section |
> |---|---|
> | Purpose, Functional requirements | 3. Functional Description / Requirements |
> | Architecture of this feature, Server modules, How the AI call works, Data source, Cost design | 4. Architecture and 4.1 Each Module description |
> | Usage scenarios | 6.1 Usage Illustration |
> | Server pipeline, Error handling, Privacy and security | 7. Server Side |
> | API | 7.1 API |
> | References | 8. References |
>
> The screens of this flow (photo upload and tag correction) and their mockups are specified in the screens and backend section (SCRUM-17).

## Purpose

Taking a photo is the fastest way to add a real item to the closet: the user does not have to know the material or how to describe a pattern. Lookey lets the user **take or choose one photo of a clothing item**, and a vision model fills in all of its details automatically: name, category, colors, pattern, material, suitable weather, formality and free tags.

The photo itself becomes the item's image in the closet, so the user gets an accurate picture of their own item with no extra step. The result is saved as a regular `ClothingItem` with `source: "photo"`, exactly like an item added from text, so every other feature (closet view, search, statistics, recommendations, packing) uses it with no extra work.

## Usage scenarios

**Scenario 1: building the closet in one evening.** Shira has just installed Lookey and wants her closet in the app. She lays a striped T-shirt on the bed, taps "+", chooses "Take a photo" and shoots it. About three seconds later the review screen shows "Striped T-shirt", category Top, colors white and navy, pattern Striped, material Cotton, weather Hot and Mild, style Casual, with tags such as `short sleeves` and `crew neck`. Everything is right, so she taps "Save to closet". She repeats this for 25 items in about 15 minutes, and none of them needed typing.

**Scenario 2: the model is not sure.** Avi photographs a dark jacket in a dim room. The review screen fills in the details but marks **material** and **colors** with a small "Please check" label, because the model reported low confidence for them. Avi changes the material from Polyester to Suede and saves. The correction is stored as is, with no further AI call.

**Scenario 3: a photo with several items, or no item at all.** Lior photographs a full outfit on a chair: jeans, a shirt and a belt. The app recognizes the most prominent item (the jeans) and shows a note "We found more than one item. We tagged the jeans. To add the others, photograph each one separately." Later, by mistake, Lior uploads a photo of his dog. The app answers "We couldn't find a clothing item in this photo" and nothing is saved.

## User flow

1. The user taps "+" in the bottom bar, and chooses **"Take a photo"** in the add menu (the same menu that offers "Describe an item").
2. The user takes a photo with the camera or chooses one from the gallery.
3. The client **shrinks the photo on the device** (longest side 1024 px, JPEG) and uploads it.
4. The server stores the photo once in file storage and sends **one** request to the vision model, with the photo and a response schema, and receives a structured result.
5. The app shows the **review screen** with the photo on top and the detected fields below it. Every field is editable, and fields the model was unsure about are marked "Please check".
6. The user taps **"Save to closet"**. The item is saved with `source: "photo"` and `imageUrl` pointing to the stored photo.

## Functional requirements

| ID | Requirement |
|---|---|
| P-1 | The user can add an item from one photo, taken with the camera or chosen from the gallery, in JPEG, PNG, WebP or HEIC format, up to 10 MB before shrinking. |
| P-2 | The client shrinks the photo to a longest side of 1024 px before upload, so the upload is small and the AI call is cheap. |
| P-3 | The system makes exactly one AI call per photo and returns a proposed `ClothingItem` within 6 seconds in normal conditions. |
| P-4 | The proposed item fills every AI field of the shared schema (marked "AI" below). Fields the model cannot see are left empty for the user, never invented. |
| P-5 | Category, weather and formality values are always one of the allowed values below. Invalid values from the model are dropped. |
| P-6 | Fields the model reports with low confidence are marked "Please check" on the review screen. |
| P-7 | The user reviews and can edit every field before saving. Nothing is saved without the user's confirmation. |
| P-8 | If the photo contains several items, the system tags the most prominent one and tells the user to photograph the others separately. |
| P-9 | If the photo contains no clothing item, shoes or accessory, the system says so and does not save anything. |
| P-10 | If the AI service is unavailable or the quota is used up, the user can still add the item manually through the same review screen, with the photo and empty fields. |
| P-11 | The uploaded photo is the item's image. Location data (EXIF) is removed from the photo before it is stored. |
| P-12 | After saving, no feature calls the AI again for this item. All later reads, including showing the photo, come from the database and file storage. |

## Data: the shared ClothingItem schema

The item follows the team's shared schema (docs/task-split.md) with no new fields, and uses the same allowed values as the text flow (SCRUM-10), so items from both flows can be filtered and recommended together.

| Field | Type | Filled by | Allowed values / notes |
|---|---|---|---|
| `id` | ObjectId | server | |
| `userId` | ObjectId | server | from the logged-in user |
| `imageUrl` | string | server | the uploaded photo, stored once in file storage |
| `name` | string | AI | short display name in the user's app language, e.g. "חולצת פסים" |
| `category` | enum | AI | `top`, `bottom`, `dress`, `outerwear`, `shoes`, `bag`, `accessory` |
| `colors` | string[] | AI | 1 to 3 basic color names in English, main color first |
| `pattern` | string | AI | e.g. `solid`, `striped`, `checked`, `floral`, `dotted`, `printed` |
| `material` | string | AI | e.g. `cotton`, `denim`, `wool`, `leather`, `knit`, or empty |
| `weather` | enum[] | AI | `hot`, `mild`, `cold`, `rain` |
| `formality` | enum | AI | `sport`, `casual`, `smart-casual`, `formal` |
| `tags` | string[] | AI | up to 8 free tags, e.g. `short sleeves`, `crew neck`, `high waist` |
| `source` | enum | server | `photo` |
| `createdAt` | Date | server | |

## Architecture of this feature

![Add an item from a photo: components and data flow](mockups/architecture-add-from-photo.png)

Interactive file: [mockups/architecture-add-from-photo.html](mockups/architecture-add-from-photo.html).

## Server modules

Following the team's zero-dependency split, the feature lives in its own server module, the **Recognition module** (NestJS), owned by the recognition domain. It writes items in the shared schema directly and does not call the closet module's code. It is built from small services, each with one responsibility:

| Sub-module | Responsibility |
|---|---|
| `RecognitionController` | The REST endpoints of the API below. Checks the JWT, takes `userId` from the token, validates the uploaded file and request bodies. |
| `PhotoStorageService` | Removes EXIF data, stores the photo once in file storage under a temporary path, moves it to its final path when the item is saved, and deletes unsaved photos after 24 hours. |
| `VisionTaggingService` | Builds the prompt and the response schema, makes the single Gemini call with the photo, falls back to Gemma when the quota is used up, and validates the answer against the allowed values. |
| `RecognitionItemsRepository` | Writes the confirmed item to the `items` collection in MongoDB with the shared `ClothingItem` schema. |

The Gemini API key is read from the server's environment variables by `VisionTaggingService` only.

## How the AI call works

### Model

The team's chosen model is **Gemini 3.5 Flash Lite** on the free tier (15 requests per minute, 500 per day per key). It accepts images and text in the same request, so the photo and the instructions go together in one call. If the quota is used up, the server falls back to **Gemma 4 31B**, which also accepts images. If the fallback model does not support a response schema, the JSON format is described in the prompt instead, and the same validation (step 4 below) protects the data.

### Image size and resolution

The photo is sent inline in the request (JPEG, about 100 to 300 KB after shrinking, well under the 20 MB request limit). The request sets the image's **media resolution to "medium"**, which Gemini 3 models count as **560 tokens** per image. This is enough to see color, pattern and texture of one item, and costs half of the default "high" setting (1,120 tokens). The POC will compare "low" (280 tokens) and "medium" on the mock items and keep the cheapest setting that tags them correctly.

### Structured output

Like the text flow, the server uses the Gemini API's **structured output** feature: the request includes a JSON schema of the AI fields (with the enums), and the model must answer with JSON that matches it.

Prompt outline (system instruction):

> You look at a photo of clothing and describe one item as JSON that matches the given schema. If there are several items, describe the largest and most central one and set `multipleItems` to true. Use only what is visible in the photo. If a field cannot be seen (for example the material of a dark item), return an empty value and list the field in `lowConfidence`. Write `name` in {locale}; write all other values in English. If the photo has no clothing item, shoes, bag or accessory, return `{"isClothing": false}`.

The response schema adds three helper fields that are not stored:

| Helper field | Type | Used for |
|---|---|---|
| `isClothing` | boolean | requirement P-9 |
| `multipleItems` | boolean | requirement P-8 |
| `lowConfidence` | string[] | names of fields to mark "Please check" (P-6) |

All three come from the same single call, so they cost no extra AI request.

### Server pipeline

```
POST /recognition/photo  (multipart photo)
  1. Validate input (file type, size, user is logged in, per-user rate limit)
  2. Remove EXIF data and store the photo once in file storage (temporary path)
  3. Call Gemini once with the photo (media resolution: medium) + response schema
       on quota/5xx error -> retry once with the fallback model
       on second failure  -> return 503 with the imageUrl; client opens manual form
  4. Validate the JSON (class-validator DTO): drop values outside the enums,
     trim strings, cap tags at 8, colors at 3
  5. If isClothing = false -> delete the stored photo, return 422 "no clothing item"
  6. Return the proposed item + imageUrl + multipleItems + lowConfidence (NOT saved yet)

POST /recognition/items  { ...reviewed item, imageUrl }
  7. Check that imageUrl is a temporary photo of this user
  8. Move the photo to its final path, save the item to MongoDB (items collection)
     with source = "photo", and return it

Background job (once an hour)
  9. Delete temporary photos older than 24 hours that were never saved
```

Saving is a separate request on purpose: the AI call proposes, the user decides (P-7), and an item is never stored with tags the user did not see.

## API

All endpoints require a valid JWT (`Authorization: Bearer <token>`). The server takes `userId` from the token.

| Method | Path | Request | Response | Errors |
|---|---|---|---|---|
| POST | `/recognition/photo` | multipart `photo` (JPEG/PNG/WebP/HEIC, up to 5 MB after shrinking), optional `locale` (`he` or `en`, default `he`) | `{ item: ProposedClothingItem, imageUrl: string, multipleItems: boolean, lowConfidence: string[] }` (nothing is saved) | 400 invalid file, 413 file too large, 422 no clothing item, 429 rate limit, 503 AI unavailable (body still has `imageUrl`) |
| POST | `/recognition/items` | `ClothingItem` without `id`, `userId`, `createdAt`, `source`; `imageUrl` from the previous call | `201` with the saved `ClothingItem` | 400 validation error, 403 `imageUrl` does not belong to the user |

`ProposedClothingItem` has the AI fields of the schema (`name`, `category`, `colors`, `pattern`, `material`, `weather`, `formality`, `tags`). Editing an item later (tag correction from the closet) is specified in SCRUM-17 and does not call the AI.

## Data source

This feature does not train or fine-tune any model, so it needs no dataset. It uses the pretrained Gemini vision model through its API, and the only data it stores is the user's own photos and items.

To check recognition quality, the POC uses a small **test set of about 30 photos**: the photos of the team's shared mock items (docs/task-split.md) plus photos the team takes of their own clothes, each labeled by hand with the expected category, colors and formality. The POC measures how many fields the model gets right and is used to choose the media resolution.

## Cost design: the AI is called once, on upload

This flow follows Lookey's main cost principle fully:

- **One call per item, at the moment it is added.** The photo is analyzed once and the result is stored in MongoDB together with the item.
- **Showing the closet needs no AI.** The app loads the stored photo from its `imageUrl`, like any website shows a picture.
- **Every later use reads from the database.** Closet view, filters, search, wear tracking and statistics, recommendations and packing lists all use the stored fields. None of them sends the photo to the model again.
- **Editing does not call the AI.** When the user corrects a tag, the server updates the database directly.
- **Small photos, few tokens.** The photo is shrunk on the device and sent at medium resolution (560 tokens). With the prompt and the answer, one item costs about 1,200 tokens.
- **Budget.** Building a closet of 50 items takes 50 calls, a tenth of one key's daily free quota (500 requests). Each team member uses a separate API key, so the quotas do not collide.

## Error handling

| Situation | What the user sees |
|---|---|
| File type not supported or too large | "This file can't be uploaded. Try a JPEG or PNG photo." No AI call is made. |
| No clothing item in the photo | "We couldn't find a clothing item in this photo. Try again with the item on a plain background." |
| Several items in the photo | The most prominent item is tagged, with the note "We found more than one item. To add the others, photograph each one separately." |
| Low-confidence fields | The fields are marked "Please check" on the review screen |
| AI timeout, error or quota used up (after fallback) | "We couldn't fill in the details right now. You can add them yourself." The review screen opens with the photo and empty fields. |
| Model returns invalid values | Invalid values are dropped silently and the field is left for the user to fill |
| Per-user rate limit (30 photos per hour) | "You've added a lot of items. Try again in a few minutes." |

## Privacy and security

- The photo is sent to Google only to generate the tags. Photos may show people or rooms in the background, so the app suggests photographing the item on a plain surface.
- EXIF data, including GPS location, is removed on the server before the photo is stored or sent to the model.
- Photos are stored under a path of the owner's `userId` and are served only to the owner (and, later, to friends the closet is shared with).
- Unsaved photos are deleted after 24 hours.
- The Gemini API key is kept in the server's `.env` file, never sent to the client and never committed to Git.
- The endpoints require a valid JWT. The server always sets `userId` from the token, never from the request body.

## Acceptance tests (examples)

| Input photo | Expected result |
|---|---|
| White and navy striped T-shirt on a bed | category `top`, colors include `white` and `navy`, pattern `striped`, formality `casual` |
| Black leather ankle boots | category `shoes`, colors [`black`], material `leather`, weather includes `cold` |
| Long green satin evening dress on a hanger | category `dress`, colors [`green`], formality `formal` |
| Jeans, shirt and belt together on a chair | one item tagged, `multipleItems: true` |
| Dark jacket in a dim room | review screen opens, `lowConfidence` includes `material` |
| A photo of a dog | 422, photo deleted, nothing saved |
| Gemini quota used up and fallback fails | 503 with `imageUrl`; the review screen opens with the photo and empty fields |
| PDF file renamed to .jpg | 400, no AI call |

## References

1. Google, "Image understanding", Gemini API documentation (supported image types, 20 MB inline request limit). https://ai.google.dev/gemini-api/docs/image-understanding
2. Google, "Media resolution", Gemini API documentation (tokens per image: low 280, medium 560, high 1,120 for Gemini 3 models). https://ai.google.dev/gemini-api/docs/media-resolution
3. Google, "Structured output", Gemini API documentation. https://ai.google.dev/gemini-api/docs/structured-output
4. Google, "Rate limits", Gemini API documentation. https://ai.google.dev/gemini-api/docs/rate-limits
5. NestJS, "File upload" (multipart uploads with Multer). https://docs.nestjs.com/techniques/file-upload
6. NestJS, "Validation" (class-validator DTOs). https://docs.nestjs.com/techniques/validation
7. MDN, "HTMLCanvasElement: toBlob()" (shrinking the photo on the device before upload). https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/toBlob
8. Google, "Run Gemma with the Gemini API" (Gemma 4 31B accepts images, used as the fallback model). https://ai.google.dev/gemma/docs/core/gemma_on_gemini_api
