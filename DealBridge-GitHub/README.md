# DealBridge — Group 7

DealBridge is a lightweight prototype for helping small brands and content creators record the key terms of an influencer collaboration in one clear deal card.

The project is based on Group 7's FIE1 mid-semester research on **verbal agreements in influencer marketing**. The research found that the three interviewees relied on verbal arrangements and all saw value in writing down the basics, while one brand owner specifically worried that formal contracts could make collaborations feel complicated.

## Run locally

No installation, framework, or build step is required.

1. Download or clone this repository.
2. Open `index.html` in Chrome, Edge, Firefox, or Safari.

## Current prototype features

- Five-step guided deal creation flow
- Brand, creator and campaign details
- Specific deliverables and delivery deadline
- Compensation type: money, free products/product exchange, mixed, or other
- Amount/product details and payment or handover timing
- Creative direction: brand-directed, creator freedom, or a mix
- Content approval process and usage rights
- Optional success measures such as sales, reach or engagement
- Changes/cancellation arrangements
- Review screen, downloadable text summary and print/Save as PDF

## How the research informed the design

See [`research/design-decisions.md`](research/design-decisions.md) for the links between interview findings and prototype decisions. The original Group 7 slide deck is included in `research/` for reference.

## Project structure

```text
DealBridge-GitHub/
├── index.html                         # Current research-informed prototype (V3)
├── README.md
├── .gitignore
├── research/
│   ├── Group7-FIE1-Mid-Semester-Presentation.pptx
│   └── design-decisions.md
└── versions/
    ├── dealbridge-v1.html
    └── dealbridge-v2.html
```

## Important prototype limitations

This is a front-end demonstration only. It does not currently provide user accounts, cloud/database storage, sending/sharing between users, electronic signatures, identity verification, payment processing, or legally verified agreements. The generated deal card is a record of proposed terms, not legal advice or a substitute for a properly reviewed contract.

## Recommended next step: test before adding complexity

Test the flow with willing small-brand owners and creators. Ask each person to complete a realistic sample deal, observe where they hesitate, and record their feedback with permission. Do not claim that the concept is validated until testing has actually happened. Keep participant information private unless they explicitly agree to be identified.
