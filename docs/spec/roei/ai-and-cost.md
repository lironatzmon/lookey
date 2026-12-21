# AI and cost: model choice and the one-call-on-upload design

*Owner: Roei Avisar · Jira: SCRUM-23*

> The Moodle template has no AI chapter. Proposal for the merge on 27.12: add it as **section 4.2 "AI models and cost"**, right after 4.1, because it explains decisions that affect every module. The short version is already in section 1 (Project description); this chapter gives the details.

## Where Lookey uses AI

| Feature | Domain | When the AI is called | Input sent | Calls |
|---|---|---|---|---|
| Add an item from a photo | Photo recognition (Rom) | When the photo is uploaded | The photo, once | 1 per item |
| Add an item from text | Digital closet (Liron) | When the description is submitted | The description, once | 1 per item |
| Outfit recommendations | Recommendations (Roei) | When the user asks for outfits | Occasion, weather summary, short item tags (text only) | 1 to 2 per request, at most 3; plus one short call to tag new items (body place, warmth, rain-proof), once per item |
| Smart packing list | Packing & sharing (Ron) | When the user creates a packing list | Trip details, forecast, short item tags (text only) | 1 per list, at most 4 per trip |

Everything else (closet view, search, filters, statistics, taste learning, sharing, notifications) uses **no AI at all**: it reads the data that was stored when the item was added.

## Model choice

| Role | Model | Why |
|---|---|---|
| Main model | **Gemini 3.5 Flash Lite** (Google), free tier | Understands both images and text, so one model covers all features. Fast and light, which fits short tagging and recommendation calls. Supports **structured output** (the answer must match a JSON schema), which removes free-text parsing. Has a free tier, so the project costs nothing to run. |
| Fallback | **Gemma 4 31B** (Google, open model), through the same Gemini API | Used automatically when the main model's daily quota is used up or it returns a server error. It has a much higher free daily limit. If it does not support a response schema, the JSON format is described in the prompt and the server validates the answer the same way. |
| Last resort | **Rule-based code**, no AI | If both models fail: photo and text additions open the review screen with empty fields for manual entry, and recommendations use a rule-based recommender (filter by weather, formality and taste scores). The app keeps working. |

**Free tier limits (per API key):** Gemini 3.5 Flash Lite allows 15 requests per minute and 500 per day; Gemma 4 31B allows 30 per minute and 14,400 per day (see references). Each team member uses a **separate key**, kept in their own `.env` file, so quotas do not collide during development.

**What we decided not to use:**
- **Image generation** (for example creating an image of an outfit): image generation models have no free tier, and showing the user's real items is more useful anyway.
- **Sending images in recommendations or packing:** an image costs far more tokens than a line of text, and the stored tags already describe the item.
- **Training or fine-tuning our own model:** not needed. A pretrained model with a good prompt and a fixed JSON schema is accurate enough for tagging and styling, and needs no dataset.

## The cost principle: analyze once, reuse forever

This is the main cost decision of Lookey, and every module follows it:

1. **The AI is called once, when an item is added.** The photo or description is analyzed in a single call.
2. **The result is stored in the database.** The `ClothingItem` keeps the description fields and tags (category, colors, pattern, material, weather, formality, tags) next to the image URL.
3. **Showing the closet needs no AI.** Images are loaded from their stored URL, like on any website.
4. **Every other feature reads the stored fields.** Search, filters, statistics, taste learning, recommendations and packing use the database, not the model.
5. **Recommendations and packing send text only.** When they need the model, they send a short text line per item, never images and never the full history.
6. **Editing does not call the AI.** When the user fixes a tag, the server updates the database directly.

**The result:** the number of AI calls grows with the number of items **added**, not with how often the app is **used**. Opening the closet a hundred times costs nothing.

## Keeping recommendation calls small

Recommendations are the only feature that calls the AI on every use, so they are designed to stay small:

| Technique | Effect |
|---|---|
| **Text only** | Each item is sent as one short line, for example `id7 · Navy shirt · top · navy · solid · cotton · smart-casual · office, long sleeves`, about 20 to 30 tokens. An image would cost hundreds of tokens. |
| **Filter before the AI** | Code first keeps only items that fit the weather and formality, and sends at most about 40 of them. A large closet does not make the prompt larger. |
| **Chips skip a call** | A quick-occasion chip ("Work") maps directly to an occasion and formality, so the occasion agent is not called. |
| **Weather is not AI** | The forecast comes from a free weather API and is mapped to labels by code, with a one-hour cache per city and date. |
| **Item tags once per item** | Body place, warmth and rain-proof are created once per new item, in one short text call for all new items, and saved. Later requests read them from the database. |
| **Taste learning is not AI** | Likes and dislikes are counted by code and summarized into one short sentence for the prompt. |
| **Rules check the answer** | The checker step is plain code. The stylist is called again only if a rule fails, and at most once. |
| **Structured output** | The answer is short JSON (item ids and two sentences per outfit), not long free text. |

**Rough estimate per recommendation** (to be measured in the POC): about 1,500 to 2,500 input tokens and a few hundred output tokens, in 1 to 2 calls. With 500 requests per day per key, one developer can test about 250 recommendations a day, which is more than enough for development and the demo.

## Protecting the quota

- **Per-user rate limits** on every AI endpoint (for example 20 text additions and 30 recommendations per hour).
- **Automatic fallback** to Gemma, then to rule-based code, so a used-up quota never breaks the app.
- **Retries are limited:** one retry with the fallback model, never a loop.
- **Keys stay on the server:** the client never sees an API key, so it cannot be copied and abused. Keys are never committed to Git.

## References

1. Google, "Gemini models", Gemini API documentation. https://ai.google.dev/gemini-api/docs/models
2. Google, "Rate limits", Gemini API documentation. https://ai.google.dev/gemini-api/docs/rate-limits
3. Google, "Gemini Developer API pricing". https://ai.google.dev/pricing
4. Google, "Structured output", Gemini API documentation. https://ai.google.dev/gemini-api/docs/structured-output
