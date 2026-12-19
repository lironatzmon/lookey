# Section 4 paragraph and section 8 references: Digital closet & users

*Owner: Liron Atzmon · Domain: Digital Closet & Users · Jira: SCRUM-13*

> Where each part goes in the Moodle template, for the merge on 27.12:
>
> | Part of this file | Template section |
> |---|---|
> | Module paragraph | 4. Architecture (the joint section; one paragraph per module under the shared system diagram) |
> | References | 8. References (merged with the other members' lists; duplicates removed) |
>
> The detailed sub-module descriptions stay in 4.1, from [03-ai-add-item-from-text.md](03-ai-add-item-from-text.md) and [04-closet-and-users.md](04-closet-and-users.md).

## 4. Architecture: Digital closet and users module

The digital closet and users module is the base of the system: it owns the user accounts and the closet that every other module reads. On the server it consists of three NestJS modules. **Auth** signs users up and logs them in with email and password (passwords hashed with Argon2id, sessions as JWTs). **Users** keeps each user's profile: city, preferred styles and liked and disliked colors, stored with the same values as the clothing items so other modules can use them directly. **Items** serves the closet: listing with search, filters and sorting, editing, favorites and archiving (soft delete with undo), and adding an item from a text description. Adding from text is the only place in this module that uses AI: the description is sent once to Gemini 3.5 Flash Lite (Gemma 4 31B as a fallback) with a fixed JSON schema, the returned tags are validated and saved in MongoDB, and an image search query returned in the same call is used to suggest a photo of the item. The model is used as is, through its API, so no training data or dataset is needed. After that, no request touches the AI again: the closet, the other modules' features and every later screen read the item from the database. The module stores its data in two MongoDB collections, `users` and `items`; `items` follows the team's shared `ClothingItem` schema, with two optional fields added here, `isFavorite` and `deletedAt`. On the client, the module provides the log in, sign up and onboarding screens, the "add from text" flow, all items, the filter sheet, and item details and editing.

## 8. References

1. Google, "Structured output", Gemini API documentation. https://ai.google.dev/gemini-api/docs/structured-output
2. Google, "Rate limits", Gemini API documentation. https://ai.google.dev/gemini-api/docs/rate-limits
3. Google, "Gemini Developer API pricing". https://ai.google.dev/pricing
4. Brave, "Brave Search API" (image search, monthly free credit). https://brave.com/search/api/
5. Brave, "Alternatives to the Google Search API: your options before the 2027 shutdown". https://brave.com/learn/google-api-shutdown/
6. "The Open Graph protocol" (`og:image`). https://ogp.me/
7. NestJS, "Validation" (class-validator DTOs). https://docs.nestjs.com/techniques/validation
8. NestJS, "Authentication" (guards and JWT). https://docs.nestjs.com/security/authentication
9. OWASP, "Password Storage Cheat Sheet" (Argon2id as the recommended password hashing algorithm). https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
10. IETF, RFC 7519, "JSON Web Token (JWT)". https://datatracker.ietf.org/doc/html/rfc7519
11. MongoDB, "Compound Indexes". https://www.mongodb.com/docs/manual/core/indexes/index-types/index-compound/
12. MDN, "Geolocation API". https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API
13. LangChain, "LangGraph overview" (cited in section 1). https://docs.langchain.com/oss/python/langgraph/overview
