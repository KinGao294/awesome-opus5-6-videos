# Opus 5.6 video by @antonioleivag

[Original post](https://x.com/antonioleivag/status/2135329379211243627)

- **Author:** [@antonioleivag](https://x.com/antonioleivag)
- **Followers:** 13564
- **Posted:** 2026-12-22 18:59 (北京时间)
- **Metrics:** 76 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The feature scenes, remote illustration and Spanish captions come from the frames; the post explains the Norwii N97s remote, the wish to replace its official software, and that both Astra 6.3 and Opus 5.6 worked on it. The Mac app internals are inferred.

## 反推 prompt

~~~text
I bought a Norwii N97s presentation remote and don't trust the vendor's software. Build me a small native macOS menu bar app that replaces it for this one device, then make a short 16:9 video in Spanish that shows what it does.

App:
- Detect the remote over USB, log what each button actually sends, and map short press, double press and hold. Don't guess codes: let me press each button and confirm.
- Draw on a transparent overlay above every app, on all displays, without stealing focus or moving the Mac's cursor.
- Features: next and previous slide; red dot pointer; zoom of the whole screen around the pointer while the button is held; pencil and eraser; a code line highlighter that snaps to lines of text; numbered step markers dropped one after another; a break timer with the return time.
- I teach and give talks about code, so suggest extra features only if they help with that.
- Everything runs locally, no network access, no analytics. Ask only for the permissions it needs and explain why.

Video:
- Near-black background. A rounded screen panel fills the left three quarters. On the right, a clean vector drawing of the dark grey remote: back, forward and a round pointer button on the front, pencil and eraser buttons on the side.
- Whenever a feature is used, the matching button lights up coral red and presses in at the same instant as the effect on screen.
- Below the panel, a bold white caption and one grey explanatory line.
- The panel shows a short Kotlin Compose snippet with line numbers and syntax colours in lilac, blue and mint.

Scenes:
1. "Explica código con un mando" / "Señala sin mover el cursor del Mac": a red dot glides along the code.
2. "Acerca toda la pantalla" / "Mientras mantienes el puntero": the screen zooms smoothly around the dot and returns on release.
3. Line highlighting, then drawing and erasing.
4. "Numera los pasos" / "Mantén el lápiz donde quieras dejar el siguiente": yellow circles 1, 2, 3 pop in beside three lines.
5. "Y toca descanso" / "Cuenta atrás con la hora de vuelta": a green ring counts down from 10:00 with "Volvemos a las 11:52".

Hold each scene long enough to read. Smooth easing, no flashy transitions, soft button clicks only.
~~~
