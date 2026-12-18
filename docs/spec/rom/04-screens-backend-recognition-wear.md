# Screens and server: photo upload, tag correction, wear tracking and closet statistics

*Owner: Rom Nissim · Domain: Photo Recognition & Usage Tracking · Jira: SCRUM-17*

> Where each part goes in the Moodle template, for the merge on 27.12:
>
> | Part of this file | Template section |
> |---|---|
> | Purpose, Functional requirements | 3. Functional Description / Requirements |
> | Server modules, Data model | 4. Architecture and 4.1 Each Module description |
> | Usage scenarios | 6.1 Usage Illustration |
> | Screens, Mockups | 6.2 Mockup |
> | Server logic, Error handling | 7. Server Side |
> | API | 7.1 API |
> | References | 8. References |
>
> The AI call itself (prompt, response schema, model, cost) is specified in [03-ai-recognize-item-from-photo.md](03-ai-recognize-item-from-photo.md) (SCRUM-16). This file covers the screens around it and the rest of the domain.

## Purpose

This domain answers two questions for the user: **"what do I own?"** and **"what do I actually wear?"**

1. **Photo upload and tag correction** fill the closet quickly and accurately. The user photographs an item, the AI fills in the details, and the user fixes anything that is wrong before saving, and later from the item page.
2. **Wear tracking** records what the user wore, with one tap on "I wore it today", from the home screen's look of the day or from any item.
3. **Unworn items** shows what has been sitting in the closet for a long time, and gently reminds the user about it, so they either wear it or decide to give it away.
4. **Closet statistics** show how the closet is used: how much of it was worn recently, the most and least worn items, and how the closet splits between categories.

None of these features calls the AI. Wear tracking, reminders and statistics read only the stored items and the wear history.

## Usage scenarios

**Scenario 1: fixing a tag after saving.** Noa added a shirt from a photo last week. When she wears it she notices it is listed as Casual, but she wears it to the office. She opens the item, taps "Edit details", changes the style to Smart-casual and adds the tag `office`. The change is saved immediately, with no AI call, and from now on the office recommendations can pick the shirt.

**Scenario 2: logging today's outfit.** In the morning Dan takes the look of the day from the home screen and taps "Wear today". The three items are logged as worn today. In the evening he also puts on a hoodie that was not in the look, so he opens it and taps "I wore it today". The button changes to "Worn today" and the item's history shows the new date. He tapped it by mistake on a second item, so he taps "Undo" on the confirmation, and that log is removed.

**Scenario 3: the closet reminds.** Maya has a green dress that she has not worn for 75 days. Her reminder setting is 60 days, so on Sunday morning the bell on the home screen shows one new reminder: "You haven't worn the green dress for 75 days". She taps it, sees the dress on the "Unworn" screen and chooses "Remind me later". A week later she opens the statistics and sees that she wore only 40% of her closet in the last 30 days, with 9 items that have never been worn.

## Screens

The screens follow the team design standards (docs/design-standards.md). Interactive file with all four screens: [mockups/recognition-wear-screens.html](mockups/recognition-wear-screens.html).

| # | Screen | Opened from | What it does |
|---|---|---|---|
| 1 | **Add from a photo** (step 1 of 2) | "+" in the bottom bar, then "Take a photo" in the add menu | Big camera area with "Take a photo" and "Choose from gallery", and three short tips for a good photo (one item, plain surface, daylight). While the AI works, the photo is shown with a progress label "Recognizing the item". |
| 2 | **Check details** (step 2 of 2) | Automatically after recognition | The photo and a preview of the item card on top, the detected fields below as chips (category, weather, style) and a collapsible "Color, pattern, material and tags" part. Fields the AI was unsure about carry a "Please check" label. Notes for several items or a failed AI call appear at the top. "Save to closet" at the bottom. |
| 3 | **Item page** | Tapping an item in the closet | The item photo, name and details, a large "I wore it today" button, the wear summary (times worn, last worn, worn in the last 30 days) and a list of the last wear dates. "Edit details" opens the same fields as screen 2 for tag correction. |
| 4 | **Closet statistics** with **Unworn items** | The "Unworn" box on the home screen, the bell reminder, or "Statistics" in the profile | Top: three boxes (items, worn in the last 30 days, never worn) and a utilization bar ("You wore 40% of your closet this month"). Then the unworn list with "Wear today", "Remind me later" and "Not for me anymore" for each item, the 5 most worn items, and a bar for each category. |

### Mockups

| Add from a photo | Check details | Item page | Statistics and unworn |
|---|---|---|---|
| ![Add from a photo](mockups/screen-photo-upload.png) | ![Check details](mockups/screen-photo-review.png) | ![Item page](mockups/screen-item-wear.png) | ![Statistics](mockups/screen-stats.png) |

## Functional requirements

### Photo upload and tag correction

| ID | Requirement |
|---|---|
| U-1 | The user can open the photo flow from the add menu and either take a photo with the camera or choose one from the gallery. |
| U-2 | While the AI works, the screen shows the photo and a progress label. The user can cancel and go back. |
| U-3 | The review screen shows every field of the item, editable. Single-choice fields (category, style) and multi-choice fields (weather, colors, tags) use chips, and the name is a text field. |
| U-4 | Fields listed in `lowConfidence` by the AI are marked "Please check" until the user touches them. |
| U-5 | If the AI call failed, the review screen opens with the photo and empty fields and a short note, and the user can still save the item. |
| U-6 | The user can correct the details of a saved item at any time from the item page. A correction updates the database directly and never calls the AI. |
| U-7 | The item card preview on the review screen shows the item exactly as it will look in the closet. |

### Wear tracking

| ID | Requirement |
|---|---|
| W-1 | The user can mark an item as worn today from the item page with one tap. |
| W-2 | "Wear today" on the home screen's look of the day marks all the items of the look as worn today in one request. |
| W-3 | An item can be logged at most once per day. A second tap on the same day shows "Worn today" and does nothing. |
| W-4 | Right after marking, the user can undo it from the confirmation message. The user can also remove any past log from the item's history. |
| W-5 | The user can log an earlier date (up to 30 days back), for days they forgot to log. |
| W-6 | The item page shows times worn, last worn date, times worn in the last 30 days and the list of past dates. |
| W-7 | "Today" is the user's local date, sent by the client, so a late-night log is not counted on the wrong day. |

### Unworn items and reminders

| ID | Requirement |
|---|---|
| N-1 | An item is "unworn" when it was not worn for N days (default 60). For an item that was never worn, the count starts from the day it was added. |
| N-2 | The user can set N to 30, 60 or 90 days, or turn reminders off. |
| N-3 | Items whose weather tags do not fit the current season (for example a `cold`-only coat in summer) are listed but do not trigger a reminder until their season starts. |
| N-4 | Once a week the server creates in-app reminders for newly unworn items, at most 3 per user per week. They appear under the bell on the home screen. |
| N-5 | For each unworn item the user can choose "Wear today" (logs a wear), "Remind me later" (no reminder for 30 days) or "Not for me anymore" (no more reminders for this item; the item stays in the closet). |
| N-6 | The home screen's "Unworn" box shows the current number of unworn items and opens the unworn list. |

### Closet statistics

| ID | Requirement |
|---|---|
| S-1 | The statistics screen shows the number of items, the number of items worn in the last 30 days and the number of items never worn. |
| S-2 | It shows closet utilization: the share of items worn at least once in the last 30 days. |
| S-3 | It shows the 5 most worn items in the last 90 days, with their wear counts. |
| S-4 | It shows, for each category, the number of items and how many of them were worn in the last 30 days. |
| S-5 | Statistics are computed on request from the database and are always up to date with the latest log. |

## Data model

The domain uses the shared `items` collection as is (docs/task-split.md) and adds **three collections of its own**, so it never changes the shared `ClothingItem` schema or the users collection.

### `wearLogs`: one document per item per day worn

| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `userId` | ObjectId | owner, from the JWT |
| `itemId` | ObjectId | the worn item |
| `wornOn` | string | local date `YYYY-MM-DD`, as sent by the client (W-7) |
| `source` | enum | `item` (item page), `look` (look of the day), `reminder` (from the unworn list) |
| `createdAt` | Date | |

Indexes: unique `{ userId, itemId, wornOn }` (enforces W-3 at the database level), and `{ userId, wornOn }` for the statistics queries.

### `wearSettings`: one document per user

| Field | Type | Notes |
|---|---|---|
| `userId` | ObjectId | unique |
| `unwornDays` | number | 30, 60 or 90; default 60 |
| `remindersOn` | boolean | default true |
| `hemisphere` | enum | `north` (default, Israel) or `south`, for the season rule N-3 |

A user with no document gets the defaults, so the collection needs no setup at sign up.

### `wearReminders`: reminder state per item

| Field | Type | Notes |
|---|---|---|
| `userId`, `itemId` | ObjectId | unique together |
| `status` | enum | `active` (shown under the bell), `snoozed`, `dismissed` |
| `snoozedUntil` | Date \| null | set by "Remind me later" |
| `remindedAt` | Date | when the reminder was created |
| `seen` | boolean | false until the user opens the bell |

When an item is deleted from the closet, the unworn list and the statistics ignore its logs, because they only count logs whose item still exists. At integration, deleting an item will also delete its logs and its reminder.

## Server modules

The domain lives in two NestJS modules of its own, following the team's zero-dependency split.

| Module | Sub-module | Responsibility |
|---|---|---|
| **Recognition** (SCRUM-16) | `RecognitionController`, `PhotoStorageService`, `VisionTaggingService`, `RecognitionItemsRepository` | Photo upload, the single AI call, saving the item. Adds the tag correction endpoint below. |
| **Wear** | `WearController` | REST endpoints for logs, unworn items, reminders, settings and statistics. Checks the JWT and takes `userId` from it. |
| | `WearLogService` | Creates and removes logs, enforces one log per item per day and the 30-day back-dating limit. |
| | `UnwornService` | Computes the unworn list from `items` and `wearLogs`, applies the season rule. |
| | `ReminderJob` | Weekly scheduled job (`@nestjs/schedule`, Sunday 08:00 Israel time) that creates up to 3 new reminders per user. |
| | `StatsService` | Runs the MongoDB aggregation queries for the statistics screen. |

## Server logic

### Unworn items

For each item of the user:

```
lastWorn = max(wornOn) of the item's logs, or the item's createdAt if it has none
daysUnworn = today - lastWorn
unworn = daysUnworn >= unwornDays
inSeason = item.weather has hot or mild in summer (Jun to Sep),
           cold or rain in winter (Dec to Mar), anything in between
```

The list is sorted by `daysUnworn`, longest first. Items out of season are shown in a separate "Out of season" group at the bottom of the list and are skipped by the reminder job.

### Weekly reminder job

```
for each user with remindersOn = true:
  candidates = unworn items that are in season
               and have no reminder, or a snoozed reminder whose snoozedUntil has passed
  take the 3 with the most daysUnworn
  create or reactivate a wearReminder (status active, seen false)
```

Reminders are in-app only: they appear as a dot on the bell and as a list when the bell is opened. Logging a wear of an item closes its active reminder automatically. Push notifications are left out of the first version.

### Statistics

All numbers come from one aggregation pipeline on `wearLogs` (filtered by `userId` and a date range) joined with the user's `items`. With a closet of about 100 items and a few hundred logs, it runs in milliseconds, so the numbers are computed on request and not cached (S-5).

## API

All endpoints require a valid JWT (`Authorization: Bearer <token>`). The server takes `userId` from the token and checks that every `itemId` belongs to that user (403 otherwise).

### Recognition: tag correction (in addition to the endpoints of SCRUM-16)

| Method | Path | Request | Response | Errors |
|---|---|---|---|---|
| PATCH | `/recognition/items/:id` | any of `name`, `category`, `colors`, `pattern`, `material`, `weather`, `formality`, `tags` | the updated `ClothingItem` | 400 invalid value, 403, 404 |

### Wear

| Method | Path | Request | Response | Errors |
|---|---|---|---|---|
| POST | `/wear/logs` | `{ itemIds: string[] (1 to 10), wornOn: "YYYY-MM-DD", source }` | `201` with the created logs; items already logged that day are returned with `alreadyLogged: true` | 400 date in the future or more than 30 days back, 403 |
| DELETE | `/wear/logs/:id` | | `204` | 403, 404 |
| GET | `/wear/items/:itemId` | | `{ timesWorn, lastWornOn, wornLast30, logs: [{ id, wornOn }] }` (latest 20 logs) | 403, 404 |
| GET | `/wear/unworn` | | `{ unwornDays, items: [{ item, daysUnworn, inSeason, reminderStatus }] }` | |
| GET | `/wear/reminders` | | `{ unseen: number, reminders: [{ id, item, daysUnworn }] }` | |
| PATCH | `/wear/reminders/:id` | `{ action: "seen" \| "snooze" \| "dismiss" }` | the updated reminder | 400, 403, 404 |
| GET | `/wear/settings` | | `{ unwornDays, remindersOn, hemisphere }` | |
| PUT | `/wear/settings` | `{ unwornDays?, remindersOn?, hemisphere? }` | the saved settings | 400 invalid value |
| GET | `/wear/stats` | query `today=YYYY-MM-DD` | `{ totalItems, wornLast30, neverWorn, utilization, mostWorn: [{ item, count }], byCategory: [{ category, items, wornLast30 }] }` | |

"Wear today" on the look of the day (W-2) is one call to `POST /wear/logs` with all the look's item ids.

## Error handling

| Situation | What the user sees |
|---|---|
| Camera permission refused | "To take a photo, allow camera access. You can also choose a photo from the gallery." |
| Upload fails (no network) | "The photo wasn't uploaded. Try again." with a retry button; the photo stays on the screen |
| AI failed | The review screen opens with the photo and empty fields, with the note from SCRUM-16 |
| Item already logged today | The button shows "Worn today" and is disabled |
| Log date more than 30 days back | The date picker does not allow it |
| Saving a correction fails | "The change wasn't saved. Try again."; the field keeps the user's value |
| Closet is empty | Statistics show "Add a few items to see your statistics" with a button to the add menu |

## Acceptance tests (examples)

| Action | Expected result |
|---|---|
| Tap "I wore it today" twice on the same item | One log in `wearLogs`; the button shows "Worn today" |
| "Wear today" on a look of 3 items | 3 logs with `source: "look"` in one request |
| Log a date 31 days ago | 400; nothing saved |
| Item added 61 days ago and never worn, setting 60 days | Appears in the unworn list with `daysUnworn: 61` |
| Wool coat (`cold` only), unworn 90 days, in July | Listed under "Out of season", no reminder created |
| Reminder job with 5 in-season unworn items | 3 reminders created, the 3 with the most days |
| Log a wear of an item with an active reminder | The reminder is closed |
| 10 items, 4 worn in the last 30 days | `utilization` is 0.4; the screen shows 40% |
| Change category from `top` to `outerwear` on the item page | Item updated, no AI request in the server logs |

## References

1. NestJS, "Task scheduling" (`@nestjs/schedule`, cron jobs for the weekly reminder). https://docs.nestjs.com/techniques/task-scheduling
2. MongoDB, "Aggregation pipeline". https://www.mongodb.com/docs/manual/core/aggregation-pipeline/
3. MongoDB, "Unique indexes" (one log per item per day). https://www.mongodb.com/docs/manual/core/index-unique/
4. MDN, "&lt;input type="file"&gt;: capture attribute" (opening the camera from a web page). https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/capture
5. NestJS, "Validation" (class-validator DTOs). https://docs.nestjs.com/techniques/validation
