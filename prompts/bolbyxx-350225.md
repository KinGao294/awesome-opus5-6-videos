# Opus 5.6 video by @bolbyxx

[Original post](https://x.com/bolbyxx/status/2135297124342350225)

- **Author:** [@bolbyxx](https://x.com/bolbyxx)
- **Followers:** 185
- **Posted:** 2026-12-22 16:51 (北京时间)
- **Metrics:** 307 views · 10 likes · 1 reposts · 5 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The workflow of scanning mini charts, locking onto ETH, marking levels and projecting a path comes from the post and is visible on the filmed monitor. The technical design and rules are inferred; the projected prices are only what appeared on screen, not verified predictions.

## 反推 prompt

~~~text
Build a full-screen desktop web app called cryptoradars.xyz that shows Claude reading crypto charts and drawing its own scenario. Paper trading only, never real orders.

Look: near-black blue-grey trading terminal, thin borders, mint and hot-pink candles, cyan accents, small crisp sans text and frosted-glass popups. Header: radar logo and name on the left, current pair and status in the middle, "Claude Opus 5.6" with a coral starburst and a mint "Paper trading" pill on the right.

Run it as one automatic sequence:
1. Market scan. A 3 by 3 grid of live mini charts with volume. A blue scanning band sweeps each chart, a progress counter advances, and short tags appear such as "Pullback", "Range", "Rebound" and "Near day low".
2. Selection. The ETH / USD tile gets a bright cyan outline while the other eight dim. A glass card opens beneath it with 24h volume, day low, day high and "Reading price action". Step through several timeframes inside the tile.
3. Focus. The tile expands smoothly into a full 1m chart with Chart, Orders and History tabs, a drawing toolbar on the left and the price scale on the right. A small card reads "Analyzing ETH, checking swing points" with a progress bar.
4. Drawing. Annotate one item at a time, as if by hand: dots on swing points, a pink descending trendline, then labelled horizontal levels for Swing high, Resistance, Support and Day low with exact prices.
5. Projection. A dashed vertical line separates history from a shaded "Forecast" area. Three jagged paths extend from the last price: mint upward, lavender sideways, pink downward. Make the favoured path brighter and show the condition that would invalidate each one.
6. Paper order. A card shows direction, size, entry, stop loss and take profit, then "Submitting", then appears in Orders.

Calculate swings, levels and volume from actual OHLCV data through a public market feed, with recorded data as an offline fallback. The model receives the structured candles and returns validated JSON for levels, scenarios and reasoning. Never invent a price. Label the paths as scenarios, not predictions, and keep a history of how past ones turned out.

Animate with calm easing, about 25 seconds in total, with pause and replay. Text must stay readable when the monitor is filmed by hand from an angle.
~~~
