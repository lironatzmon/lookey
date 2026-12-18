# Sections 4 and 8: Photo recognition and usage tracking, architecture and references

*Owner: Rom Nissim · Jira: SCRUM-19*

> For the merge on 27.12: the first part goes into **section 4 Architecture** (the paragraph and diagram) and **4.1 Each Module description** (the module table). The second part is Rom's list for **section 8 References**, with duplicates removed across files 02, 03 and 04.

## 4. Architecture: the photo recognition and usage tracking domain

![Photo recognition and usage tracking: components and data flow](mockups/architecture-domain.png)

The photo recognition and usage tracking domain adds items to the closet from photos, and records and analyzes how the closet is used. On the server it is built as **two NestJS modules of its own**, Recognition and Wear, so it does not depend on the code of the other domains. The only things it shares with the rest of the system are the `ClothingItem` schema in the `items` collection and the logged-in user's `userId` from the JWT.

**Recognition** handles adding an item from a photo. The client shrinks the photo and uploads it, the server stores it once in file storage, and sends it to Gemini 3.5 Flash Lite in **one** request with a response schema. The proposed item goes back to the client for review, and is saved in `items` only after the user confirms it. Later corrections of the item's details update the database directly.

**Wear** handles everything that happens after the item is in the closet: logging what was worn (`wearLogs`), finding items that have not been worn for a long time, a weekly job that creates in-app reminders (`wearReminders`, `wearSettings`), and the closet statistics, which are computed with MongoDB aggregation queries. **None of these calls the AI.**

This split follows the project's cost principle: the AI is called once, when an item is added, and every later use reads the stored data. The domain's AI cost therefore grows with the number of items added, about 1,200 tokens per item, and not with how often the app is used.

**Data source.** The domain trains no model, so it needs no training dataset. It uses the pretrained Gemini model through its API. To check recognition quality, the POC uses a test set of about 30 photos: the team's shared mock items and photos of the team's own clothes, each labeled by hand.

## 4.1 Module description

| Module | Sub-module | Responsibility |
|---|---|---|
| **Recognition** | `RecognitionController` | REST endpoints for photo upload, saving and correcting an item; JWT check, file type and size check, rate limit |
| | `PhotoStorageService` | Removes location data (EXIF), stores the photo once, moves it to its final path on save, deletes unsaved photos after 24 hours |
| | `VisionTaggingService` | Builds the prompt and response schema, makes the single Gemini call, falls back to Gemma 4 31B, validates the answer against the allowed values |
| | `RecognitionItemsRepository` | Writes confirmed and corrected items to `items` in the shared schema |
| **Wear** | `WearController` | REST endpoints for wear logs, unworn items, reminders, settings and statistics |
| | `WearLogService` | Creates and removes logs; one log per item per day; up to 30 days back |
| | `UnwornService` | Finds items not worn for N days (30, 60 or 90) and applies the season rule |
| | `ReminderJob` | Weekly scheduled job that creates up to 3 in-app reminders per user |
| | `StatsService` | Aggregation queries for utilization, most worn items and the split by category |
| **Client** | Photo screens | Add from a photo, check details with "Please check" marks, edit details |
| | Wear screens | Item page with "I wore it today" and history, statistics with the unworn list |

Full details: [03-ai-recognize-item-from-photo.md](03-ai-recognize-item-from-photo.md) (AI call, API, pipeline) and [04-screens-backend-recognition-wear.md](04-screens-backend-recognition-wear.md) (screens, collections, API).

## 8. References (Rom's sources)

### Competing products

1. Whering, "Whering: Your Digital Closet", App Store. https://apps.apple.com/us/app/id1519461680
2. Acloset, "Acloset - AI Fashion Assistant", App Store. https://apps.apple.com/us/app/acloset-ai-fashion-assistant/id1542311809
3. Indyx, "Indyx: Wardrobe & Outfit App", App Store. https://apps.apple.com/us/app/indyx-wardrobe-outfit-app/id1599179405
4. Stylebook, "Stylebook", App Store. https://apps.apple.com/us/app/stylebook/id335709058
5. Cladwell, "Cladwell", App Store. https://apps.apple.com/ca/app/cladwell/id1140550878

### Research

6. Z. Liu, P. Luo, S. Qiu, X. Wang and X. Tang, "DeepFashion: Powering Robust Clothes Recognition and Retrieval with Rich Annotations", CVPR 2016. https://openaccess.thecvf.com/content_cvpr_2016/html/Liu_DeepFashion_Powering_Robust_CVPR_2016_paper.html
7. P. J. Chia, G. Attanasio, F. Bianchi, S. Terragni, A. R. Magalhães, D. Goncalves, C. Greco and J. Tagliabue, "Contrastive language and vision learning of general fashion concepts", Scientific Reports 12, 18958, 2022. https://arxiv.org/abs/2204.03972
8. X. Han, Z. Wu, Y.-G. Jiang and L. S. Davis, "Learning Fashion Compatibility with Bidirectional LSTMs", ACM Multimedia 2017. https://arxiv.org/abs/1707.05691

### AI model

9. Google, "Image understanding", Gemini API documentation. https://ai.google.dev/gemini-api/docs/image-understanding
10. Google, "Media resolution", Gemini API documentation. https://ai.google.dev/gemini-api/docs/media-resolution
11. Google, "Structured output", Gemini API documentation. https://ai.google.dev/gemini-api/docs/structured-output
12. Google, "Rate limits", Gemini API documentation. https://ai.google.dev/gemini-api/docs/rate-limits
13. Google, "Run Gemma with the Gemini API". https://ai.google.dev/gemma/docs/core/gemma_on_gemini_api
14. LangChain, "LangGraph overview". https://docs.langchain.com/oss/python/langgraph/overview

### Server, database and client

15. NestJS, "File upload". https://docs.nestjs.com/techniques/file-upload
16. NestJS, "Validation". https://docs.nestjs.com/techniques/validation
17. NestJS, "Task scheduling". https://docs.nestjs.com/techniques/task-scheduling
18. MongoDB, "Aggregation pipeline". https://www.mongodb.com/docs/manual/core/aggregation-pipeline/
19. MongoDB, "Unique indexes". https://www.mongodb.com/docs/manual/core/index-unique/
20. MDN, "HTML attribute: capture". https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/capture
21. MDN, "HTMLCanvasElement: toBlob()". https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/toBlob

Liron's file also cites the Gemini "Structured output" and "Rate limits" pages and NestJS "Validation" (references 11, 12 and 16 here), so at the merge each of them should appear only once.
