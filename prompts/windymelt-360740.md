# Opus 5.6 video by @windymelt

[Original post](https://x.com/windymelt/status/2135343213305360740)

- **Author:** [@windymelt](https://x.com/windymelt)
- **Followers:** 4178
- **Posted:** 2026-12-22 19:54 (北京时间)
- **Metrics:** 36 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Layout, code, track diagrams and captions are read from the frames. The post says the author wrote the content and left the animation entirely to Opus 5.6, with sound included; the sections between those visible are inferred.

## 反推 prompt

~~~text
Make an explainer video in Japanese about Railway Oriented Programming in Scala, showing how flatMap and map connect functions like pieces of railway track. I supply the explanation; you design and animate everything. 16:9, rendered from code.

Visual system: strict and minimal, like a printed technical manual. Warm light grey background (#E5E1DB or close), black text, one crimson accent used only for the thing being explained. Clean Japanese gothic for prose, monospaced font for code. No gradients, no shadows, no decoration.

Fixed layout on every screen:
- top left: section number in a black circle, section title, and below it the type signature, e.g. "findCard: User => Option[Card]" with the container type in crimson
- top right: the short Scala program, the current line turning crimson
- middle: the railway diagram
- bottom: a thin rule and one caption sentence

Diagram: white boxes with thin black borders for findUser("sato"), findCard(user), findBook(card) and book.title, joined by top-view track with two rails and sleepers. The value travels along the rails as a small black tag with white monospaced text, such as Option[User] or Book. flatMap and map are tall crimson frames placed over the joints, labelled above, with the bound variable name below.

Sections:
1. Without for: plain assignments. The tag Option[User] runs into a crimson barrier marked User, the rails break apart with gaps, and "Found: Option[User] Required: User" appears. Caption: the types do not match, so the track does not connect.
2. Option: the frames drop in and close the gaps. A lower track appears for None, with a switch curving down inside each frame.
3. Either: the same two-line track, the lower line carrying the error value. Show one successful run and one run that switches down at a joint and coasts past everything else to the end.
4. Two more container types with the same diagram, changing only what the frames do inside.
5. IO (Cats Effect): a single track. Nothing moves until a black tag program.unsafeRunSync() is pressed; then each station waits for the previous one to finish.
6. Summary: a nearly empty page. "つなぎ方の規格" on the left, then "モナド" in crimson. Caption: this standard for connecting track is called a monad.

Motion: precise and calm. Rails draw themselves, tags move at constant speed and stop exactly at boxes, frames slide in with a short ease. Keep the diagram in the same position from section to section so the viewer sees only what changed. Sound: a light click when rails connect, a soft rolling noise while a tag moves, a dull thud at the barrier.
~~~
