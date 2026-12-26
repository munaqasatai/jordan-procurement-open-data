# Jordan Public Procurement Open Data & AI Agent Skills (MunaqasatAI)

Open CC BY 4.0 datasets, OpenAPI 3.1 discovery specifications, and AI Agent Skills for public tenders in the Hashemite Kingdom of Jordan, published by **[MunaqasatAI](https://munaqasatai.com/?lang=en)** (Amman, Jordan).

## Methodology & Revision Note
The November 2026 CSV snapshot is preserved as an immutable pre-v12.2 historical baseline (prior to title-blind sector classification and synthetic-deadline removal). Clean monthly 5-country benchmark datasets under the verified v12.2+ pipeline begin with the January 2027 release.

## Included Resources
- **Monthly Jordan Procurement Reports:** [Live Archive](https://munaqasatai.com/reports?lang=en) | [November 2026 Report (EN)](https://munaqasatai.com/reports/jordan-tenders-november-2026?lang=en) | [Arabic Report (AR)](https://munaqasatai.com/reports/jordan-tenders-november-2026?lang=ar)
- **Open Datasets (`datasets/`):** Machine-readable JSON & CSV market aggregates (sector share, top procuring authorities, non-pharma `-02` re-bid rates, budget tiers, and bid preparation windows).
- **AI Agent Skill (`SKILL.md`):** Structured instructions for querying `GET https://munaqasatai.com/api/public/tenders` and applying Jordan By-Law No. 8 of 2022 & GTD Grades 1–6 rules.
- **OpenAPI 3.1 Spec (`openapi.public.json`):** Live public read-only tender feed schema.

## License & Attribution
Datasets and reports are licensed under **CC BY 4.0** — free to cite, republish, and analyze with attribution linking to `https://munaqasatai.com`.
