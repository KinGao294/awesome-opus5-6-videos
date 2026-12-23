# Opus 5.6 video by @kurabelab

[Original post](https://x.com/kurabelab/status/2135282165051228464)

- **Author:** [@kurabelab](https://x.com/kurabelab)
- **Followers:** 50
- **Posted:** 2026-12-22 15:51 (北京时间)
- **Metrics:** 27 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The table, columns, tabs, sample products and closing report come from the frames; the recount rule, blocked closing and CSV export are confirmed by the post, which says the author's own instructions are in a reply not reproduced here. The recount threshold is deduced from the visible rows.

## 反推 prompt

~~~text
Build a stocktaking count sheet for a small shop as a single HTML file that works offline. Interface in Japanese. Title: "棚卸し 数え表". No libraries, no login, and entries save automatically on the device.

Data: 30 sample products, 10 in each of three locations: 売場A, 売場B and 倉庫. Each has a name, unit price and book quantity, for example ボールペン 黒 0.5mm, 110円, 120. Include cheap and expensive items and large and small quantities.

Top area:
- A summary table with a row per location and a bold total row: 数え終わった品／全体, 減った分の金額, 増えた分の金額, 数え直しの残り.
- To its right, two jump buttons, "未入力 24品へ" and "数え直し 2品へ", with live counts. They move the focus to the next such item and become disabled with "なし" at zero.
- A large "締める" button under the note "未入力と数え直しが0品になると締められます。" It stays grey until both are zero.
- A small "最初の状態に戻す" button with confirmation.

Tabs for the three locations show progress, such as "売場A 6／10". The active tab is solid blue.

Main table columns: 商品名, 単価, 帳簿の数, 数えた数, 2回目の数, 差, 差の金額, 印.
- The moment a count is entered, show the difference and its value in yen, and update the summary.
- Matching or trivial differences are marked 済み. If the gap is about 5 percent or more of the book quantity, or worth 2,000 yen or more, highlight the row pale yellow, show a blue "数え直し" badge and open an input for a second count.
- The second count becomes the adopted number and the badge changes to an outlined "確認済み". Empty rows say 未入力.
- Enter moves to the next input. Accept full-width digits, reject negatives and decimals. A zero count is valid and different from blank.

Closing: pressing 締める opens "差のあった品の一覧" with the closing date and time, number of items with a difference, total decrease, total increase and net. List only items that differ, largest loss first, with the first count, second count and adopted number. Buttons: "数え表に戻って直す" and "CSVをダウンロード" (UTF-8 with BOM so Excel opens it correctly).

Design: a plain, trustworthy work tool. White background, thin grey rules, black text, a single strong blue, right-aligned tabular numbers, true minus signs and thousands separators. Rows compact enough for 10 items without scrolling on a laptop, with large tap targets on tablets. No cards, icons or decorative animation.

Test the full flow: enter all 30 items, trigger recounts, close, go back, correct one, close again, and check that the CSV totals match the screen.
~~~
