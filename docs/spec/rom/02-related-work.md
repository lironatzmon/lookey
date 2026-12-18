# 2. Related Work

*Owner: Rom Nissim · Jira: SCRUM-18*

> This file is the whole of section 2 in the Moodle template. Product details were checked on each app's App Store page in December 2026; prices are in US dollars and may change.

Lookey sits between two kinds of existing work: **digital closet apps**, which already let people photograph and organize their clothes, and **research and technology for fashion AI**, which shows how clothes can be recognized and combined automatically. This section reviews both and explains what Lookey takes from them and where it is different.

## 2.1 Competing products

### Whering

A free digital closet from the UK. Users add items from a database of over 100 million products, from store websites or from their own photos, with automatic background removal. A "Dress Me" shuffle and a planner suggest outfits, and the planner takes the weather into account. Its strongest part is usage statistics: cost per wear, wear rate, most-worn pieces and repeats. It also has packing lists, and users can browse other people's closets. Some reviews note that its style and color guesses are sometimes wrong. The core app is free, with paid credit packs and an "Outfit Maker" add-on. [1]

### Acloset

A Korean app that calls itself an AI fashion assistant. Its AI recognizes items in any photo and removes the background, and an AI stylist gives daily outfit suggestions based on the weather, answers fashion questions and offers color and fit analysis. An outfit calendar tracks what is worn, with cost per wear and most-worn items, and there is a community for sharing outfits. It is free up to 100 items, and paid plans cost $3.99 to $24.99 a month. [2]

### Indyx

A closet app focused on organization and human styling. Items are added from photos, product links or forwarded shopping receipts, and the AI removes the background and tags category, subcategory and color. Outfits are built by hand on boards, and paid "Lookbook" bookings get outfits from human stylists. It has good analytics (wears, cost per wear, least recently worn) and generates packing lists from outfits. Closets can be shared with friends or made public. Free, with a $12.99 monthly membership for deeper insights. [3]

### Stylebook

One of the oldest closet apps, for iPhone and iPad only, sold for a one-time $4.99. Items are imported by the user, with AI background removal, and outfits are built on a free-form canvas or with a random shuffle. It offers an outfit calendar, packing lists and "Style Stats" (most and least worn, cost per wear), but no weather and no automatic tagging of item details. [4]

### Cladwell

An app that builds a "capsule" wardrobe and suggests a daily outfit from the user's own closet. When an item is added, the app recognizes and describes it, and the user can edit the details. Users log what they wore and see how much of their closet they use. Building the closet is free, but outfits, the stylist and the other advanced features need a subscription. [5]

### Comparison

| Feature | Whering | Acloset | Indyx | Stylebook | Cladwell | **Lookey** |
|---|---|---|---|---|---|---|
| AI tags item details from a photo | Partial | Yes | Yes (category, color) | No | Yes | **Yes: all fields in one call** |
| Add an item from a sentence of text | No | No | No | No | No | **Yes** |
| Outfit suggestions from your own closet | Shuffle and planner | AI stylist | Human stylists (paid) | Shuffle | Daily, paid | **AI agents, explained** |
| Suggestions use the weather | Yes | Yes | Not listed | No | Not listed | **Yes** |
| Learns from likes | Not listed | Not listed | Not listed | No | Not listed | **Yes** |
| Wear tracking and statistics | Yes | Yes | Yes | Yes | Yes | **Yes** |
| Reminders for unworn items | Not listed | Not listed | View only | View only | View only | **Yes, season-aware** |
| Packing list for a trip | Yes | Not listed | Yes, from outfits | Yes | No | **AI, from destination and forecast** |
| Share closet with friends | Browse others' closets | Community feed | Yes | By email or social | Share a card | **Yes, to borrow and gift** |
| Hebrew, right to left | No | No | No | No | No | **Yes** |
| Price | Free + add-ons | Free up to 100 items, then $3.99 to $24.99 a month | Free, $12.99 a month for insights | $4.99 once, iOS only | Free closet, paid outfits | **Free** |

"Not listed" means the App Store page does not mention the feature. "View only" means the app shows least-worn items but does not remind the user about them.

### What we learn from them, and where Lookey is different

The existing apps prove that people want a digital closet, and they set the baseline Lookey must meet: fast adding with a clean photo, wear statistics and cost per wear, and outfit suggestions from the user's own clothes. Their reviews also show the common weak points, which shape Lookey's design:

1. **Adding items is still work.** Most apps remove the background but leave many details to the user, or recognize only category and color. Lookey fills every field of the item in one AI call, marks the fields it is unsure about, and is the only app that can add an item from a short text description, for items that are not at hand.
2. **Suggestions feel random or cost money.** Shuffles ignore the occasion, and good suggestions are behind a subscription or a human stylist. Lookey's suggestions come from several AI agents that look at the occasion, the forecast and the user's past likes, and explain their choice.
3. **Statistics are shown but not acted on.** The apps show least-worn items, but none of those we checked reminds the user about them. Lookey sends a few weekly reminders and skips items that are out of season.
4. **Packing is manual.** Where packing lists exist, the user fills them from outfits. Lookey builds the list from the closet, the destination, the number of days and the forecast.
5. **No app supports Hebrew.** None of the five lists Hebrew among its languages. Lookey is built in Hebrew, right to left, from the start.
6. **AI cost.** Paid plans pay for repeated AI use. Lookey calls the AI once per item, when it is added, and every later feature reads the stored tags, so the whole app runs on a free tier.

## 2.2 Research and technologies

### Clothing recognition

The classic way to recognize clothes is to train a deep network on a large labeled dataset. **DeepFashion** [6] is the best known example: over 800,000 clothing images labeled with categories, attributes, landmarks and matching shop images, used to train a network that predicts clothing attributes and finds the same item in other photos. This approach is accurate, but it needs a large dataset, training hardware and a fixed list of labels.

Newer **vision-language models** remove the training step. **FashionCLIP** [7] adapts OpenAI's CLIP to fashion by training on product images and their text descriptions, and can then classify an item into any category described in words, with no task-specific training (zero-shot). General multimodal models such as **Google Gemini** [8] go further: they read a photo and answer with structured JSON that fills many fields at once.

**What Lookey uses:** a pretrained multimodal model (Gemini 3.5 Flash Lite) through its API, with a response schema, so one call returns the category, colors, pattern, material, weather, formality and tags, and a name in Hebrew. Lookey trains no model and needs no dataset. The trade-off is that the model can be wrong, which is why the user reviews every field before saving.

### Outfit recommendation

Research on outfit recommendation learns which items go together. Han et al. [9] treat an outfit as a sequence of items and train a bidirectional LSTM on 21,889 outfits from the Polyvore fashion website to predict which item fits the rest. Such models need a large set of good outfits and give no explanation for their choice.

**What Lookey uses:** instead of training a compatibility model, Lookey sends the stored text tags of the user's items to a language model, split into several small agents with **LangGraph** [10]: one reads the forecast, one picks items for the occasion and weather, and one checks the look and explains it. This needs no dataset, works with any closet, and can explain each outfit in words.

### Technologies

| Technology | Role in Lookey | Why it was chosen |
|---|---|---|
| Google Gemini API [8] | Recognizing items from photos and text, outfit and packing suggestions | Reads images and text, returns structured JSON, has a free tier |
| LangGraph [10] | Coordinating the recommendation agents | Builds AI workflows as a graph of small, testable steps |
| NestJS [11] | Server and REST API | Modular structure that fits the team's split into domains, built-in validation and scheduling |
| MongoDB [12] | Database for items, wear history, likes and sharing | Flexible documents for items with different attributes |
| React | Mobile-first web client in Hebrew | Widely used, and fits a right-to-left interface |

## References

1. Whering, "Whering: Your Digital Closet", App Store. https://apps.apple.com/us/app/id1519461680
2. Acloset, "Acloset - AI Fashion Assistant", App Store. https://apps.apple.com/us/app/acloset-ai-fashion-assistant/id1542311809
3. Indyx, "Indyx: Wardrobe & Outfit App", App Store. https://apps.apple.com/us/app/indyx-wardrobe-outfit-app/id1599179405
4. Stylebook, "Stylebook", App Store. https://apps.apple.com/us/app/stylebook/id335709058
5. Cladwell, "Cladwell", App Store. https://apps.apple.com/ca/app/cladwell/id1140550878
6. Z. Liu, P. Luo, S. Qiu, X. Wang and X. Tang, "DeepFashion: Powering Robust Clothes Recognition and Retrieval with Rich Annotations", CVPR 2016. https://openaccess.thecvf.com/content_cvpr_2016/html/Liu_DeepFashion_Powering_Robust_CVPR_2016_paper.html
7. P. J. Chia, G. Attanasio, F. Bianchi, S. Terragni, A. R. Magalhães, D. Goncalves, C. Greco and J. Tagliabue, "Contrastive language and vision learning of general fashion concepts", Scientific Reports 12, 18958, 2022. https://arxiv.org/abs/2204.03972
8. Google, "Image understanding", Gemini API documentation. https://ai.google.dev/gemini-api/docs/image-understanding
9. X. Han, Z. Wu, Y.-G. Jiang and L. S. Davis, "Learning Fashion Compatibility with Bidirectional LSTMs", ACM Multimedia 2017. https://arxiv.org/abs/1707.05691
10. LangChain, "LangGraph overview". https://docs.langchain.com/oss/python/langgraph/overview
11. NestJS documentation. https://docs.nestjs.com/
12. MongoDB documentation. https://www.mongodb.com/docs/
