# Opus 5.6 video by @omaroubari_

[Original post](https://x.com/omaroubari_/status/2135306133069869400)

- **Author:** [@omaroubari_](https://x.com/omaroubari_)
- **Followers:** 786
- **Posted:** 2026-12-22 17:27 (北京时间)
- **Metrics:** 39 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Table contents, layout, Storybook setting and expand/collapse behaviour are read from the frames; the post describes it as a related-records progressive disclosure component for an ERP. Accessibility details and the stack are assumptions.

## 反推 prompt

~~~text
Design and build a "related records" progressive disclosure component for a modern ERP system. React + TypeScript, shown as a Storybook story named Patterns / Record details / Related records / Nested, with toolbar toggles for light/dark and LTR/RTL.

The problem: users need to drill from projects to contracts to invoices without leaving the page or losing their place. Solve it with one nested table, not modals or separate pages.

Level 1, Projects. Columns: Project, Project manager, Contracts, Budget.
- Riyadh warehouse expansion, Sara Ali, 3, SAR 1,250,000.00
- Jeddah distribution and logistics center fit-out, Omar Salem, 1, SAR 840,000.00
- Dammam branch renovation, Noura Ahmed, 0, SAR 430,000.00

Level 2, Contracts, opens directly under its project. Columns: Contract ID, Contractor, Expires, Invoices, Contract value.
- CT-1042, Rawafid General Contracting Company, 30 Jun 2027, 3, SAR 720,000.00
- CT-1057, Horizon Electrical, 31 Aug 2027, 1, SAR 260,000.00
- CT-1068, Modern Cooling Systems, 30 Sept 2027, 0, SAR 170,000.00

Level 3, Invoices, opens under its contract. Columns: Invoice ID, Issued, Due date, Payment status, Amount. Status is a small tinted pill: Paid green, Overdue pink-red, Pending amber. Example: INV-8041, 15 Nov 2026, 15 Dec 2026, Overdue, SAR 95,000.00. Invent matching contract data for Jeddah.

Interaction:
- The count itself is the control: a small bordered number button that toggles the related records. A zero is plain muted text and not clickable.
- Several branches can be open at once. The open count keeps a highlighted border.
- "Collapse all" at top right closes everything and is disabled when nothing is open.
- Rows expand and collapse with a quick height and fade transition, about 200 ms, pushing later rows down smoothly. Respect reduced motion.

Visual style: very quiet. Near-white background, one white rounded card with a hairline border, crisp grotesque sans, bold parent rows, small grey headers for child tables. Show depth with slight indentation and a pale green-grey tint, not heavy lines or tree icons. Right-align money with tabular figures, and keep amount and count columns aligned across levels.

Use real buttons with aria-expanded and descriptive labels, full keyboard support and visible focus. Then record a short demo: open Riyadh, open two contracts, open Jeddah, collapse all, reopen Riyadh.
~~~
