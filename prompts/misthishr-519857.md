# Opus 5.6 video by @misthiShr

[Original post](https://x.com/misthiShr/status/2135257255830519857)

- **Author:** [@misthiShr](https://x.com/misthiShr)
- **Followers:** 4296
- **Posted:** 2026-12-22 14:12 (北京时间)
- **Metrics:** 374 views · 10 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The checklist, status lines, model label and MySQL details come from the frames; the "~6 weeks" estimate comes from the post. This is a screen recording of a coding task, so the prompt reconstructs the engineering request; the stack beyond Node and MySQL and the later phases are inferred.

## 反推 prompt

~~~text
Rebuild my existing web application as a modern project, working directly in this folder on my PC. The old code, the database schema and a migration plan are here. The live MySQL database has 29 tables and real users, so it must keep working throughout.

Start with this phase:
1. Read the old code, the schema and the plan. Tell me about anything that contradicts the plan.
2. Check the folder and confirm which versions of Node, Git and MySQL are installed.
3. Create the new project with two parts: an API and a website.
4. Map the existing MySQL structure, all 29 tables, including keys, relations and odd legacy columns. Do not rename or alter anything.
5. Build sign-in that accepts the existing passwords and respects existing roles. Do the API first, then the screens. Nobody should have to reset a password.
6. Test it end to end on a throwaway test database.
7. Check it against my own database only after I have put its details in .env.

Rules:
- Never write to my real database during development, and never print secrets or commit .env.
- If a setting is missing, stop with a message a non-developer can understand, naming the variable and where to put it.
- Cover wrong passwords, disabled users, each role's permissions and expired sessions in tests.
- Use separate ports for your test servers. When finished, stop only the ones you started and confirm mine are still running.
- Make small commits with clear messages.

Keep a live checklist. Mark items done only once verified, show which one is in progress, and give a one-line plain-language status of what you are doing now. Work through the whole phase without asking me about routine decisions; pause only for something destructive or for information you cannot find.

At the end, summarise what works, how you tested it, what is still unverified, and what the next phase should be.
~~~
