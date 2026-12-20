# Section 4 paragraph and section 8 references: Packing & sharing

*Owner: Ron Hefetz · Domain: Packing & Sharing · Jira: SCRUM-29*

> Where each part goes in the Moodle template, for the merge on 27.12:
>
> | Part of this file | Template section |
> |---|---|
> | Module paragraph | 4. Architecture (the joint section; one paragraph per module under the shared system diagram) |
> | References | 8. References (merged with the other members' lists; duplicates removed) |
>
> The detailed sub-module descriptions stay in 4.1, from [01-ai-packing-list.md](01-ai-packing-list.md) and [02-packing-sharing-screens-backend.md](02-packing-sharing-screens-backend.md). The diagrams of the module are in the same two files: `mockups/architecture-packing-list.png` and `mockups/architecture-sharing.png`.

## 4. Architecture: Packing and sharing module

The packing and sharing module plans a trip from the user's own closet and lets friends lend each other items. On the server it consists of four NestJS modules next to the closet modules. **Trips** builds the packing list: it resolves the destination, gets the weather for every day of the trip (the forecast for days within 16 days, and the average of the same dates in the last three years for the rest) from the free Open-Meteo service (if the service does not answer, it uses the usual weather for the season from a built-in table, so a list can still be built), turns each day into the same weather values the closet items use, and filters the user's items by weather and planned activities with plain database queries. Only then does it make **one** AI call: the remaining items are sent as short text lines, with a fixed JSON schema, to an open language model that runs locally in Ollama on the server computer, so no outside AI API is used, and the answer is a short list of items with a reason for each, a look for every day, and what is missing for the trip. The server drops any item that is not in the filtered closet and, if the AI is not available, builds a basic list by fixed rules instead. Packing, editing and checking items off never call the AI, and a trip costs at most four calls. **Friends** manages friendships, by exact username or by a single-use invite link. **Lending** lets an owner open chosen items for lending, shows a friend only those items, and handles borrow requests with a request, an answer and a return, with a date check. **Notifications** creates one notification for each event (a request, an answer, a trip that is coming up, a new forecast) and serves them to the app, which asks for the unread count every 60 seconds; a daily job creates the trip and return reminders. The module reads items from the shared `items` collection and does not change the `ClothingItem` schema. It stores its data in six MongoDB collections: `packingLists`, `friendships`, `inviteLinks`, `lendingItems`, `borrowRequests` and `notifications`. On the client, the module provides the trips list, the new trip form with the weather preview, the packing list and the look for every day, the friends list, a friend's closet, the borrow request, the owner's items for lending, and the notifications screen.

## 8. References

1. Ollama, "Structured outputs" (a JSON schema in the `format` field). https://docs.ollama.com/capabilities/structured-outputs
2. Ollama, "Models library" (open models that run locally). https://ollama.com/library
3. Open-Meteo, "Weather Forecast API" (daily forecast up to 16 days). https://open-meteo.com/en/docs
4. Open-Meteo, "Historical Weather API" (past weather used for the average of far-away dates). https://open-meteo.com/en/docs/historical-weather-api
5. Open-Meteo, "Geocoding API" (destination search). https://open-meteo.com/en/docs/geocoding-api
6. Open-Meteo, "Terms of use" (free for non-commercial use, no API key). https://open-meteo.com/en/terms
7. NestJS, "Validation" (class-validator DTOs). https://docs.nestjs.com/techniques/validation
8. NestJS, "Guards" (checking the friendship and the owner before a request). https://docs.nestjs.com/guards
9. NestJS, "Task scheduling" (cron jobs for the daily reminders). https://docs.nestjs.com/techniques/task-scheduling
10. MongoDB, "TTL indexes" (expiry of invite links). https://www.mongodb.com/docs/manual/core/index-ttl/
11. MongoDB, "Unique indexes" (one friendship per pair, one notification per event). https://www.mongodb.com/docs/manual/core/index-unique/
12. MDN, "Web Share API" (sharing the invite link with the phone's share sheet). https://developer.mozilla.org/en-US/docs/Web/API/Web_Share_API
