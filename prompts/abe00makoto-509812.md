# Opus 5.6 video by @abe00makoto

[Original post](https://x.com/abe00makoto/status/2135348017448509812)

- **Author:** [@abe00makoto](https://x.com/abe00makoto)
- **Followers:** 582
- **Posted:** 2026-12-22 20:13 (北京时间)
- **Metrics:** 33 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The menu text, blue car, farm course and race HUD are visible in the frames, filmed from a real TV; the 2018 television, adb connection and lack of a game console come from the post. The build approach and performance limits are inferred.

## 反推 prompt

~~~text
My parents' old television from 2018 runs Android TV and is connected to this computer through adb. There is no game console. Make a 3D racing game that runs directly on the TV and is played with its normal remote control, then install and launch it.

First inspect the device through adb: Android version, CPU, GPU, memory, resolution and the key codes sent by the remote. Design for that weak hardware. Build a small native app with OpenGL ES, or a WebView version only if it proves fast enough. Do not alter system settings or remove anything on the TV.

Game: a bright arcade racer in Japanese that children and grandparents can play at once.
- Courses, first one "みのり田園": wide road through golden rice fields and green hills, rounded low-poly trees in green and autumn red, dark pines, power poles, farmhouses, red-white kerbs, blue guardrails, yellow chevron signs, blue sky with flat white clouds
- Cars, first one "つばめ": a glossy cobalt blue sports car with white center stripe, rear wing, twin exhausts and red tail lights, easy to handle. Give the others clearly different shapes and colors
- six cars per race, three laps, a medal for the top three
- difficulty and game mode options, including solo time trial

Remote controls: left and right steer, acceleration is automatic, the center 決定 button uses one of three boost charges, down brakes and starts a drift. Hold a drift to refill boost. Back pauses. Allow for input delay with gentle steering assistance.

Menu "コースと くるま": a dark navy panel at the left with four large rows for course, car, speed and mode, each with a bold name and a friendly one-line description. The selected row is bright red with arrows, the start button is yellow "決定で スタート". The chosen car stands on the track at the right.

Race HUD: thick rounded white type on slanted navy tabs, readable from three meters. Position "5位" top left, lap and yellow lap time top right, a white track outline with colored dots at the lower left, large speed in km/h at the lower right with three pink boost bars above. The speed turns orange while drifting or boosting.

Feel: low chase camera that swings out in a drift, body roll, tire smoke, skid marks, wind lines and a wider view on boost, light bumping without harsh penalties, fair rivals that can be passed.

Performance: flat shading, baked light, simple blob shadows, few draw calls, dynamic resolution, a stable frame rate before extra detail. Keep the HUD inside TV overscan margins. Install over adb, test complete races on the television itself, read the logs and measured frame times, and fix problems until it runs smoothly.
~~~
