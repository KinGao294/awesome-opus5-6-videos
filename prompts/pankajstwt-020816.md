# Opus 5.6 video by @pankajstwt

[Original post](https://x.com/pankajstwt/status/2135261289522020816)

- **Author:** [@pankajstwt](https://x.com/pankajstwt)
- **Followers:** 6285
- **Posted:** 2026-12-22 14:28 (北京时间)
- **Metrics:** 2659 views · 36 likes · 1 reposts · 38 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Page layouts, navigation, sample records and metrics are read from the frames; Next.js, the support CRM description and the roughly two-hour build come from the post. Behaviors not demonstrated on screen are inferred.

## 反推 prompt

~~~text
Build a complete customer support CRM in Next.js with TypeScript and Tailwind: polished, dense and calm, like a mature SaaS product. Use realistic, consistent mock data in a local store. The workspace is "Plotline Support", a help desk for a project-planning tool, powered by "ferry".

Design: white content on a very light grey sidebar, hairline borders, 8 to 12 px radii, almost no shadow. Small, tight sans typography (about 13 px), black primary buttons, grey secondary text. Color only carries meaning: blue open, green good, amber due soon, red breached, pale yellow for internal notes. Thin line icons, small avatars, tabular numbers.

Sidebar: workspace switcher, search with a keyboard shortcut, Dashboard, Inbox, Notification, Ticket, Knowledge Base, Customer, Forum, Report. Below: Conversation (Call, Side Conversation), Favorites, Pinned tickets, Add new, Help & Support, Settings. Collapsible, with unread badges.

Pages:
- Dashboard: "Good morning, Lucía", date range tabs, Export and New ticket. A shift-briefing banner, five KPI tiles with sparklines (open tickets, first reply, time to resolve, CSAT, SLA compliance), a created-versus-solved line chart with hover values, SLA-at-risk list, team workload table with load bars, and a channel-mix donut.
- Inbox: three panes. Conversation list with Mine, Unassigned and All plus channel filters; a chat thread with customer and agent bubbles, internal notes, typing indicator, suggested replies and composer; a customer panel with details, status, tags and suggested articles.
- Ticket detail: TC-192 "Production timeline won't export to PDF past 400 tasks", message timeline with attachment, Reply and Internal note tabs, macros, Draft with AI, and Solve button. Right rail: properties, SLA progress, linked engineering issue.
- Forum: topics with upvotes, filters, status badges, inline official reply, community health, idea pipeline and top contributors.
- Usable, equally finished pages for notifications, knowledge base, customers and reports.

Make it work: status, assignee and priority changes, sending replies, solving, pinning, voting, filtering and search must update everywhere at once. The same customer, ticket and SLA countdown should match on every page. Add a command palette, keyboard navigation, hover and focus states, empty and loading states.

Motion: quick and quiet, 120 to 200 ms. Tiles count up once, charts draw in, panels slide slightly, votes tick. Page changes feel instant. Check every page for overflow, misalignment and dead buttons before finishing.
~~~
