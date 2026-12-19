# Digital closet and users: screens and server

*Owner: Liron Atzmon · Domain: Digital Closet & Users · Jira: SCRUM-11*

> Where each part goes in the Moodle template, for the merge on 27.12:
>
> | Part of this file | Template section |
> |---|---|
> | Purpose, Functional requirements | 3. Functional Description / Requirements |
> | Server modules, Data model | 4. Architecture and 4.1 Each Module description |
> | Usage scenarios | 6.1 Usage Illustration |
> | Mockups | 6.2 Mockup |
> | Authentication, Archive (soft delete), Search and filter, Error handling, Privacy and security | 7. Server Side |
> | API | 7.1 API |
> | References | 8. References |

## Purpose

This module is the base of Lookey: it holds the user's account and their closet. Every other feature (photo recognition, outfit recommendations, packing lists, sharing) reads the items that are kept here. The module covers four things:

1. **Sign up and log in** with email and password, plus three short optional questions about the user's city, style and colors.
2. **Viewing the closet**: all items in a grid, with search, category chips and sorting.
3. **Filtering** by category, color, weather, style and "missing photo".
4. **Item details, editing and archiving** (soft delete with undo).

Adding items is covered separately: from text in SCRUM-10 (Liron) and from a photo in Rom's module. No screen in this module calls the AI.

## Usage scenarios

**Scenario 1: a new user.** Noa opens Lookey for the first time and taps "Sign up". She enters her name, email and a password; the password rules turn blue as she types. In the next three steps she picks "Tel Aviv", the styles "casual" and "smart casual", and marks black, white and navy as colors she likes and yellow as a color she avoids. She could skip each step. She lands in her empty closet and adds her first item with the "+" button.

**Scenario 2: finding something to wear on a cold day.** Dan opens "All items", taps the filter button and selects "Cold". The top of the filter sheet shows "Cold ×" and "Clear all", and the button reads "Show 3 items". He taps it and sees his wool coat, grey trousers and necklace.

**Scenario 3: fixing and removing an item.** Maya opens her navy t-shirt, taps "Edit", adds "Mild" to the weather and saves. A week later she gives the shirt away and taps the archive button. The item disappears from the closet, and a message "The t-shirt was moved to the archive · Undo" appears for 5 seconds. She does not tap Undo, so the item stays archived.

## Functional requirements

| ID | Requirement |
|---|---|
| U-1 | A user can sign up with name, email and password. The email must be unique. The password has at least 8 characters, with at least one letter and one number; the rules are shown live while typing. |
| U-2 | After sign up, three optional steps ask for city, preferred styles (one or more of `casual`, `smart-casual`, `formal`, `sport`) and liked / disliked colors. Each step can be skipped. The answers can be changed later from the profile tab, which reopens the same three screens. |
| U-3 | A user can log in with email and password and stays logged in for 7 days. A wrong email or password shows one general message, without saying which of the two was wrong. |
| U-4 | Every closet endpoint requires a valid login. A user can only see and change their own items. |
| C-1 | "All items" shows the user's active (not archived) items in a two-column grid: photo, favorite heart, name with a category icon, and "color · style". The number of items shown is visible. |
| C-2 | Items without a photo show a "Missing photo" placeholder with an "Add" button. |
| C-3 | The user can search by name, color, material or tag. Results update while typing. |
| C-4 | Category chips above the grid filter by one category. The user can sort by newest first (default), oldest first, or name. |
| C-5 | The filter sheet filters by any combination of categories, colors, weather, styles and "missing photo only". Within a group the values are combined with OR, and between groups with AND. |
| C-6 | The filter sheet shows the selected filters at the top as removable chips with "Clear all", and its main button shows the number of matching items before closing. |
| C-7 | The user can mark or unmark any item as a favorite with the heart. |
| C-8 | The item details screen shows every field of the item, its source (text or photo) and the date it was added. |
| C-9 | The user can edit the name, category, weather, style, material and photo of an item. Saving updates the database only, with no AI call. |
| C-10 | The user can move an item to the archive. It disappears from all screens at once and can be restored with "Undo" for 5 seconds. Archived items are kept in the database. |

## Architecture of this module

![Closet and users architecture](mockups/architecture-closet-users.png)

The client screens talk to three NestJS modules (Auth, Users, Items) over REST with JSON. Every request after log in carries the user's JWT. The server reads and writes two MongoDB collections, `users` and `items`. This module makes no AI calls and uses no external service, so it has no training data or data source to report; the items it shows were tagged once, when they were added (SCRUM-10 and Rom's photo flow).

## Data model

The module owns two MongoDB collections: `users` and `items`. The `items` collection uses the team's shared `ClothingItem` schema (docs/task-split.md, see also SCRUM-10).

### `users`

| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `name` | string | 1 to 40 characters |
| `email` | string | unique index, stored in lower case |
| `passwordHash` | string | Argon2id hash (OWASP recommended settings); the password itself is never stored |
| `city` | `{ name: string, lat: number, lon: number }` \| null | chosen from a fixed list of cities kept in the app, or the nearest one to the device location |
| `styles` | enum[] | `casual`, `smart-casual`, `formal`, `sport` (the same values as `formality` in `ClothingItem`) |
| `likedColors` | string[] | basic color names in English, the same names as `ClothingItem.colors` |
| `dislikedColors` | string[] | same |
| `createdAt` | Date | |

The profile fields use the same values as the item fields, so Roi's recommendations and Ron's packing list can use them without any mapping. Until the merge, each teammate uses a fixed test user with these fields, so nobody waits for this module.

### Additions to `items`

This module proposes two **optional** fields on top of the shared schema. Because they are optional, code that does not know them keeps working.

| Field | Type | Notes |
|---|---|---|
| `isFavorite` | boolean | default `false`; set by the heart |
| `deletedAt` | Date \| null | default `null`; set when the item is archived |

Indexes: `{ userId: 1, deletedAt: 1, createdAt: -1 }` for the closet grid, and `{ userId: 1, category: 1 }` for the category chips.

> Both fields need team confirmation at the merge, like the category list in SCRUM-10.

## Client screens and navigation

The client is a mobile-first React web app in Hebrew (right to left), built to the team design standards.

| Screen | Opened from | Main actions |
|---|---|---|
| Log in | app start, when there is no valid token | log in; go to sign up |
| Sign up (step 1 of 4) | "Sign up" link on log in | create the account; go to log in |
| Onboarding: city, styles, colors (steps 2 to 4) | right after sign up | choose or skip each step; finish to the home screen |
| All items | "All" link on the home screen, closet tab | search, category chips, sort, favorite, open an item, open the filter sheet |
| Filter sheet | filter button next to the search field | select filters, remove one or clear all, "Show N items" |
| Item details | tapping an item card | favorite, edit, move to archive (with undo) |
| Edit item | "Edit" on item details | change fields or photo, save, cancel |

The JWT is kept in the browser's local storage so the user stays logged in for 7 days, and is removed on log out or when the server answers 401. The closet list is reloaded from the server after every edit, archive or restore, so all screens show the same data.

## Server modules

| Sub-module | Responsibility |
|---|---|
| `AuthController` | `/auth/signup` and `/auth/login`. Validates the request bodies and returns a JWT. |
| `AuthService` | Hashes and checks passwords with Argon2id, signs JWTs, and limits failed logins. |
| `JwtAuthGuard` | Runs before every protected endpoint, checks the token and puts the `userId` on the request. |
| `UsersController` / `UsersService` | Reads and updates the profile: city, styles and colors. |
| `UsersRepository` | Reads and writes the `users` collection. |
| `ItemsController` | Closet endpoints: list with search / filter / sort, get one, edit, favorite, archive, restore. Shared with the add-item endpoints of SCRUM-10. |
| `ItemsService` | Builds the MongoDB query from the search and filter parameters and always adds `userId` and `deletedAt: null`. |
| `ItemsRepository` | Reads and writes the `items` collection. |

## Authentication

- **Sign up:** the server checks that the email is new, hashes the password with Argon2id and creates the user. It returns a JWT right away, so the onboarding steps are already logged in.
- **Log in:** the server finds the user by email and checks the password against the stored hash (`argon2.verify`). On success it returns a JWT.
- **Token:** a signed JWT (HS256) with the user's id, valid for 7 days. The client sends it in the `Authorization: Bearer` header. The signing secret is in the server's `.env` file.
- **Brute force protection:** after 5 failed logins for the same email within 15 minutes, further attempts get `429` until the 15 minutes pass.
- **Out of scope for the first version:** "Forgot password" (needs an email sending service) and Google login. Both are listed as future work.

## Search and filter

The closet is small (tens to a few hundred items), so search and filter run as one MongoDB query on the user's items:

- **Search** (`q`): a case-insensitive match on `name`, `colors`, `material` and `tags`. Hebrew and English both work, because the match is on the stored text.
- **Filter**: `category`, `colors`, `weather` and `formality` accept several values each (OR inside a group, AND between groups); `missingPhoto=true` returns items where `imageUrl` is null.
- **Sort**: `newest` (default), `oldest`, `name`.
- **Count**: the filter sheet calls the same endpoint with `countOnly=true` to show "Show N items" without loading the items.

## Archive (soft delete)

Archiving sets `deletedAt` to the current time instead of deleting the document. All closet queries exclude archived items. "Undo" calls the restore endpoint, which sets `deletedAt` back to `null`.

Why soft delete: an item may still appear in past data of other modules, such as Rom's "worn today" history and her usage statistics. Keeping the document means that history stays correct, and a mistaken delete can be undone.

## API

All endpoints except sign up and log in need `Authorization: Bearer <JWT>`. The server always takes `userId` from the token, never from the request.

| Method | Path | Request | Response | Errors |
|---|---|---|---|---|
| POST | `/auth/signup` | `{ name, email, password }` | `201 { token, user }` | 400 validation, 409 email already used |
| POST | `/auth/login` | `{ email, password }` | `{ token, user }` | 401 wrong email or password, 429 too many attempts |
| GET | `/users/me` | | `{ user }` (without `passwordHash`) | 401 |
| PATCH | `/users/me` | any of `{ name, city, styles, likedColors, dislikedColors }` | `{ user }` | 400 invalid values |
| GET | `/items` | query: `q`, `category`, `colors`, `weather`, `formality` (comma separated), `missingPhoto`, `sort`, `countOnly` | `{ items: ClothingItem[], total }` or `{ total }` | 400 invalid filter value |
| GET | `/items/:id` | | `ClothingItem` | 404 not found or not the user's |
| PATCH | `/items/:id` | any of `{ name, category, weather, formality, material, colors, pattern, tags, imageUrl }` | `ClothingItem` | 400 invalid values, 404 |
| PUT | `/items/:id/favorite` | `{ isFavorite: boolean }` | `ClothingItem` | 404 |
| DELETE | `/items/:id` | | `204` (sets `deletedAt`) | 404 |
| POST | `/items/:id/restore` | | `ClothingItem` | 404 |

Photo replacement in the edit screen uses `POST /items/image` from SCRUM-10, then `PATCH /items/:id` with the new `imageUrl`.

## Error handling

| Situation | What the user sees |
|---|---|
| Email already used at sign up | "This email already has an account." with a link to log in |
| Wrong email or password | "The email or password is incorrect." |
| Too many failed logins | "Too many attempts. Try again in 15 minutes." |
| Token expired | The app returns to the log in screen |
| Network error while saving an edit | The changes stay on screen with "We couldn't save. Try again." |
| No items match the search or filters | "We didn't find an item that matches" and a "Clear all" button |
| Empty closet | "Your closet is empty" with a button to the "+" menu |

## Privacy and security

- Passwords are stored only as Argon2id hashes. The API never returns `passwordHash`.
- Every item query includes the `userId` from the token, so a user cannot read or change another user's items by changing an id.
- The JWT secret is kept in `.env`, never in Git and never sent to the client.
- Request bodies are validated with class-validator DTOs; unknown fields are rejected.
- The profile (city, styles, colors) is used only inside Lookey for recommendations and packing lists.

## Acceptance tests (examples)

| Action | Expected result |
|---|---|
| Sign up with a password "closet7" | 400; the rule "8 characters" stays unmet on screen |
| Sign up with an email that exists | 409, nothing created |
| Log in with a wrong password 6 times in a row | the 6th attempt returns 429 |
| `GET /items?weather=cold` for the demo closet | the wool coat, the grey trousers and the necklace |
| `GET /items?q=navy` | the navy t-shirt |
| `GET /items?missingPhoto=true` | only the wool coat |
| `GET /items/:id` with another user's item id | 404 |
| `DELETE /items/:id`, then `GET /items` | the item is not in the list; it is still in the database with `deletedAt` set |
| `POST /items/:id/restore` | the item is back in `GET /items` |
| Edit the weather of an item | `PATCH` saves it; no request is made to the AI service |

## Mockups

All screens follow the team design standards (docs/design-standards.md) and the home screen design. The interactive files are in [mockups/](mockups/).

**Log in, sign up and onboarding** ([auth.html](mockups/auth.html), [onboarding.html](mockups/onboarding.html)): log in with a collage of closet items; sign up as step 1 of 4 with live password rules and a "Liron's closet" preview card that fills in with the name; then city (with a weather preview), styles (photo cards) and colors (liked / disliked). Each onboarding step can be skipped.

| Log in | Sign up | City | Styles | Colors |
|---|---|---|---|---|
| ![Log in](mockups/screen-login.png) | ![Sign up](mockups/screen-signup.png) | ![City](mockups/screen-onb-city.png) | ![Styles](mockups/screen-onb-style.png) | ![Colors](mockups/screen-onb-colors.png) |

**Closet** ([items.html](mockups/items.html), [filter.html](mockups/filter.html), [item.html](mockups/item.html)): all items with search, filter button, category chips, count and sort; the filter sheet with removable selected filters at the top; item details with attribute boxes, colors and "when to wear", and an edit screen where all choices fit on one screen.

| All items | Filter | Item details | Edit item |
|---|---|---|---|
| ![All items](mockups/screen-items.png) | ![Filter](mockups/screen-filter.png) | ![Item details](mockups/screen-item.png) | ![Edit item](mockups/screen-edit.png) |

## References

1. OWASP, "Password Storage Cheat Sheet" (Argon2id as the recommended password hashing algorithm). https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
2. IETF, RFC 7519, "JSON Web Token (JWT)". https://datatracker.ietf.org/doc/html/rfc7519
3. NestJS, "Authentication" (guards and JWT). https://docs.nestjs.com/security/authentication
4. NestJS, "Validation" (class-validator DTOs). https://docs.nestjs.com/techniques/validation
5. MongoDB, "Compound Indexes". https://www.mongodb.com/docs/manual/core/indexes/index-types/index-compound/
6. MDN, "Geolocation API" (the "My current location" button in onboarding). https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API
