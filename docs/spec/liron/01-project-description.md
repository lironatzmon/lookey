# 1. Project description

**Lookey** is a smart closet web application that helps people manage their personal wardrobe and decide what to wear, with almost no manual effort.

Most people own far more clothes than they actually wear. Every morning they spend time choosing an outfit, forget items they already own, buy things they do not need, and pack for trips from memory. Existing apps solve only one part of this: some keep a digital closet that the user must tag by hand, others give styling inspiration that ignores what the user really owns, and packing apps do not know the user's wardrobe at all. Lookey brings these needs together in one system built around the user's own clothes.

## How it works

1. **Build the closet.** The user takes or uploads a photo of an item, or simply describes it in a sentence ("navy cotton shirt with long sleeves, for the office"). An AI model identifies the item and fills in its details: category, colors, pattern, material, suitable weather and formality, plus free tags. The user can review and fix the tags, and the item is saved in a personal digital closet.
2. **Use the closet.** The user browses the closet, filters and searches it, edits or deletes items, and marks items as worn.
3. **Get help deciding.** A multi-agent recommendation engine suggests complete outfits (including shoes, bags and accessories) for a given occasion and the current weather, using only items the user owns. The user can like outfits, and the system learns their taste over time.
4. **Plan and share.** The system builds a packing list for a trip from the user's closet, based on the destination, the number of days and the forecast. Users can share their closet with friends to borrow items, get inspiration or choose a gift.
5. **Track usage.** The system tracks what is worn, shows closet statistics and reminds the user about items they have not worn for a long time.

## Main capabilities

| Domain | What the user gets |
|---|---|
| Digital closet & users | Sign up and log in, closet view, edit and delete items, filter and search, add an item from a text description |
| Photo recognition & usage tracking | Add an item from a photo with automatic tags, "I wore it today", unworn-item reminders, closet statistics |
| Outfit recommendations | Outfit suggestions by occasion and weather, likes and taste learning |
| Packing & sharing | Smart packing list for a trip, closet sharing with friends, trip and sharing notifications |

## Where AI is used

AI is not limited to recognizing clothes. It works in several places across the app:

| Feature | What the AI does | Input sent to the model |
|---|---|---|
| Add an item from a photo | A vision model identifies the item and fills in its category, colors, pattern, material, weather, formality and tags | The photo, once |
| Add an item from text | A language model turns a free-text description into the same structured fields | The description, once |
| Outfit recommendations | Several AI agents work together: one reads the weather forecast for the user's location, one picks matching items for the occasion and weather, and one checks the look and explains it. They also take the user's past likes into account | Weather data and the stored tags of the user's items (text only) |
| Smart packing list | The AI builds a packing list from the user's own closet, based on the destination, the number of days and the forecast there | Trip details, forecast and stored item tags (text only) |

The agents in the recommendation flow are coordinated with **LangGraph**, an open-source framework for building AI workflows as a graph of steps. Each step (an "agent") does one job, passes its result to the next one, and the graph decides what runs next. This lets us split a complex decision, such as building an outfit, into small, testable steps instead of one long prompt.

The AI model is Google **Gemini 3.5 Flash Lite** on its free tier, with **Gemma 4 31B** as a fallback when the daily quota is used up.

## Keeping AI affordable: analyze once, reuse forever

Cost is a core design constraint. Lookey calls the AI **once, when an item is added**:

1. **The photo is uploaded once** to file storage. The database keeps the item's image URL together with the description and tags that the AI produced.
2. **Showing the closet needs no AI.** When the app displays the closet, it simply loads each image from its stored URL, like any website shows a picture. The model is not involved.
3. **Every other feature reads from the database.** Search, filters, statistics, recommendations and packing all use the stored tags.
4. **Recommendations and packing send text only.** They send short text descriptions of the items to the model, never the images.

This keeps the number of AI calls proportional to the number of items added, not to how often the app is used, and keeps the project within the free tier.

## Target users

Anyone who wants to save time getting dressed and make better use of the clothes they already have: students and young professionals, people who travel often, and friends who like to share and borrow clothes.

## Technologies

- **Client:** React with TypeScript, a mobile-first responsive web app (Hebrew, right-to-left).
- **Server:** Node.js with NestJS, responsible for users, authorization and the business logic.
- **Database:** MongoDB, whose flexible documents fit clothing items with different attributes (a shoe and a coat do not share the same fields), usage history and sharing.
- **AI:** Gemini 3.5 Flash Lite (vision and language), orchestrated with LangGraph.
- **External services:** a weather API.
- **Tools:** Git and GitHub for source control, Jira for project management.

## Scope

The project is built in stages. First the core: recognizing items, building the digital closet and the first version of outfit recommendations. Then the advanced features: packing lists, usage tracking and closet sharing. If time allows, we will add:

- **In-store check:** while shopping, the user photographs an item they are considering buying. The app analyzes the photo and tells them how well it fits with their existing closet: which of their items it matches, how many new outfits it creates, and whether they already own something very similar.
- A personal avatar.
- Gift recommendations for friends, based on their shared closet.
