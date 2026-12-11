# Responsible AI at Nutrilogy

How the AI in Nutrilogy is designed: what it does, what it does not do and the rules we follow.

> **Status.** Nutrilogy is in development, with early access open. The service is not yet available to the public. This document describes how the product is designed and the rules we are building for. It is not a claim that every item is already in production, and it is not medical advice.

## What the AI does

Nutrilogy uses ten AI agents, each with one job:

1. **Documents:** reads discharge summaries, lab tests and medicines and builds a nutrition profile.
2. **Plate photos:** recognises dishes, portions and content from a photo, with local food in mind.
3. **Glucose:** connects to a glucose sensor and explains how each meal affects blood sugar.
4. **Meal planner:** builds a weekly menu inside the limits the dietitian approved.
5. **Cook:** writes recipes from what the person has and adapts favourite dishes.
6. **Shopping:** makes the shopping list and explains food labels from a photo.
7. **Daily coach:** talks about appetite, how the person feels and hard moments such as eating out.
8. **Food and medicines:** warns about known conflicts, such as grapefruit with some drugs, and sends the person to a doctor or pharmacist.
9. **Dietitian reports:** prepares a weekly report on meals, glucose, weight and what to discuss.
10. **Safety:** checks all advice against the person's diagnoses and limits and watches for signs of eating disorders.

The strongest AI models handle the clinical profile, the plans and every safety check. Lighter models handle simple everyday chat.

## What the AI does not do

- It never changes any medicine dose, insulin included.
- It never makes a diagnosis.
- It never pushes paid food brands. No brand can pay to appear in a menu.

## Who decides

A live dietitian sets the limits and approves them. The dietitian reviews the nutrition profile the AI builds, receives a weekly report and decides what changes. Medical decisions stay with the person's doctor and the dietitian. People always use Nutrilogy together with a dietitian.

## How we keep the AI honest and safe

- **A safety agent checks everything.** Every tip is checked against the person's diagnoses and the dietitian's limits before it is shown.
- **Honest estimates.** Photo portions can be wrong, so they are marked approximate and the person is asked to confirm or correct them.
- **Care around eating.** Constant counting can harm some people. The product watches for signs of eating disorders, offers gentler modes, and can switch counting off and bring in a specialist.

## Data and consent

Health data is special. EU data law (GDPR, Article 9) gives it extra protection. We plan to strip identifying details before outside AI models see data, and to host data in the EU.

The Nutrilogy website itself uses no cookies, no analytics and no third-party code. Its contact form only prepares an email in the visitor's own mail app, and we receive data only if the visitor sends that email. Please do not send medical records or test results through the website. See the [privacy policy](https://nutrilogy.info/privacy/).

## Rules we are building for

- **GDPR, Article 9:** special protection for health data, as described above.
- **EU Medical Device Regulation (Regulation 2017/745, MDR):** personal advice for a disease can make software a medical device. Nutrilogy has no CE marking. Before launch we will settle whether it is a medical device under the MDR.

## Contact

Questions, corrections or concerns about how the AI works: [info@nutrilogy.info](mailto:info@nutrilogy.info), or open an issue in this repository. Please never include real personal or medical data.

Website: [nutrilogy.info](https://nutrilogy.info)

## Licence

This document is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). The Nutrilogy name and logo are not covered by this licence; see [brand-assets](https://github.com/nutrilogyinfo/brand-assets).
