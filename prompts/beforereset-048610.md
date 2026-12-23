# Opus 5.6 video by @BeforeReset

[Original post](https://x.com/BeforeReset/status/2135267277847048610)

- **Author:** [@BeforeReset](https://x.com/BeforeReset)
- **Followers:** 1
- **Posted:** 2026-12-22 14:52 (北京时间)
- **Metrics:** 4 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The audit task and the Opus 5.5 / 5.6 comparison come from the post; the report layout, key graphics and wording come from the frames. This reconstructs the Opus 5.6 report page, and the video's colored title bars and zoom highlights are treated as the author's editing.

## 反推 prompt

~~~text
Audit every Chrome extension installed on this computer, across all my Chrome profiles, and tell me which ones to remove. I'm worried about suspicious permissions, malware and scams.

RESEARCH
- Read each extension's manifest: name, version, permissions, host access, manifest version, and which profiles contain it.
- Look up its public record: ownership changes, malware reports, store removals, lawsuits, last update date.
- Judge whether the access it asks for fits the job it does.
- Read only. Don't remove or change anything, and don't open files that also hold account data, cookies or passwords. Say plainly what you did not check, such as source code or whether an extension is switched on.

DELIVER one self-contained HTML report that a non-technical person can act on.

Visual idea: every extension is a key, because permissions are what it can unlock. The more access it has, the more teeth the key has. Color is the verdict: red = Remove, ochre = Review, green = Keep, grey = old leftovers.

Layout:
1. Slim header, "Chrome extension audit", with pill navigation: Summary, Access map, Extensions, Profiles.
2. Summary. Left: a very large condensed bold headline that states the answer in a few words, in the form "Remove three extensions. Rethink two.", then a short paragraph with the total count and an honest limitation note. Right: a list of the flagged extensions, each with a large horizontal key, its name, a small verdict tag and a one-sentence reason.
3. Below, a dark rail with one small key hanging for every installed extension, sorted by verdict, so the whole collection is visible at once.
4. Access map: a table of extension against website access and sensitive powers, using colored notched tags such as "Every site".
5. Details per extension: "What it can access" in plain language. Write "Attach Chrome's debugger to tabs: inspect and control pages, network traffic, clicks, and typing", not the bare permission name.
6. "Check it yourself": numbered steps for opening chrome://extensions, choosing Details and reading the Site access setting.

Style: pale grey-green background, near-black green text, condensed grotesque headings with a clean humanist sans for body, square bullets, thin rules, no generic stat cards. Hovering a key lifts it and shows the name; clicking jumps to its details. Responsive, keyboard accessible, readable without color alone.
~~~
