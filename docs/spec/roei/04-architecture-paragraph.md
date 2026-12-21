# Section 4 and 8: Outfit recommendations module

*Owner: Roei Avisar · Jira: SCRUM-24*

> For the merge on 27.12: the paragraph below goes into **4.1 Each Module description**, next to the other modules. The references go into **section 8 References**.

## 4.1 Outfit recommendations module

The Outfit Recommendations module suggests three complete outfits from the user's own closet for a given occasion, matched to the weather and to the user's taste. The user talks to it through the "Recommend me" chat screen in the React client, which sends requests to the module's REST endpoints in the NestJS server. On the server, a **LangGraph.js** graph runs a chain of five steps, two of them AI agents: an **occasion agent** (Gemini) turns the user's message into an occasion, a formality level, a city and a date; a **weather step** (plain code) gets the forecast from the **Open-Meteo** API and maps it to the shared weather values, and asks the user if the forecast cannot be loaded; a **candidate filter** (plain code) keeps only the closet items that fit; a **stylist agent** (Gemini) builds three outfits from those items and explains each one; and a **checker** (plain code) validates the result and asks the stylist to try again once if needed. The module reads clothing items from the shared `items` collection in MongoDB and writes only to its own collections: `recommendations`, `outfitFeedback` (likes and dislikes), `tasteProfiles` and `itemTags` (each item's body place, warmth and rain-proof, created once by a short AI call and correctable by the user). The weather step uses the feels-like temperature, adjusted to the user's personal temperature. Taste learning is done by code, without AI: a like raises the scores of the outfit's items and their colors, patterns and formality; after a dislike the user says in one tap what was wrong (an item, the colors together, the occasion, or that they would be too warm or too cold in it), and only that is changed. The scores are summarized into one short sentence for the stylist. Following the project's cost principle, the module sends the model only short text tags of the items, never images, and falls back to a rule-based recommender if the AI is unavailable.

| Sub-module | Responsibility |
|---|---|
| Recommendations controller | REST endpoints, JWT check, input validation |
| Recommendation graph (LangGraph.js) | Runs the five steps in order with a shared state |
| Occasion agent (AI) | Message → occasion, formality, city, date, constraints |
| Weather step / WeatherService (code) | City → coordinates → forecast → `hot` / `mild` / `cold` / `rain`, one-hour cache; asks the user if the forecast fails |
| Candidate filter | Keeps items that fit the weather and formality, ordered by taste |
| Stylist agent (AI) | Builds 3 outfits from the candidates, with explanations |
| Checker | Rule checks, one retry, rule-based replacement if needed |
| Item tag service | Gives new items their tags (body place, warmth, rain-proof) in one short AI call, text only; saves user corrections |
| Taste profile service | Updates scores after each vote, builds the taste summary |
| Rule-based recommender | Fallback when the AI is unavailable |

## References for section 8

1. LangChain, "LangGraph overview" (cited in sections 1 and 2). https://docs.langchain.com/oss/python/langgraph/overview
2. Google, "Gemini models", Gemini API documentation. https://ai.google.dev/gemini-api/docs/models
3. Google, "Structured output", Gemini API documentation. https://ai.google.dev/gemini-api/docs/structured-output
4. Google, "Rate limits", Gemini API documentation. https://ai.google.dev/gemini-api/docs/rate-limits
5. Google, "Gemini Developer API pricing". https://ai.google.dev/pricing
6. Open-Meteo, "Weather Forecast API". https://open-meteo.com/en/docs
7. Open-Meteo, "Geocoding API". https://open-meteo.com/en/docs/geocoding-api
8. NestJS, "Modules". https://docs.nestjs.com/modules
9. MongoDB, "Indexes" (unique index for one vote per outfit). https://www.mongodb.com/docs/manual/indexes/
10. LangChain, "LangGraph.js" documentation (the JavaScript version used in the NestJS server). https://langchain-ai.github.io/langgraphjs/
