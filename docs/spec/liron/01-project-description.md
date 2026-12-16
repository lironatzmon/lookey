# 1. Project description

**Lookey** is a smart closet web application that helps people manage their personal wardrobe and decide what to wear, with almost no manual effort.

Most people own far more clothes than they actually wear. Every morning they spend time choosing an outfit, forget items they already own, buy things they do not need, and pack for trips from memory. Existing apps solve only one part of this: some keep a digital closet that the user must tag by hand, others give styling inspiration that ignores what the user really owns, and packing apps do not know the user's wardrobe at all. Lookey brings these needs together in one system built around the user's own clothes.

## How it works

1. **Build the closet.** The user takes or uploads a photo of an item, or simply describes it in a sentence ("navy cotton shirt with long sleeves, for the office"). An AI model identifies the item and fills in its details: category, colors, pattern, material, suitable weather and formality, plus free tags. The user can review and fix the tags, and the item is saved in a personal digital closet.
2. **Use the closet.** The user browses the closet, filters and searches it, edits or deletes items, and marks items as worn.
3. **Get help deciding.** A multi-agent recommendation engine suggests complete outfits (including shoes and accessories) for a given occasion and the current weather, using only items the user owns. The user can like outfits, and the system learns their taste over time.
4. **Plan and share.** The system builds a packing list for a trip from the user's closet, based on the destination, the number of days and the forecast. Users can share their closet with friends to borrow items, get inspiration or choose a gift.
5. **Track usage.** The system tracks what is worn, shows closet statistics and reminds the user about items they have not worn for a long time.

## Main capabilities

| Domain | What the user gets |
|---|---|
| Digital closet & users | Sign up and log in, closet view, edit and delete items, filter and search, add an item from a text description |
| Photo recognition & usage tracking | Add an item from a photo with automatic tags, "I wore it today", unworn-item reminders, closet statistics |
| Outfit recommendations | Outfit suggestions by occasion and weather, likes and taste learning |
| Packing & sharing | Smart packing list for a trip, closet sharing with friends, trip and sharing notifications |

## Use of AI, and keeping it affordable

The AI parts of Lookey are a vision model (recognizing an item from a photo), a language model (turning a text description into structured tags, and reasoning about outfits and packing), and a multi-agent workflow built with LangGraph that coordinates the recommendation steps. The planned model is Google **Gemini 3.5 Flash Lite** on its free tier.

Cost is a core design constraint. Lookey calls the AI **once, when an item is added**. The resulting description and tags are stored in the database, and from then on every feature (closet view, search, statistics, recommendations, packing) reads the item from the database. Recommendation and packing requests send only short text descriptions of items to the model, never images. This keeps the number of AI calls proportional to the number of items added, not to how often the app is used, and keeps the project within the free tier.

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

The project is built in stages. First the core: recognizing items, building the digital closet and the first version of outfit recommendations. Then the advanced features: packing lists, usage tracking and closet sharing. If time allows, we will add a personal avatar and gift recommendations for friends.
