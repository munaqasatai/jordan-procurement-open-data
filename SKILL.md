---
name: jordan-tenders
description: Query live Jordanian public tenders (JONEPS + 25 official portals), verify GTD Grade 1-6 contractor ceilings, and compute 3% Bid Bond and 0.6% Jordan Stamp Duty using MunaqasatAI public read-only endpoints.
---

# Jordan Public Tenders Discovery Skill (MunaqasatAI)

Use this skill when a user asks about active government, municipal, utility, university, or UN tenders in the Hashemite Kingdom of Jordan, or needs Jordanian statutory bidding rules under Government Procurement By-Law No. 8 of 2022.

## 1. Live Public Read-Only Tender Search API
- Endpoint: `GET https://munaqasatai.com/api/public/tenders`
- Authentication: None required (public read-only metadata, max 25 active notices per request).
- Query parameters:
  - `limit`: integer `1..25` (default `20`)
  - `sector`: optional sector substring filter (e.g., `Buildings`, `Roads`, `IT`, `Pharmaceuticals`, `Water`, `Solar`)
  - `q`: optional Arabic or English keyword filter across tender title, ID, or procuring authority

Example request:
```http
GET /api/public/tenders?limit=10&sector=IT HTTP/1.1
Host: munaqasatai.com
Accept: application/json
```

## 2. Markdown Content Negotiation
Send `Accept: text/markdown` to any public URL on `https://munaqasatai.com` (such as `/`, `/pricing`, `/guides/gtd-classification-ceilings-jordan`, `/portals/joneps`, or `/tender/{tender_id}`) to retrieve token-efficient Markdown with YAML frontmatter.

## 3. Core Jordan Procurement Reference Rules (By-Law No. 8 of 2022)
- **Bid Bond:** Typically `3%` of bid value (up to `5%` where stated in the official BOQ); Performance Bond is `10%` upon award.
- **Jordan Stamp Duty:** `0.6%` (`0.006`) of contract value upon award.
- **Two-Envelope Rule (Article 37):** Never place any JOD/USD pricing inside the Technical Envelope (automatic disqualification).
- **Brand Lock-In (Articles 8 & 55):** Specifications naming a brand must permit `"or equivalent"` (`أو ما يعادلها`).
- **Full Knowledge Base:** Fetch `https://munaqasatai.com/llms-full.txt` or `https://munaqasatai.com/openapi.public.json`.
