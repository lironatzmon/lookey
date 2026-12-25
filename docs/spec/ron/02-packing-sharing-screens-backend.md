# Packing lists, closet sharing and notifications: screens and backend

*Owner: Ron Hefetz · Domain: Packing & Sharing · Jira: SCRUM-27*

> Where each part goes in the Moodle template, for the merge on 27.12:
>
> | Part of this file | Template section |
> |---|---|
> | Purpose, User flow, Functional requirements | 3. Functional Description / Requirements |
> | Architecture of this feature, Server modules, Notifications | 4. Architecture and 4.1 Each Module description |
> | Usage scenarios | 6.1 Usage Illustration |
> | Screens | 6. Client Side and 6.2 Mockup |
> | Data, Server flows, Error handling, Privacy and security | 7. Server Side |
> | API | 7.1 API |
> | References | 8. References |

This section is the second half of the Packing & Sharing domain. The AI part (building the packing list, with the looks built by the outfit engine of the recommendations module) is specified in [01-ai-packing-list.md](01-ai-packing-list.md) (SCRUM-26). This section covers everything around it: the trip screens, sharing a closet with friends, borrowing an item, and the notifications about trips and shares. **Nothing in this section calls the AI.**

## Purpose

A closet is private by default, and a trip is the moment its limits show: the one item that is missing is often hanging in a friend's closet. This part of Lookey lets users:

- **keep their trips and packing lists** in one place and see how far the packing is,
- **connect with friends** and let them see the items they choose to lend, and nothing else,
- **borrow an item for a trip** with a request, an answer and a return,
- **get notified** about the things that need their attention: a request, an answer, a trip that is coming up.

The sharing is built around lending, not around showing a closet. Friends see only the items the owner has opened for lending, so a user can share without exposing their whole wardrobe.

## Usage scenarios

**Scenario 1: becoming friends.** Noa wants to borrow from Maya, who is already on Lookey. In Profile she taps "Friends" and then "Add a friend", types Maya's email address and sends the request. Maya gets a notification, opens it and taps "Accept". Maya's closet now appears in Noa's friends list. Noa's brother Dan is not on Lookey yet, so she taps "Invite with a link" instead and sends the link in a chat. When Dan opens it and signs up, they are friends at once, because the link came from Noa.

**Scenario 2: borrowing the jacket.** Noa's packing list for Eilat says "A light jacket is missing" and offers Maya's denim jacket. She taps "Request", the dates 24 to 26 December are already filled in from the trip, and she adds "Thanks! I'll bring it back Sunday". Maya gets a notification, opens the request, sees the jacket, the dates and the message, and taps "Approve". Noa gets a notification, and the jacket appears in her list as "Borrowed from Maya". On Sunday Maya receives her jacket, opens the request and taps "Returned". The jacket is free for other requests again.

**Scenario 3: choosing what to share and getting reminders.** Maya goes to "My items for lending" and switches on four items: the denim jacket, the polka dot dress, the heart necklace and the green sneakers. Her wool coat stays private, and her friends cannot see that it exists. Maya also planned a trip to Rome a month ahead, so her list was built on average weather. Sixteen days before the trip the real forecast for Rome becomes available, and a notification offers to refresh the list. Three days before the trip she gets the notification "Rome in 3 days: you packed 2 of 7 items", and taps it to open the list.

## User flow

1. **Trips.** The Plan tab lists the user's trips (upcoming first) with a progress line, for example "Packed 2 of 5". "New trip" starts the flow described in the AI section. A trip opens its packing list and its looks.
2. **Friends.** In Profile, "Friends" shows the friends list, incoming requests and outgoing requests. "Add a friend" asks for an email address. "Invite with a link" creates a link that the user shares with the phone's share sheet.
3. **Opening items for lending.** "My items for lending" lists the user's own items with a switch for each. Items that are lent out right now show the friend's name and the return date.
4. **A friend's closet.** Tapping a friend opens a grid of only the items that friend opened for lending. Each item has a "Request" button.
5. **A borrow request.** A small sheet asks for the dates (filled in from the trip when the request starts from a packing list) and an optional message, then sends the request.
6. **Answering.** The owner sees incoming requests in "My items for lending" and in the notifications. They approve or decline. After handing the item back, they mark it "Returned".
7. **Notifications.** A bell with a badge opens the notifications screen. Tapping a notification opens the relevant screen.

## Functional requirements

### Trips and packing list screens

| ID | Requirement |
|---|---|
| S-1 | The Plan tab shows the user's trips, upcoming first and past ones below, each with destination, dates and a progress line ("Packed 2 of 5"). |
| S-2 | The trip screens (new trip, packing list, looks for every day) are the ones specified in the AI section. This section adds the borrow request button to the "Missing for the trip" card. |
| S-3 | A trip can be deleted. Deleting a trip also cancels its pending borrow requests. |

### Friends

| ID | Requirement |
|---|---|
| F-1 | A user can send a friend request to another user by exact email address. The other user can accept or decline. |
| F-2 | A user can create an invite link. Whoever opens it while signed in becomes the user's friend immediately, with no second approval. A link works once and expires after 7 days. |
| F-3 | A user cannot send a request to themselves, to an existing friend, or to a user with a pending request. The error says which of these it is. |
| F-4 | A user can remove a friend. The friendship ends for both sides, their pending requests are cancelled, and approved borrows keep their dates. |
| F-5 | A user can send at most 20 friend requests a day. |

### Lending and borrowing

| ID | Requirement |
|---|---|
| L-1 | The owner opens items for lending one by one, with a switch on each of their own items. An item is closed for lending by default. |
| L-2 | A friend can see an item only while it is open. Closing it hides it at once. Pending requests for it are declined automatically and the borrower is told. Approved borrows stay valid. |
| L-3 | A friend can request an open item for a date range (1 to 30 days) with an optional message of up to 200 characters. A request can be linked to a trip. |
| L-4 | The owner can approve or decline a pending request. An item cannot be approved for dates that overlap another approved borrow of the same item. |
| L-5 | The borrower can cancel a pending request. |
| L-6 | After an approval, the owner marks the item "Returned" when it is back. Only then does the item become free for the dates it was lent. |
| L-7 | In the borrower's packing list, an approved borrow is shown as "Borrowed from <name>" in the place of the missing entry it answers. A borrowed item is never added to the borrower's own closet. |
| L-8 | An item that is lent out during the dates of the owner's own trip is left out of the owner's packing list for that trip. |
| L-9 | A user sees their incoming and outgoing requests with the status of each one: pending, approved, declined, cancelled or returned. |
| L-10 | One endpoint returns the user's items that are lent out in a date range. The recommendations skip these items, and the closet marks an item that is lent out now as "Lent out". |

### Notifications

| ID | Requirement |
|---|---|
| N-1 | The server creates a notification for each event in the table below. A notification has a type, a short Hebrew text and the screen it opens. |
| N-2 | The app shows a bell with the number of unread notifications. The count is refreshed every 60 seconds while the app is open and when it returns to the foreground. |
| N-3 | The notifications screen lists notifications from the newest. Tapping one marks it as read and opens its screen. "Mark all as read" is available. |
| N-4 | The same event never creates the same notification twice for the same user. |
| N-5 | A trip reminder is created 3 days before the trip starts, if the trip has unpacked items. A return reminder is created the morning after a borrow's end date if the item is not marked as returned. |
| N-6 | When the forecast becomes available for days of a trip that used average weather, the user gets a notification and can refresh the list (see P-12 in the AI section). |
| N-7 | When the weather service answers again for a trip whose days used the season table because the service was down, the user gets a notification and can refresh the list (see P-17 in the AI section). |

## Data

All collections below belong to the Packing & Sharing domain. Whether an item is **open for lending** is stored in a collection of its own (`lendingItems`), the same way the team keeps other domains' data apart.

Whether an item is **lent out now** is stored in one field of the shared `ClothingItem` schema, `lending`, so the closet can mark the item as "Lent out":

| Field | Type | Notes |
|---|---|---|
| `lending` | object or null | `null` when the item is not lent out. When it is: `lentTo` (the friend's user ID) and `lentUntil` (the end date) |

Only `LendingModule` writes this field: it fills it when a loan starts and clears it when the item is returned. The other modules only read it.

The feature uses two fields of the shared `users` collection (SCRUM-11): the unique `email`, to find a user for a friend request, and `name`, which is shown to friends.

### `friendships`

| Field | Type | Notes |
|---|---|---|
| `id` | ObjectId | |
| `requesterId`, `addresseeId` | ObjectId | the user who asked, and the user who was asked. For an invite link, the creator is the requester |
| `status` | enum | `pending`, `accepted`, `declined` |
| `via` | enum | `email` or `link` |
| `createdAt`, `respondedAt` | Date | |

A unique index on the pair of users (in either order) prevents duplicates.

### `inviteLinks`

| Field | Type | Notes |
|---|---|---|
| `code` | string | 22 random URL-safe characters |
| `userId` | ObjectId | who created it |
| `createdAt`, `expiresAt` | Date | 7 days. A TTL index removes expired links |
| `usedBy` | ObjectId or null | set when the link is used, so it works once |

### `lendingItems`

| Field | Type | Notes |
|---|---|---|
| `itemId` | ObjectId | an item from `items` |
| `ownerId` | ObjectId | |
| `openedAt` | Date | |

An item is open for lending if it has a row here. Closing it deletes the row.

### `borrowRequests`

| Field | Type | Notes |
|---|---|---|
| `id` | ObjectId | |
| `itemId`, `ownerId`, `borrowerId` | ObjectId | |
| `tripId` | ObjectId or null | the packing list the request came from |
| `startDate`, `endDate` | Date | 1 to 30 days |
| `message` | string | up to 200 characters |
| `status` | enum | `pending`, `approved`, `declined`, `cancelled`, `returned` |
| `createdAt`, `respondedAt`, `returnedAt` | Date | |

A copy of the item's name and photo is stored in the request, so the request stays readable if the owner later edits or deletes the item.

### `notifications`

| Field | Type | Notes |
|---|---|---|
| `id` | ObjectId | |
| `userId` | ObjectId | who gets it |
| `type` | enum | see the table below |
| `refId` | ObjectId | the friendship, request, trip or unworn item reminder it is about |
| `text` | string | Hebrew, built by the server |
| `readAt` | Date or null | |
| `createdAt` | Date | |

A unique index on `userId`, `type` and `refId` makes N-4 hold even if the server runs an event twice.

### A change in the packing list

The `missing` entries of a packing list (AI section) get one optional field, `borrowRequestId`, that links an entry to the borrow request that answers it.

## Architecture of this feature

![Packing and sharing: components and data flow](mockups/architecture-sharing.png)

## Server modules

All modules live in the server's NestJS code of the Packing & Sharing domain, next to the Trips module of the AI section. Together with Trips, the domain has four modules.

| Module | Responsibility |
|---|---|
| `FriendsModule` | Friend requests by email, invite links, accepting, declining and removing. Owns `friendships` and `inviteLinks`. |
| `LendingModule` | Opens and closes items for lending, returns a friend's lent items, creates and answers borrow requests, checks the dates, and returns the items that are lent out in a date range. Owns `lendingItems` and `borrowRequests`, and is the only module that writes the `lending` field of an item. |
| `NotificationsModule` | Creates notifications from events, serves the list and the unread count. Owns `notifications`. Includes `NotificationsScheduler`, a daily job (NestJS Schedule, 08:00 Israel time) that creates the trip reminders, the return reminders, the forecast notifications and the notifications that the weather is back. The weekly reminders about unworn items (Rom) are sent through this module too. |
| `TripsModule` (AI section) | Calls `LendingModule` to get friend suggestions for a missing entry, and to find the items the user has lent out during a trip. Calls the outfit engine of the recommendations module (Roei) to build the looks of a trip. |

Each module reads items straight from the `items` collection. In this domain only `LendingModule` writes to it, and only the `lending` field. Apart from the shared notifications service, no module calls the code of another domain, with one exception: the Trips module uses the `TripLooksService` that the recommendations module exports, through the contract in the AI section.

### Rules every endpoint follows

- The server takes `userId` from the JWT and never from the request.
- A user can see a friend's item only if the two are friends **and** the item has a row in `lendingItems`. This check is made in one place, `LendingModule`, and every endpoint that returns a friend's data uses it.
- A user can answer a borrow request only if they are its owner, and can cancel one only if they are its borrower.

## Notifications

Delivery is **inside the app**: the server stores the notification, and the app asks for the unread count every 60 seconds. This needs no push service and no extra account, which keeps the system within the team's zero-dependency approach. Push notifications are a possible later step and are not part of this specification.

| Type | Created when | For | Opens |
|---|---|---|---|
| `friend_request` | someone sends a friend request | the addressee | Friends |
| `friend_accepted` | a request is accepted | the requester | the new friend's closet |
| `borrow_request` | a friend requests an item | the owner | the request |
| `borrow_approved` | the owner approves | the borrower | the trip's packing list, or the request |
| `borrow_declined` | the owner declines, or closes the item | the borrower | the request |
| `return_reminder` | the morning after the end date, if the item is not returned | the owner and the borrower | the request |
| `trip_reminder` | 3 days before a trip with unpacked items | the trip's owner | the packing list |
| `forecast_available` | days that used average weather come within 16 days | the trip's owner | the packing list |
| `weather_restored` | the weather service answers again for a trip whose days used the season table | the trip's owner | the packing list |
| `unworn_items` | the weekly job of the usage tracking domain (Rom) finds unworn items | the item's owner | the "Unworn" list |

## Screens

The screens follow the team design standards (docs/design-standards.md). Interactive file: [mockups/sharing.html](mockups/sharing.html). The three trip screens (new trip, packing list, looks) are in the AI section.

| Trips | Friends | A friend's closet |
|---|---|---|
| ![Trips](mockups/screen-trips.png) | ![Friends](mockups/screen-friends.png) | ![A friend's closet](mockups/screen-friend-closet.png) |

| Borrow request | My items for lending | Notifications |
|---|---|---|
| ![Borrow request](mockups/screen-borrow-request.png) | ![My items for lending](mockups/screen-my-lending.png) | ![Notifications](mockups/screen-notifications.png) |

The screens follow scenario 2. Trips, Friends and Notifications show Noa's view on the morning three days before the Eilat trip, after Maya approved. A friend's closet and Borrow request show Noa's view when she sends the request, and "My items for lending" shows Maya's view before she approves it. The bell with the unread count is on the main screen of each tab (Trips, Friends, My items for lending); inner screens with a back button do not show it. The mockups use the team's five product photos, so the same photos stand for Noa's items and Maya's items. An item without a real photo (the denim jacket, the wool coat) is shown with a category icon.

## Server flows

```
POST /friends/requests { email }
  1. Find the user by exact email; check F-3 (self, friend, pending) and F-5 (20 a day)
  2. Save friendship (pending); create friend_request for the addressee

POST /friends/invite-links
  3. Create a code (22 random characters), valid 7 days, single use
POST /friends/invite-links/:code/accept
  4. Reject if expired or used; reject if it is the user's own link
  5. Save friendship (accepted, via link), mark the link used; create friend_accepted for the creator

PUT /lending/items/:itemId { open }
  6. Check the item belongs to the user
  7. open: add a row to lendingItems. closed: delete the row, decline the item's pending
     requests and create borrow_declined for each borrower

GET /friends/:userId/closet
  8. Check the friendship (403 if not), return only the items that have a row in lendingItems

POST /borrow-requests { itemId, startDate, endDate, message, tripId }
  9. Check: friends, item open, 1 to 30 days, no approved borrow of the item overlaps the dates
 10. Save the request (pending) with a copy of the item's name and photo; create borrow_request

PATCH /borrow-requests/:id { status }
 11. owner: approved | declined | returned. borrower: cancelled (only from pending)
 12. approved: check again that no approved borrow overlaps (409), then create borrow_approved
     declined: create borrow_declined. returned: free the item and clear its lending field
     When the loan starts, fill the item's lending field (lentTo, lentUntil)

GET /lending/lent-out?start&end
     Return the IDs of the user's items with an approved borrow that overlaps the dates

Daily job, 08:00
 13. trip_reminder for trips that start in 3 days with unpacked items
 14. return_reminder for approved borrows whose end date was yesterday
 15. forecast_available for trips with average days that are now within 16 days
     (the weather is looked up with the weather service of the AI section)
 16. weather_restored for upcoming trips with season days, when the weather service answers again
     (if it still does not answer, nothing is sent and the job tries again the next morning)
```

## API

All endpoints require a valid JWT (`Authorization: Bearer <token>`).

### Friends

| Method | Path | Request | Response | Errors |
|---|---|---|---|---|
| GET | `/friends` | | `{ friends, incoming, outgoing }` | |
| POST | `/friends/requests` | `{ email }` | `201` with the friendship | 404 no such user, 409 already friends or pending, 400 own email, 429 daily limit |
| PATCH | `/friends/requests/:id` | `{ status: "accepted" \| "declined" }` | the friendship | 403 not the addressee, 404 |
| DELETE | `/friends/:userId` | | `204` | 404 |
| POST | `/friends/invite-links` | | `{ url, expiresAt }` | |
| POST | `/friends/invite-links/:code/accept` | | the friendship | 404 unknown code, 410 expired or used, 400 own link |
| GET | `/friends/:userId/closet` | | the friend's items that are open for lending | 403 not friends |

### Lending and borrowing

| Method | Path | Request | Response | Errors |
|---|---|---|---|---|
| GET | `/lending/items` | | the user's items with `open` and the current borrow, if any | |
| PUT | `/lending/items/:itemId` | `{ open: boolean }` | the item | 404 not the user's item |
| GET | `/lending/lent-out` | `?start&end` | `{ itemIds }`, the user's items that are lent out in these dates | 400 invalid dates |
| POST | `/borrow-requests` | `{ itemId, startDate, endDate, message?, tripId? }` | `201` with the request | 400 validation, 403 not friends or item not open, 409 dates overlap an approved borrow |
| GET | `/borrow-requests` | `?role=incoming\|outgoing&status=` | the user's requests, newest first | |
| PATCH | `/borrow-requests/:id` | `{ status }` | the request | 403 not allowed for this user, 409 overlap or wrong current status |

### Notifications

| Method | Path | Request | Response | Errors |
|---|---|---|---|---|
| GET | `/notifications` | `?cursor` | up to 30 notifications, newest first, and the next cursor | |
| GET | `/notifications/unread-count` | | `{ count }` | |
| POST | `/notifications/read` | `{ ids }` or `{ all: true }` | `204` | |

The trip endpoints are in the AI section.

## Error handling

| Situation | What the user sees |
|---|---|
| Email not found | "We couldn't find a user with this email. Check the spelling, or invite them with a link." |
| Already friends, or a request is waiting | "You are already friends." / "A request is already waiting for an answer." |
| Invite link expired or already used | "This link is no longer valid. Ask for a new one." |
| The item was closed for lending before the request | "This item is no longer open for lending." |
| Dates overlap another borrow | "This item is lent to someone else on these dates." |
| Approving a request that now overlaps | "You approved another request for these dates." |
| The friend removed the user | The friend's closet disappears from the list. Open requests are cancelled. |
| Notifications cannot be loaded | The bell keeps the last known count, and the screen shows "We couldn't load notifications. Pull to refresh." |

## Privacy and security

- Friends see only items the owner opened for lending: no other item, no count of the closet, no photos of the rest and no wear history.
- A friend request is by **exact** email address. There is no search by name or prefix, so the user list cannot be browsed.
- An email address is shown only while a request is waiting for an answer: the sender's to the person who got the request, and the address the sender typed to the sender. The friends list and a friend's closet show only the name.
- An invite link is random, works once and expires after 7 days. It carries no user data.
- A user cannot read a friend's closet without an accepted friendship, even if they know the user's ID. The check is on the server.
- Friend requests are limited to 20 a day per user, to prevent spam.
- Removing a friend takes effect at once and cannot be undone by the other side.
- A borrow request stores only the item's name and photo link, and the dates. No contact details are exchanged: the handing over of the item is arranged by the friends themselves.

## Acceptance tests (examples)

| Input | Expected result |
|---|---|
| Noa sends a friend request to Maya's email | a `pending` friendship, and Maya gets a `friend_request` notification |
| Noa sends a second request to the same email | 409 |
| Dan opens Noa's invite link | a `accepted` friendship, the link is marked used |
| Dan opens the same link again, or a link older than 7 days | 410 |
| A user who is not a friend calls `GET /friends/:userId/closet` | 403 |
| Maya has 4 items open and 1 closed | Noa's view of Maya's closet returns exactly the 4 |
| Maya closes an item that has a pending request | the request is `declined`, and Noa gets `borrow_declined` |
| Noa requests the jacket for 24 to 26 December, and Maya approves | `approved`, Noa gets `borrow_approved`, her packing list shows "Borrowed from Maya" |
| A second friend requests the same jacket for 25 to 27 December, and Maya tries to approve | 409 |
| Maya marks the request "Returned" | the item is free for any dates again, and its `lending` field is `null` |
| `GET /lending/lent-out` for 25 December, while the jacket is lent for 24 to 26 December | the jacket's ID is in `itemIds` |
| The daily job runs twice in the same morning | no notification appears twice (N-4) |
| A trip starts in 3 days and 2 of 5 items are packed | one `trip_reminder` with "Packed 2 of 5" |

## Open points for the team

- **Lending.** The first version has a request, an answer and a return. Whether the app should also remind the owner is decided here as "yes, one reminder", and can be removed.
- **Notification delivery.** The first version is inside the app only. Push notifications would need an external service and are left out of this specification.

## References

1. NestJS, "Task scheduling" (cron jobs for the daily reminders). https://docs.nestjs.com/techniques/task-scheduling
2. NestJS, "Guards" (checking the friendship and the owner before a request). https://docs.nestjs.com/guards
3. MongoDB, "TTL indexes" (expiry of invite links). https://www.mongodb.com/docs/manual/core/index-ttl/
4. MongoDB, "Unique indexes" (one friendship per pair, one notification per event). https://www.mongodb.com/docs/manual/core/index-unique/
5. MDN, "Web Share API" (sharing the invite link with the phone's share sheet). https://developer.mozilla.org/en-US/docs/Web/API/Web_Share_API
