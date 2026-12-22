# Awesome Opus 5.6 Videos

Viral videos people made with **Claude Opus 5.6**, collected from X, each with a prompt: the creator's published one where it exists, otherwise one inferred from the video frames and labeled 反推 prompt.

This repo is inspired by the structure of [awesome-opus5-5-videos](https://github.com/yihui-dev/awesome-opus5-5-videos), but focuses on Opus 5.6 cases only. No third-party promo content.

- **353 video demo cases** in [data/videos.json](data/videos.json): the first 100 are sorted by views, and later hourly additions are appended after them
- Of the first 100: 13 with the creator's published prompt, 87 with a prompt inferred from the video frames
- Hourly additions on 2026-12-22: **50** new cases, **15** with the creator's published prompt, **35** with a prompt inferred from the video frames (反推 prompt)
- Later hourly addition on 2026-12-22: **203** new cases, **29** with the creator's published prompt, **174** with a prompt inferred from the video frames (反推 prompt)
- **353** prompt files in [prompts/](prompts/)
- Every inferred prompt is labeled **反推 prompt** (inferred from the video frames). It is not the creator's original text. In [data/videos.json](data/videos.json) these cases have `prompt_inferred: true`.
- Metrics pulled from the X public API on **2026-12-22** (Beijing time)
- The video files are stored in this repo under [`assets/videos/`](assets/videos/) as MP4 (H.264). In the sections below, each video plays directly on this page.

## Top cases

| # | Author | Case | Views | Posted (北京时间) | Prompt | Preview | Video |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| 1 | [@alexalbert__](https://x.com/alexalbert__) | [left: opus 4.5 (best model at the start of 2026) right: opus 5.6 (best model at ](https://x.com/alexalbert__/status/2135100921264971953) | 1,049,107 | 2026-12-22 03:51 | [Prompt](prompts/alexalbert__-971953.md) | [preview](https://pbs.twimg.com/amplify_video_thumb/2135099992872529920/img/_LqYJVkFGEHoAh66.jpg) | [video 1](assets/videos/01-alexalbert__-971953.mp4) · [video 2](assets/videos/01-alexalbert__-971953-2.mp4) |
| 2 | [@alexalbert__](https://x.com/alexalbert__) | [Racing sim Opus 5.6 one shot entirely in code is looking pretty good https://t.c](https://x.com/alexalbert__/status/2135115179168072052) | 570,356 | 2026-12-22 04:48 | [Prompt](prompts/alexalbert__-072052.md) | [preview](https://pbs.twimg.com/amplify_video_thumb/2135105535305523200/img/AJ4bSdBQu1zDJvat.jpg) | [video](assets/videos/02-alexalbert__-072052.mp4) |
| 3 | [@aura_uniiiii](https://x.com/aura_uniiiii) | [灰测 Opus 5.6 Xhigh one shot 出的龙！！ 在有限的提示词下，6.3 Astra 是真的赢了！！看来 GPT 是真的很有实力 不愧是我们 ](https://x.com/aura_uniiiii/status/2133194550382637326) | 54,624 | 2026-12-16 21:36 | [Prompt](prompts/aura_uniiiii-637326.md) | [preview](https://pbs.twimg.com/amplify_video_thumb/2133193015040856064/img/fyOHbMQd6Ronn90J.jpg) | [video](assets/videos/03-aura_uniiiii-637326.mp4) |
| 4 | [@athensxbt](https://x.com/athensxbt) | [people keep arguing about Astra 6.3 vs Opus 5.6 without ever testing them so i g](https://x.com/athensxbt/status/2134325367271829713) | 26,421 | 2026-12-20 00:29 | [Prompt](prompts/athensxbt-829713.md) | [preview](https://pbs.twimg.com/amplify_video_thumb/2134324578029600768/img/V6V1ZbgbHKHRjLw5.jpg) | [video](assets/videos/04-athensxbt-829713.mp4) |
| 5 | [@IryhaCodex](https://x.com/IryhaCodex) | [Wait… did I just get access to Opus 5.6? 🤯 I asked it to create an interactive ](https://x.com/IryhaCodex/status/2134037209393320218) | 1,841 | 2026-12-19 05:24 | [Prompt](prompts/iryhacodex-320218.md) | [preview](https://pbs.twimg.com/amplify_video_thumb/2134033617189756928/img/VUnGXh7lgooiC3dJ.jpg) | [video](assets/videos/05-iryhacodex-320218.mp4) |

## More cases

| # | Author | Case | Views | Prompt | Video |
| --- | --- | --- | ---: | --- | --- |
| 6 | [@studio_yebisu](https://x.com/studio_yebisu) | [Opus5.6 OneShot Music Video 普通に度肝抜かれましたわ。 AIが作ったミュージックビデオ史上、最もテーマ性が深くて](https://x.com/studio_yebisu/status/2135173872207204415) | 1,556 | [Prompt](prompts/studio_yebisu-204415.md) | [video](assets/videos/06-studio_yebisu-204415.mp4) |
| 7 | [@evgenia_vibes](https://x.com/evgenia_vibes) | [Opus 5.6 is one hour old and it already made 5.5 look like a PS2 game ](https://x.com/evgenia_vibes/status/2135107707115819052) | 1,048 | [Prompt](prompts/evgenia_vibes-819052.md) | [video](assets/videos/07-evgenia_vibes-819052.mp4) |
| 8 | [@athensxbt](https://x.com/athensxbt) | [ChatGPT 6.3 Astra just made Claude Opus 5.6 look like a f*cking PS1 ga](https://x.com/athensxbt/status/2133645075875819685) | 927 | [Prompt](prompts/athensxbt-819685.md) | [video](assets/videos/08-athensxbt-819685.mp4) |
| 9 | [@athensxbt](https://x.com/athensxbt) | [I asked ChatGPT-6.3 Astra and Opus 5.6 to grow a Christmas tree from a](https://x.com/athensxbt/status/2132913247372091699) | 811 | [Prompt](prompts/athensxbt-091699.md) | [video](assets/videos/09-athensxbt-091699.mp4) |
| 10 | [@tcballard](https://x.com/tcballard) | [Anthropic just dropped two new models. Which means it’s time for my co](https://x.com/tcballard/status/2135112462630576395) | 642 | [Prompt](prompts/tcballard-576395.md) | [video 1](assets/videos/10-tcballard-576395.mp4) · [video 2](assets/videos/10-tcballard-576395-2.mp4) · [video 3](assets/videos/10-tcballard-576395-3.mp4) |
| 11 | [@eefecs](https://x.com/eefecs) | [opus 5.6 medium one shot landing page süslü prompt defterini kapattık ](https://x.com/eefecs/status/2135112580427333670) | 97 | [Prompt](prompts/eefecs-333670.md) | [video](assets/videos/11-eefecs-333670.mp4) |
| 12 | [@zdz4vr](https://x.com/zdz4vr) | [你是说这个视频是Opus 5.6 代码一轮直出做出来的？？ 疯了，这个水雾与水滴，请告诉我不是真的 邪恶的公司，怎么把模型做的这么强，耗时1](https://x.com/zdz4vr/status/2135175230503195072) | 77 | [Prompt](prompts/zdz4vr-195072.md) | [video](assets/videos/12-zdz4vr-195072.mp4) |
| 13 | [@jun1228909](https://x.com/jun1228909) | [今度こそ Opus 5.6!!! さっきの動画は、間違えて Opus 名乗りのプロンプトを Sonnet に与えて作ったものでした…🙏 今](https://x.com/jun1228909/status/2135174255126126917) | 60 | [Prompt](prompts/jun1228909-126917.md) | [video 1](assets/videos/13-jun1228909-126917.mp4) · [video 2](assets/videos/13-jun1228909-126917-2.mp4) |

## Hourly additions

New Opus 5.6 video cases found after the first batch. Prompts are the creator's published text where it exists; the other 35 are inferred from the video frames and labeled 反推 prompt.

| # | Author | Case | Views | Posted (北京时间) | Prompt | Video |
| --- | --- | --- | ---: | --- | --- | --- |
| 101 | [@xQc_dailyy](https://x.com/xQc_dailyy) | [xQc tests Opus 5.6 vs Astra 6.3 by giving them the same prompt to make a Mouse](https://x.com/xQc_dailyy/status/2135212480498639228) | 61,097 | 2026-12-22 11:15 | [反推 prompt](prompts/xqc_dailyy-639228.md) | [video](assets/videos/101-xqc_dailyy-639228.mp4) |
| 102 | [@emollick](https://x.com/emollick) | [This series of hard science fiction space combat films, entirely generated in ](https://x.com/emollick/status/2135215799455383837) | 8,974 | 2026-12-22 11:28 | [反推 prompt](prompts/emollick-383837.md) | [video 1](assets/videos/102-emollick-383837.mp4) · [video 2](assets/videos/102-emollick-383837-2.mp4) · [video 3](assets/videos/102-emollick-383837-3.mp4) |
| 103 | [@EmperorYTA](https://x.com/EmperorYTA) | [one-shotted with opus 5.6 pt.2 https://t.co/JneL41IHnM https://t.co/xGGy9oBmuA](https://x.com/EmperorYTA/status/2135211998971355445) | 6,127 | 2026-12-22 11:13 | [反推 prompt](prompts/emperoryta-355445.md) | [video](assets/videos/103-emperoryta-355445.mp4) |
| 104 | [@ChrisGPT](https://x.com/ChrisGPT) | [I wanted to test Opus 5.6 on its how fast it could re create a GTA 6 screensho](https://x.com/ChrisGPT/status/2135212507333566910) | 3,328 | 2026-12-22 11:15 | [反推 prompt](prompts/chrisgpt-566910.md) | [video](assets/videos/104-chrisgpt-566910.mp4) |
| 105 | [@nayuengin](https://x.com/nayuengin) | [だんだん感覚麻痺ってきたな… Opus 5.6 に、物語つきの作品をBlenderで作って出してくださいって言っただけでもうこれよ。 物語の内容もモデリング](https://x.com/nayuengin/status/2135210108762341820) | 2,722 | 2026-12-22 11:05 | [Prompt (partial)](prompts/nayuengin-341820.md) | [video](assets/videos/105-nayuengin-341820.mp4) |
| 106 | [@spade3yasu](https://x.com/spade3yasu) | [ソフトクリームの物理挙動をベンチマーク兼ねてOpus5.6に改善してもらいました ソフトクリームの特徴的な造形、照り、陰影、とろけ具合などが改善されてより美](https://x.com/spade3yasu/status/2135211645937000746) | 1,602 | 2026-12-22 11:11 | [Prompt](prompts/spade3yasu-000746.md) | [video](assets/videos/106-spade3yasu-000746.mp4) |
| 107 | [@koziii](https://x.com/koziii) | [株価の点の中を1分で見せる。 いい会社なのに下がる日がある。 点の内側にあるのは 商品・お客・強み・利益。 点の外側にあるのは ほかの株・金利・原油・お金の](https://x.com/koziii/status/2135208715330478491) | 1,468 | 2026-12-22 11:00 | [反推 prompt](prompts/koziii-478491.md) | [video](assets/videos/107-koziii-478491.mp4) |
| 108 | [@Leo_Elory](https://x.com/Leo_Elory) | [I asked Opus 5.6 to build me a dark fantasy boss fight game 3 hours of work No](https://x.com/Leo_Elory/status/2135219553596743873) | 1,229 | 2026-12-22 11:43 | [反推 prompt](prompts/leo_elory-743873.md) | [video](assets/videos/108-leo_elory-743873.mp4) |
| 109 | [@ZryMiller](https://x.com/ZryMiller) | [WOW just WOW. I think its over guys. Opus 5.6 is it for 3D modeling at least. ](https://x.com/ZryMiller/status/2135213370483921091) | 1,082 | 2026-12-22 11:18 | [Prompt](prompts/zrymiller-921091.md) | [video](assets/videos/109-zrymiller-921091.mp4) |
| 110 | [@HeyGenComputer](https://x.com/HeyGenComputer) | [We told Claude Opus 5.6 to make GTA 6, but in the middle of a space war It bui](https://x.com/HeyGenComputer/status/2135210136524529869) | 842 | 2026-12-22 11:05 | [反推 prompt](prompts/heygencomputer-529869.md) | [video](assets/videos/110-heygencomputer-529869.mp4) |
| 111 | [@MinLiBuilds](https://x.com/MinLiBuilds) | [Opus 5.6 做动画有点封神了！ 同一个 Prompt，让 5.6 和 5.5 各做一条 15 秒动画，用一个圆串联瞳孔、唱片、月球、咖啡、空间站和黑洞](https://x.com/MinLiBuilds/status/2135213298199196023) | 837 | 2026-12-22 11:18 | [反推 prompt](prompts/minlibuilds-196023.md) | [video](assets/videos/111-minlibuilds-196023.mp4) |
| 112 | [@MaximLevoshin](https://x.com/MaximLevoshin) | [Holy shit, Opus 5.6 made a snowboarding game and I can't stop watching this ba](https://x.com/MaximLevoshin/status/2135216418526511345) | 803 | 2026-12-22 11:30 | [反推 prompt](prompts/maximlevoshin-511345.md) | [video](assets/videos/112-maximlevoshin-511345.mp4) |
| 113 | [@servasyy_ai](https://x.com/servasyy_ai) | [Claude Opus 5.6 写纯代码做 3D 到底有多离谱？ 我让刚发的 Opus 5.6（高思考档）直接加码，上古罗马斗兽场和罗马广场。 条件：0 外](https://x.com/servasyy_ai/status/2135215369724055619) | 720 | 2026-12-22 11:26 | [反推 prompt](prompts/servasyy_ai-055619.md) | [video](assets/videos/113-servasyy_ai-055619.mp4) |
| 114 | [@AI_masaou](https://x.com/AI_masaou) | [左上: Claude Sonnet 5.6 右上: Claude Opus 5.6 左下: Claude Opus 5.5 右下: GPT 6.3 Astr](https://x.com/AI_masaou/status/2135220609164697600) | 709 | 2026-12-22 11:47 | [反推 prompt](prompts/ai_masaou-697600.md) | [video](assets/videos/114-ai_masaou-697600.mp4) |
| 115 | [@gkisokay](https://x.com/gkisokay) | [A true one-prompt test for Astra 6.3 vs Opus 5.6. The goal is to map out the R](https://x.com/gkisokay/status/2135214115912286267) | 683 | 2026-12-22 11:21 | [反推 prompt](prompts/gkisokay-286267.md) | [video 1](assets/videos/115-gkisokay-286267.mp4) · [video 2](assets/videos/115-gkisokay-286267-2.mp4) |
| 116 | [@tkisrage](https://x.com/tkisrage) | [4 hrs 5 min 38 sec Opus 5.6 Max took that long to make this. I gave it a highl](https://x.com/tkisrage/status/2135217102537511298) | 614 | 2026-12-22 11:33 | [Prompt](prompts/tkisrage-511298.md) | [video](assets/videos/116-tkisrage-511298.mp4) |
| 117 | [@_conjone](https://x.com/_conjone) | [opus 5.6 deu one shot nisso beleza? https://t.co/tVKYJjDdPu](https://x.com/_conjone/status/2135209532150432107) | 577 | 2026-12-22 11:03 | [反推 prompt](prompts/_conjone-432107.md) | [video](assets/videos/117-_conjone-432107.mp4) |
| 118 | [@DaxiaZ92304](https://x.com/DaxiaZ92304) | [Fair enough. I've replaced the driver with a praying mantis. Opus 5.6 + Blende](https://x.com/DaxiaZ92304/status/2135216464164798934) | 554 | 2026-12-22 11:30 | [反推 prompt](prompts/daxiaz92304-798934.md) | [video](assets/videos/118-daxiaz92304-798934.mp4) |
| 119 | [@GosuCoder](https://x.com/GosuCoder) | [Okay so Opus 5.6 is freaking awesome fully with Opus 5.6 extra high. It used G](https://x.com/GosuCoder/status/2135208910369792393) | 421 | 2026-12-22 11:00 | [反推 prompt](prompts/gosucoder-792393.md) | [video](assets/videos/119-gosucoder-792393.mp4) |
| 120 | [@aura_uniiiii](https://x.com/aura_uniiiii) | [Blue Morpho collaborated with Opus 5.6 xhigh breathtaking visual effects pure ](https://x.com/aura_uniiiii/status/2135212773445640576) | 407 | 2026-12-22 11:16 | [Prompt](prompts/aura_uniiiii-640576.md) | [video](assets/videos/120-aura_uniiiii-640576.mp4) |
| 121 | [@openmys](https://x.com/openmys) | [WTF… Opus 5.6 is unreal. I gave it one lazy prompt: "build a cool infinite can](https://x.com/openmys/status/2135208909904453987) | 367 | 2026-12-22 11:00 | [Prompt](prompts/openmys-453987.md) | [video](assets/videos/121-openmys-453987.mp4) |
| 122 | [@ishiki_emo](https://x.com/ishiki_emo) | [Opus5.6(中)で「本気で、現代のメガデモ的なものを作ってください。フル3Dで」ってお願いして20分ちょっとで出来たもの。 Opusさんこんなに3Dの扱](https://x.com/ishiki_emo/status/2135209109452620054) | 365 | 2026-12-22 11:01 | [Prompt](prompts/ishiki_emo-620054.md) | [video](assets/videos/122-ishiki_emo-620054.mp4) |
| 123 | [@mycndota](https://x.com/mycndota) | [Claude opus 5.6 出来了，先体验了下视觉效果，做了一个一镜到底的《千里江山》画卷，接下来： 1、没有复杂提示词，没有进行打磨，就一句话； 2、](https://x.com/mycndota/status/2135215440595222538) | 165 | 2026-12-22 11:26 | [反推 prompt](prompts/mycndota-222538.md) | [video](assets/videos/123-mycndota-222538.mp4) |
| 124 | [@Leviwoyun](https://x.com/Leviwoyun) | [Opus 5.6 one-shot 测试, 《Break The Frame》 A hand-drawn comic mv https://t.co/Ehu](https://x.com/Leviwoyun/status/2135214859193290950) | 158 | 2026-12-22 11:24 | [反推 prompt](prompts/leviwoyun-290950.md) | [video](assets/videos/124-leviwoyun-290950.mp4) |
| 125 | [@Pluvio9yte](https://x.com/Pluvio9yte) | [发挥你的全部能力，制作一个介绍Opus5.6的视频，尽情展示，大家觉得效果如何 https://t.co/9oE1s81bKd](https://x.com/Pluvio9yte/status/2135222213804806656) | 1,922 | 2026-12-22 11:53 | [Prompt](prompts/pluvio9yte-806656.md) | [video](assets/videos/125-pluvio9yte-806656.mp4) |
| 126 | [@studio_yebisu](https://x.com/studio_yebisu) | [Kimi K3.2 Flash、Wokerにめっちゃいいわ！ 安すぎて「40体並べて殴る」使い方が成立してしまった。 この60秒ワンカットのThree.js](https://x.com/studio_yebisu/status/2135232298434126133) | 1,673 | 2026-12-22 12:33 | [反推 prompt](prompts/studio_yebisu-126133.md) | [video](assets/videos/126-studio_yebisu-126133.mp4) |
| 127 | [@banteg](https://x.com/banteg) | [claude opus 5.6 takes the crown on sokoban eval all 66 rooms in 59:07, first k](https://x.com/banteg/status/2135229636690800722) | 1,531 | 2026-12-22 12:23 | [反推 prompt](prompts/banteg-800722.md) | [video](assets/videos/127-banteg-800722.mp4) |
| 128 | [@clairevo](https://x.com/clairevo) | [a 🧵 of hype videos for all the BS I built with Opus 5.6, starting with World o](https://x.com/clairevo/status/2135223936979988600) | 1,266 | 2026-12-22 12:00 | [反推 prompt](prompts/clairevo-988600.md) | [video](assets/videos/128-clairevo-988600.mp4) |
| 129 | [@trevortombe](https://x.com/trevortombe) | [AI for teaching is getting better and better. Super impressed with Opus 5.6. I](https://x.com/trevortombe/status/2135227830611120276) | 914 | 2026-12-22 12:16 | [反推 prompt](prompts/trevortombe-120276.md) | [video](assets/videos/129-trevortombe-120276.mp4) |
| 130 | [@itsPolloAI](https://x.com/itsPolloAI) | [Claude Opus 5.6 vs GPT-6.3 Astra 🎬 Who’s the better AI director? Same idea. Sa](https://x.com/itsPolloAI/status/2135221932224336272) | 891 | 2026-12-22 11:52 | [Prompt](prompts/itspolloai-336272.md) | [video](assets/videos/130-itspolloai-336272.mp4) |
| 131 | [@Rasmic](https://x.com/Rasmic) | [one mega prompt with opus 5.6 xhigh built this game i legit was getting cooked](https://x.com/Rasmic/status/2135232441719611763) | 777 | 2026-12-22 12:34 | [反推 prompt](prompts/rasmic-611763.md) | [video](assets/videos/131-rasmic-611763.mp4) |
| 132 | [@kevin_t_ngo](https://x.com/kevin_t_ngo) | [opus 5.6 and fal were used to make this game demo, playable in the browser it'](https://x.com/kevin_t_ngo/status/2135235385257271552) | 758 | 2026-12-22 12:46 | [反推 prompt](prompts/kevin_t_ngo-271552.md) | [video](assets/videos/132-kevin_t_ngo-271552.mp4) |
| 133 | [@billtheinvestor](https://x.com/billtheinvestor) | [我们和AI真生活在同一个宇宙？ 我让Opus 5.6天马行空制作一个它觉得最能触动人类心灵的视频，于是它耗时约 2 小时 3 分钟，消耗约 887 万 to](https://x.com/billtheinvestor/status/2135226798866567519) | 631 | 2026-12-22 12:11 | [反推 prompt](prompts/billtheinvestor-567519.md) | [video](assets/videos/133-billtheinvestor-567519.mp4) |
| 134 | [@iEziz](https://x.com/iEziz) | [طلبت من نموذج كلود opus 5.6 ان يضع مراجعتي لفيلم الأوديسة في مقطع أنميشن قصير ](https://x.com/iEziz/status/2135226458259763390) | 629 | 2026-12-22 12:10 | [反推 prompt](prompts/ieziz-763390.md) | [video](assets/videos/134-ieziz-763390.mp4) |
| 135 | [@de_nier_ai](https://x.com/de_nier_ai) | [Opus5.6に、教室を作ってもらいました！ んー、これはもう、ささっと3Dアセットを自分で用意できちゃう時代がきましたね…エグぃ……😳 こちらはThree](https://x.com/de_nier_ai/status/2135226707762364726) | 510 | 2026-12-22 12:11 | [反推 prompt](prompts/de_nier_ai-364726.md) | [video](assets/videos/135-de_nier_ai-364726.mp4) |
| 136 | [@leo114119](https://x.com/leo114119) | [巅峰对比：Opus 5.6 vs GPT-6.3 Astra 生成的 3D 雨夜便利店！ 上面的 Opus 5.6 格局更大，把隔壁民居、斑马线、电线杆和躲](https://x.com/leo114119/status/2135227579908968857) | 474 | 2026-12-22 12:15 | [反推 prompt](prompts/leo114119-968857.md) | [video](assets/videos/136-leo114119-968857.mp4) |
| 137 | [@mukuarchives](https://x.com/mukuarchives) | [claude opus 5.6 is fucking insane i typed on my desk, just my fingers hitting ](https://x.com/mukuarchives/status/2135226955347943509) | 434 | 2026-12-22 12:12 | [反推 prompt](prompts/mukuarchives-943509.md) | [video](assets/videos/137-mukuarchives-943509.mp4) |
| 138 | [@eter_inquirer](https://x.com/eter_inquirer) | [2027 will be the year of video this is proof - made with Blender Opus 5.6 vs 5](https://x.com/eter_inquirer/status/2135226576602300484) | 405 | 2026-12-22 12:11 | [反推 prompt](prompts/eter_inquirer-300484.md) | [video](assets/videos/138-eter_inquirer-300484.mp4) |
| 139 | [@MianSasil9Raim](https://x.com/MianSasil9Raim) | [@AnthropicAI opus 5.6 은 혁명이다 그들의 기술이 너무 뛰어나 쥐줌마 야구게임이 만들어졌다 https://t.co/xBgsB](https://x.com/MianSasil9Raim/status/2135234561709941221) | 370 | 2026-12-22 12:42 | [反推 prompt](prompts/miansasil9raim-941221.md) | [video](assets/videos/139-miansasil9raim-941221.mp4) |
| 140 | [@0xtobiet_](https://x.com/0xtobiet_) | [gave Opus 5.6 a simple prompt to make a sailing pirate ship with real sea wave](https://x.com/0xtobiet_/status/2135237344240226717) | 342 | 2026-12-22 12:53 | [反推 prompt](prompts/0xtobiet_-226717.md) | [video](assets/videos/140-0xtobiet_-226717.mp4) |
| 141 | [@Kezzardrix](https://x.com/Kezzardrix) | [ベンチマークで、Astra6.3とOpus5.6とFable5.2に、ローカルのビート生成器とシンセとC++とGLSLを使い、陰鬱なIDMで這いつくばってる](https://x.com/Kezzardrix/status/2135231570697171348) | 298 | 2026-12-22 12:30 | [Prompt (partial)](prompts/kezzardrix-171348.md) | [video 1](assets/videos/141-kezzardrix-171348.mp4) · [video 2](assets/videos/141-kezzardrix-171348-2.mp4) · [video 3](assets/videos/141-kezzardrix-171348-3.mp4) |
| 142 | [@kabumaru555](https://x.com/kabumaru555) | [やべええええええええええええええ‼️ Opus 5.6に「風神録のMVをリメイクして」とだけ頼んだら、とんでもないものが出来上がった🔥 東方風神録「神さびた](https://x.com/kabumaru555/status/2135219526518346180) | 291 | 2026-12-22 11:43 | [Prompt](prompts/kabumaru555-346180.md) | [video](assets/videos/142-kabumaru555-346180.mp4) |
| 143 | [@aigeboku](https://x.com/aigeboku) | [Opus5.6でGTA風のゲームPR作らせたんだけどしゅごい😎笑 もちろんプレイできるyo！ まだ制作途中… https://t.co/K2QHPmZDOx](https://x.com/aigeboku/status/2135227008456286556) | 285 | 2026-12-22 12:12 | [反推 prompt](prompts/aigeboku-286556.md) | [video](assets/videos/143-aigeboku-286556.mp4) |
| 144 | [@kale243222](https://x.com/kale243222) | [Opus 5.6 确实猛，10 分钟就用纯代码搓出了这么一个 3D 空战游戏。 结果一看额度，直接干掉了我 12% 的 pro 周额度。 这还是在双倍额度的](https://x.com/kale243222/status/2135228304278147524) | 276 | 2026-12-22 12:17 | [反推 prompt](prompts/kale243222-147524.md) | [video](assets/videos/144-kale243222-147524.mp4) |
| 145 | [@soeda00078](https://x.com/soeda00078) | [ソニーのFEレンズ61本を 焦点距離順に並べた図解動画ができた 広角8mmから超望遠800mmまで 最後の一覧表は一時停止で見られます 作ったのはClaud](https://x.com/soeda00078/status/2135227426309550253) | 210 | 2026-12-22 12:14 | [反推 prompt](prompts/soeda00078-550253.md) | [video](assets/videos/145-soeda00078-550253.mp4) |
| 146 | [@oiharshit](https://x.com/oiharshit) | [Opus 5.6 is genuinely unreal You can literally one-shot mobile components like](https://x.com/oiharshit/status/2135232713632395650) | 190 | 2026-12-22 12:35 | [反推 prompt](prompts/oiharshit-395650.md) | [video](assets/videos/146-oiharshit-395650.mp4) |
| 147 | [@takamasa045](https://x.com/takamasa045) | [早速Claude Opus 5.6で、いつもの「安土桃山の城下町」プロンプトを試してみた。 HTMLとThree.jsだけで、鍛冶場・機織り・市場・茶室・商](https://x.com/takamasa045/status/2135229071487594686) | 189 | 2026-12-22 12:20 | [Prompt](prompts/takamasa045-594686.md) | [video](assets/videos/147-takamasa045-594686.mp4) |
| 148 | [@alexboge](https://x.com/alexboge) | [Prompt: Make a short film with sound, in one shot, no questions: "A dot. Make ](https://x.com/alexboge/status/2135227287167807586) | 184 | 2026-12-22 12:13 | [Prompt](prompts/alexboge-807586.md) | [video](assets/videos/148-alexboge-807586.mp4) |
| 149 | [@mgrczyk](https://x.com/mgrczyk) | [Opus 5.6 is excellent at spatial reasoning and making short form video For exa](https://x.com/mgrczyk/status/2135232698570678455) | 110 | 2026-12-22 12:35 | [Prompt](prompts/mgrczyk-678455.md) | [video](assets/videos/149-mgrczyk-678455.mp4) |
| 150 | [@kurabelab](https://x.com/kurabelab) | [お店やイベントのモニターに。Opus 5.6に1回頼んだら、3Dのスノードームが丸ごと動いた。 5,500粒の雪が舞って、屋根や木に積もる。逆さにすると天井](https://x.com/kurabelab/status/2135226694923592051) | 25 | 2026-12-22 12:11 | [Prompt](prompts/kurabelab-592051.md) | [video](assets/videos/150-kurabelab-592051.mp4) |

| 151 | [@odiz1347](https://x.com/odiz1347) | [One garden, three AI designs. I gave GPT-6.3 Astra, Claude Opus 5.6 and Sonnet 5](https://x.com/odiz1347/status/2135237644623990943) | 2 | 2026-12-22 12:54 | [反推 prompt](prompts/odiz1347-990943.md) | [video](assets/videos/151-odiz1347-990943.mp4) |
| 152 | [@himanshulabs](https://x.com/himanshulabs) | [I gave Claude Opus 5.6 one prompt: make a game that leaves people in awe. The su](https://x.com/himanshulabs/status/2135237719475577059) | 246 | 2026-12-22 12:55 | [Prompt](prompts/himanshulabs-577059.md) | [video](assets/videos/152-himanshulabs-577059.mp4) |
| 153 | [@ARTiV3RSE](https://x.com/ARTiV3RSE) | [Dashcam footage of a tornado by Opus 5.6 in Blender. One shot result🤯 https://t.](https://x.com/ARTiV3RSE/status/2135237883074101551) | 645 | 2026-12-22 12:55 | [反推 prompt](prompts/artiv3rse-101551.md) | [video](assets/videos/153-artiv3rse-101551.mp4) |
| 154 | [@praneelmkdir](https://x.com/praneelmkdir) | [i love this idea and had opus 5.6 expand it in a single prompt. heres what i got](https://x.com/praneelmkdir/status/2135237956235604193) | 57 | 2026-12-22 12:56 | [Prompt](prompts/praneelmkdir-604193.md) | [video](assets/videos/154-praneelmkdir-604193.mp4) |
| 155 | [@seaskyfor](https://x.com/seaskyfor) | [opus 5.6 三行提示词做出的4K 短片 只用了 8M token 切记要强调一下调用 ChatGPT 的生图工具 不然能把你的 额度烧穿 效果没那么好 提](https://x.com/seaskyfor/status/2135237978784247922) | 258 | 2026-12-22 12:56 | [反推 prompt](prompts/seaskyfor-247922.md) | [video](assets/videos/155-seaskyfor-247922.mp4) |
| 156 | [@tokenburnerhq](https://x.com/tokenburnerhq) | [Every part of this watch is Python. 343 parts. No downloaded models. No image te](https://x.com/tokenburnerhq/status/2135238365704343806) | 21 | 2026-12-22 12:57 | [反推 prompt](prompts/tokenburnerhq-343806.md) | [video](assets/videos/156-tokenburnerhq-343806.mp4) |
| 157 | [@Super_Nius](https://x.com/Super_Nius) | [🫪Claude Opus5.6貌似拉完了，还没GPT 6.2 Astra强啊 做了一个泰坦尼克号场景，要求3D建模还原整个泰坦尼克号场景，Opus5.6花了更长](https://x.com/Super_Nius/status/2135238417634251260) | 841 | 2026-12-22 12:58 | [反推 prompt](prompts/super_nius-251260.md) | [video](assets/videos/157-super_nius-251260.mp4) |
| 158 | [@morizou12011](https://x.com/morizou12011) | [opus5.6で多重影分身斬😅 https://t.co/7RFqu6csdT](https://x.com/morizou12011/status/2135238494041833894) | 42 | 2026-12-22 12:58 | [反推 prompt](prompts/morizou12011-833894.md) | [video](assets/videos/158-morizou12011-833894.mp4) |
| 159 | [@rickye55](https://x.com/rickye55) | [在最新的 catchlight-auto-rig 中，已经可以处理不完整的图层了，比如说少个眼睛少个手臂之类的。这个是在为“处理任意姿势的图片”打基础。 视频是](https://x.com/rickye55/status/2135238510475100507) | 94 | 2026-12-22 12:58 | [反推 prompt](prompts/rickye55-100507.md) | [video](assets/videos/159-rickye55-100507.mp4) |
| 160 | [@Untethered_X](https://x.com/Untethered_X) | [干了这么多年土木，今天终于轮到我当甲方了。 同一张施工图，发给两个“施工队”： Opus 5.6 和 GPT-6.3 Astra。 不交底，不指导，只验收。 结](https://x.com/Untethered_X/status/2135238814868381930) | 105 | 2026-12-22 12:59 | [反推 prompt](prompts/untethered_x-381930.md) | [video](assets/videos/160-untethered_x-381930.mp4) |
| 161 | [@matsutouya_](https://x.com/matsutouya_) | [Opus5.6で次作のiPhone予想作らせてみたけど、動画生成AI使わなくてもこれだけできるなら、ジャンルによってはいい動画作り放題だなー https://t](https://x.com/matsutouya_/status/2135238862838649040) | 148 | 2026-12-22 12:59 | [反推 prompt](prompts/matsutouya_-649040.md) | [video](assets/videos/161-matsutouya_-649040.mp4) |
| 162 | [@shenghouxuyao](https://x.com/shenghouxuyao) | [OpenAI GPT-6.3 Astra VS Claude Opus 5.6。 https://t.co/cvfOM0D1Bs](https://x.com/shenghouxuyao/status/2135238871772488029) | 59 | 2026-12-22 12:59 | [反推 prompt](prompts/shenghouxuyao-488029.md) | [video](assets/videos/162-shenghouxuyao-488029.mp4) |
| 163 | [@itsPolloAI](https://x.com/itsPolloAI) | [Claude Opus 5.6 vs. Claude Fable 5.2 🎬 Same idea. Same video model. Full creativ](https://x.com/itsPolloAI/status/2135238904160887255) | 872 | 2026-12-22 13:00 | [Prompt](prompts/itspolloai-887255.md) | [video](assets/videos/163-itspolloai-887255.mp4) |
| 164 | [@theBlurryface0](https://x.com/theBlurryface0) | [been using @phantom for a while now wanted to give something back so i made a sm](https://x.com/theBlurryface0/status/2135238905616294330) | 473 | 2026-12-22 13:00 | [反推 prompt](prompts/theblurryface0-294330.md) | [video](assets/videos/164-theblurryface0-294330.mp4) |
| 165 | [@erarslanarif1](https://x.com/erarslanarif1) | [Claude Opus 5.6 ve GPT-6.3 Astra'ya aynı promptu verdim: hayali bir müzik festiv](https://x.com/erarslanarif1/status/2135238913782337868) | 9 | 2026-12-22 13:00 | [Prompt](prompts/erarslanarif1-337868.md) | [video](assets/videos/165-erarslanarif1-337868.mp4) |
| 166 | [@robertiuoras](https://x.com/robertiuoras) | [Claude Opus 5.6 painted a 3D Tokyo ramen shop in code. 42.5 KB of zero-dependenc](https://x.com/robertiuoras/status/2135238934754099623) | 18 | 2026-12-22 13:00 | [反推 prompt](prompts/robertiuoras-099623.md) | [video](assets/videos/166-robertiuoras-099623.mp4) |
| 167 | [@MisbahSy](https://x.com/MisbahSy) | [asked opus 5.6 to make a 3D Builds artifact of the US Capitol comes back with an](https://x.com/MisbahSy/status/2135239194968756630) | 490 | 2026-12-22 13:01 | [反推 prompt](prompts/misbahsy-756630.md) | [video](assets/videos/167-misbahsy-756630.mp4) |
| 168 | [@Fibonacci_works](https://x.com/Fibonacci_works) | [Opus 5.6に「君がどれだけ優れてるか、動画にして」と頼んだ。 #ClaudeOpus56 #motiongraphics #ai https://t.co](https://x.com/Fibonacci_works/status/2135239195455275448) | 136 | 2026-12-22 13:01 | [Prompt](prompts/fibonacci_works-275448.md) | [video](assets/videos/168-fibonacci_works-275448.mp4) |
| 169 | [@Menmabw8w](https://x.com/Menmabw8w) | [Claude Opus 5.6で、鎌倉高校前の踏切つくらせてみた 江ノ電も踏切も海も、AIが書いたコードで動く3Dです。 地形は本物の地図データを使ってます。 ](https://x.com/Menmabw8w/status/2135239325688435042) | 5 | 2026-12-22 13:01 | [反推 prompt](prompts/menmabw8w-435042.md) | [video](assets/videos/169-menmabw8w-435042.mp4) |
| 170 | [@VP8rMIKOOB69272](https://x.com/VP8rMIKOOB69272) | [Opus5.6でこんなのできました！ Blenderで作った空の浮島を、子ぎつねで走って、飛んで、魔法で戦えるゲームです。 https://t.co/ujcDP](https://x.com/VP8rMIKOOB69272/status/2135239411348742438) | 75 | 2026-12-22 13:02 | [反推 prompt](prompts/vp8rmikoob69272-742438.md) | [video](assets/videos/170-vp8rmikoob69272-742438.mp4) |
| 171 | [@demorio_ai](https://x.com/demorio_ai) | [Opus5.6に全任せして動画作ってもらったらすごいもん出力された。 以下で構成されていて動画生成も画像生成も使っていない。 Python moderngl と](https://x.com/demorio_ai/status/2135239415207477334) | 31 | 2026-12-22 13:02 | [Prompt](prompts/demorio_ai-477334.md) | [video](assets/videos/171-demorio_ai-477334.mp4) |
| 172 | [@xiaozhang0218](https://x.com/xiaozhang0218) | [Opus 5.6 许愿式生成的游戏 感觉许愿还算成功了🤣🤣 我将全力 ALL in 许愿流派 https://t.co/6s4OWAxKZM https://t](https://x.com/xiaozhang0218/status/2135239517540073578) | 294 | 2026-12-22 13:02 | [反推 prompt](prompts/xiaozhang0218-073578.md) | [video](assets/videos/172-xiaozhang0218-073578.mp4) |
| 173 | [@chiero_piero](https://x.com/chiero_piero) | [この光の「5.6」、横に回るとツリーになります。 Claude Opus 5.6に、262個の光の位置を計算するコードを書いてもらいました。映像と音はこちらで制](https://x.com/chiero_piero/status/2135239535554658478) | 34 | 2026-12-22 13:02 | [反推 prompt](prompts/chiero_piero-658478.md) | [video](assets/videos/173-chiero_piero-658478.mp4) |
| 174 | [@arcticlangoor](https://x.com/arcticlangoor) | [asked Opus 5.6 for a page flip. it wrote a paper physics engine try it → https:/](https://x.com/arcticlangoor/status/2135239601572958395) | 73 | 2026-12-22 13:02 | [反推 prompt](prompts/arcticlangoor-958395.md) | [video](assets/videos/174-arcticlangoor-958395.mp4) |
| 175 | [@Camalov2008](https://x.com/Camalov2008) | [I Justtold Claude Opus 5.6: "Prove you're better than Astra 6.3." It did this. (](https://x.com/Camalov2008/status/2135239622070603830) | 96 | 2026-12-22 13:02 | [反推 prompt](prompts/camalov2008-603830.md) | [video](assets/videos/175-camalov2008-603830.mp4) |
| 176 | [@ztacts](https://x.com/ztacts) | [只用一行提示词，让Opus 5.6 生成游戏，纯属token用不完的自娱自乐。 “尽你所能，做一个最能展现你模型能力的网页游戏，全面超越Astra 6.3 在游](https://x.com/ztacts/status/2135239828237353133) | 22 | 2026-12-22 13:03 | [Prompt](prompts/ztacts-353133.md) | [video](assets/videos/176-ztacts-353133.mp4) |
| 177 | [@694rux](https://x.com/694rux) | [Opus 5.6、まじか… 「5.6でできることを盛り込んだ、みんなが見入るような2分の自己紹介動画を作って」と1回頼んだだけで、これが出てきた。 カメラ素材な](https://x.com/694rux/status/2135239902417875057) | 14 | 2026-12-22 13:03 | [Prompt](prompts/694rux-875057.md) | [video](assets/videos/177-694rux-875057.mp4) |
| 178 | [@HarveyVogelmann](https://x.com/HarveyVogelmann) | [Seeing my code as an interactive manga comic was not on my bingo card. Opus 5.6 ](https://x.com/HarveyVogelmann/status/2135240052229951599) | 198 | 2026-12-22 13:04 | [反推 prompt](prompts/harveyvogelmann-951599.md) | [video](assets/videos/178-harveyvogelmann-951599.mp4) |
| 179 | [@TokenGremlin](https://x.com/TokenGremlin) | [Opus 5.6 built this game from a single prompt in about 1 hour. A 3D cycling adve](https://x.com/TokenGremlin/status/2135240118151852128) | 3,752 | 2026-12-22 13:04 | [反推 prompt](prompts/tokengremlin-852128.md) | [video](assets/videos/179-tokengremlin-852128.mp4) |
| 180 | [@BeforeReset](https://x.com/BeforeReset) | [🔵 Astra 6.3 High vs 🟢 Opus 5.6 High! Mitosis simulation. Same prompt. Who did it](https://x.com/BeforeReset/status/2135240134711013780) | 12 | 2026-12-22 13:04 | [反推 prompt](prompts/beforereset-013780.md) | [video](assets/videos/180-beforereset-013780.mp4) |
| 181 | [@Endy102946](https://x.com/Endy102946) | [opus5.6の高で 「ロレックスの15秒程の宣伝動画を作って欲しい」 と頼んだらこのビデオが出来ました。 #Claude https://t.co/vZYfW](https://x.com/Endy102946/status/2135240213954007066) | 76 | 2026-12-22 13:05 | [Prompt](prompts/endy102946-007066.md) | [video](assets/videos/181-endy102946-007066.mp4) |
| 182 | [@Metagravity0](https://x.com/Metagravity0) | [this isn't Sora. this isn't Kling. this isn't Blender. Opus 5.6 wrote this entir](https://x.com/Metagravity0/status/2135240337845043674) | 404 | 2026-12-22 13:05 | [反推 prompt](prompts/metagravity0-043674.md) | [video](assets/videos/182-metagravity0-043674.mp4) |
| 183 | [@sho_engineer5](https://x.com/sho_engineer5) | [Opus 5.6でクリスマス祝ってみる🎄 https://t.co/H18hYtVqmP](https://x.com/sho_engineer5/status/2135240343193092451) | 2 | 2026-12-22 13:05 | [反推 prompt](prompts/sho_engineer5-092451.md) | [video](assets/videos/183-sho_engineer5-092451.mp4) |
| 184 | [@PokoMaron3](https://x.com/PokoMaron3) | [Opus5.6ぽんだし #AGI ＃個人開発 https://t.co/guRmsJfMd3](https://x.com/PokoMaron3/status/2135240361136234994) | 6 | 2026-12-22 13:05 | [反推 prompt](prompts/pokomaron3-234994.md) | [video](assets/videos/184-pokomaron3-234994.mp4) |
| 185 | [@a_real_society](https://x.com/a_real_society) | [Opus 5.6 is by far the best model I've ever seen on Zoidbench https://t.co/GrrWd](https://x.com/a_real_society/status/2135240369331913058) | 76 | 2026-12-22 13:05 | [反推 prompt](prompts/a_real_society-913058.md) | [video 1](assets/videos/185-a_real_society-913058.mp4) · [video 2](assets/videos/185-a_real_society-913058-2.mp4) |
| 186 | [@hepikochamu](https://x.com/hepikochamu) | [Opus5.6すご… https://t.co/angXyOn5aR](https://x.com/hepikochamu/status/2135240385660371420) | 29 | 2026-12-22 13:05 | [反推 prompt](prompts/hepikochamu-371420.md) | [video](assets/videos/186-hepikochamu-371420.mp4) |
| 187 | [@studio_veco](https://x.com/studio_veco) | [Opus5.6で作らせた自転車を漕ぐ柴犬 かんたんなプロンプトでこれできるのやばすぎる。 海外の方のプロンプトを参考にしました。 ギュッてるな〜。 https:](https://x.com/studio_veco/status/2135240486260805691) | 274 | 2026-12-22 13:06 | [反推 prompt](prompts/studio_veco-805691.md) | [video](assets/videos/187-studio_veco-805691.mp4) |
| 188 | [@NguyenH11967062](https://x.com/NguyenH11967062) | [Same prompt, two AIs: build a marble run. Write your own physics. 200 marbles, o](https://x.com/NguyenH11967062/status/2135240539503308899) | 5 | 2026-12-22 13:06 | [反推 prompt](prompts/nguyenh11967062-308899.md) | [video](assets/videos/188-nguyenh11967062-308899.mp4) |
| 189 | [@Web3Sadiia](https://x.com/Web3Sadiia) | [1 prompt. 3 AI models. 3 completely unique outcomes. Opus 5.6 Sonnet 5.6 GPT-6.3](https://x.com/Web3Sadiia/status/2135240665759990135) | 52 | 2026-12-22 13:07 | [反推 prompt](prompts/web3sadiia-990135.md) | [video](assets/videos/189-web3sadiia-990135.mp4) |
| 190 | [@jeffrey_DDD](https://x.com/jeffrey_DDD) | [我就对新出的 Claude Opus 5.6 打了一句：「你更新了新模型，来用视频给我展示一下这次的强大吧 啊哈哈」 大约 40 分钟后，它交给我这支 46 秒](https://x.com/jeffrey_DDD/status/2135240683715964932) | 28 | 2026-12-22 13:07 | [Prompt](prompts/jeffrey_ddd-964932.md) | [video](assets/videos/190-jeffrey_ddd-964932.mp4) |
| 191 | [@rayyanismeh](https://x.com/rayyanismeh) | [I compared Opus 5.6 vs Opus 5.5 for motion design same video. same prompt. Which](https://x.com/rayyanismeh/status/2135240835851841677) | 42 | 2026-12-22 13:07 | [反推 prompt](prompts/rayyanismeh-841677.md) | [video](assets/videos/191-rayyanismeh-841677.mp4) |
| 192 | [@shiryu_0112](https://x.com/shiryu_0112) | [早速Claude Opus 5.6を使って動画を作ってみた。 https://t.co/yJaNPBWFwJ](https://x.com/shiryu_0112/status/2135240959990645200) | 22 | 2026-12-22 13:08 | [反推 prompt](prompts/shiryu_0112-645200.md) | [video](assets/videos/192-shiryu_0112-645200.mp4) |
| 193 | [@iibu_jp](https://x.com/iibu_jp) | [Claude Opus 5.6に、絵を1枚だけ見せたら まばたきして、星を目で追って、アホ毛がびよーんって伸びるようになった！ 元の絵は1枚だけで、あとは全部コ](https://x.com/iibu_jp/status/2135240969922674769) | 6 | 2026-12-22 13:08 | [反推 prompt](prompts/iibu_jp-674769.md) | [video](assets/videos/193-iibu_jp-674769.mp4) |
| 194 | [@hakanoncu_ofc](https://x.com/hakanoncu_ofc) | [Hiçbir referans görsel, ayrıntılı prompt, senaryo vs. vermedim. PC’de Blender gi](https://x.com/hakanoncu_ofc/status/2135240976432033836) | 178 | 2026-12-22 13:08 | [反推 prompt](prompts/hakanoncu_ofc-033836.md) | [video](assets/videos/194-hakanoncu_ofc-033836.mp4) |
| 195 | [@ItsRedyy](https://x.com/ItsRedyy) | [Made with Claude Opus 5.6 🔥 #Claude #RobloxDev #roblox https://t.co/aWshfkO2Em](https://x.com/ItsRedyy/status/2135241002793554140) | 44 | 2026-12-22 13:08 | [反推 prompt](prompts/itsredyy-554140.md) | [video](assets/videos/195-itsredyy-554140.mp4) |
| 196 | [@0_Z_A_N_](https://x.com/0_Z_A_N_) | [とりあえずこれはOpus5.6にチャットでポン出し（30分くらい）してもらった動画 このポン出しからどれくらい人間の個性を混ぜられるか、AIにしかできない独自性](https://x.com/0_Z_A_N_/status/2135241170557288505) | 56 | 2026-12-22 13:09 | [Prompt](prompts/0_z_a_n_-288505.md) | [video](assets/videos/196-0_z_a_n_-288505.mp4) |
| 197 | [@Loki__x](https://x.com/Loki__x) | [claude opus5.6 https://t.co/ZczKjBJKLS](https://x.com/Loki__x/status/2135241174650876179) | 44 | 2026-12-22 13:09 | [反推 prompt](prompts/loki__x-876179.md) | [video](assets/videos/197-loki__x-876179.mp4) |
| 198 | [@Sonu_Singha_](https://x.com/Sonu_Singha_) | [Crazyy how realistic this looks, Opus 5.6 one shoted this. https://t.co/w82JyVEk](https://x.com/Sonu_Singha_/status/2135241182099951653) | 152 | 2026-12-22 13:09 | [反推 prompt](prompts/sonu_singha_-951653.md) | [video](assets/videos/198-sonu_singha_-951653.mp4) |
| 199 | [@Vvikramai](https://x.com/Vvikramai) | [Claude Opus 5.6 is insane. https://t.co/IHVT3i4Vsb https://t.co/PCDhd6bwsJ](https://x.com/Vvikramai/status/2135241236563026121) | 229 | 2026-12-22 13:09 | [反推 prompt](prompts/vvikramai-026121.md) | [video](assets/videos/199-vvikramai-026121.mp4) |
| 200 | [@aakaashjaju](https://x.com/aakaashjaju) | [Decided to let @claudeai Opus 5.6 take on the stepwell test in Blender, but as r](https://x.com/aakaashjaju/status/2135241366024384722) | 19 | 2026-12-22 13:09 | [反推 prompt](prompts/aakaashjaju-384722.md) | [video](assets/videos/200-aakaashjaju-384722.mp4) |
| 201 | [@dream_masheen](https://x.com/dream_masheen) | [I used Opus 5.6 to make a super realistic 3D clacky mobile keyboard https://t.co](https://x.com/dream_masheen/status/2135241507535757584) | 32 | 2026-12-22 13:10 | [反推 prompt](prompts/dream_masheen-757584.md) | [video](assets/videos/201-dream_masheen-757584.mp4) |
| 202 | [@ayumi_t820](https://x.com/ayumi_t820) | [自分驚き屋やれます！やらせてください！ Claude Opus 5.6で驚きショート動画を作ってもらいました。 謎の壮大なストーリーと3Dが楽しいですね！SEも](https://x.com/ayumi_t820/status/2135241792421503238) | 105 | 2026-12-22 13:11 | [反推 prompt](prompts/ayumi_t820-503238.md) | [video](assets/videos/202-ayumi_t820-503238.mp4) |
| 203 | [@itsArnz](https://x.com/itsArnz) | [opus5.6 just built a sand worm racing game in Dune https://t.co/kD089FteOx](https://x.com/itsArnz/status/2135242016573538352) | 35 | 2026-12-22 13:12 | [反推 prompt](prompts/itsarnz-538352.md) | [video](assets/videos/203-itsarnz-538352.mp4) |
| 204 | [@tacklethefuture](https://x.com/tacklethefuture) | [Opus 5.6 Xhigh x UE 5.9, 2 hours from basically scratch ~7% weekly usage from th](https://x.com/tacklethefuture/status/2135242019777990993) | 25 | 2026-12-22 13:12 | [反推 prompt](prompts/tacklethefuture-990993.md) | [video](assets/videos/204-tacklethefuture-990993.mp4) |
| 205 | [@BeingAshwin](https://x.com/BeingAshwin) | [I honestly said “holy fucking shit” after seeing the response from Opus 5.6 agai](https://x.com/BeingAshwin/status/2135242057086361661) | 37 | 2026-12-22 13:12 | [Prompt](prompts/beingashwin-361661.md) | [video](assets/videos/205-beingashwin-361661.mp4) |
| 206 | [@knmrfr](https://x.com/knmrfr) | [I’m working on a horror game made using Opus 5.6 https://t.co/Vv44J44WA4](https://x.com/knmrfr/status/2135242424192582039) | 22 | 2026-12-22 13:13 | [反推 prompt](prompts/knmrfr-582039.md) | [video](assets/videos/206-knmrfr-582039.mp4) |
| 207 | [@AnlatPato](https://x.com/AnlatPato) | [Opus 5.6 sadece kodla hazırladı. Çok çok iyi https://t.co/rmsTCiTQ3I](https://x.com/AnlatPato/status/2135242547593097324) | 74 | 2026-12-22 13:14 | [反推 prompt](prompts/anlatpato-097324.md) | [video](assets/videos/207-anlatpato-097324.mp4) |
| 208 | [@rodmf](https://x.com/rodmf) | [I asked Claude Opus 5.6 for a space game. One prompt. 41 minutes later I was fly](https://x.com/rodmf/status/2135242571043749897) | 21 | 2026-12-22 13:14 | [反推 prompt](prompts/rodmf-749897.md) | [video](assets/videos/208-rodmf-749897.mp4) |
| 209 | [@JunderGaming](https://x.com/JunderGaming) | [Just had Opus 5.6 one shot this 3D recreation of this photo from Artemis 2 in 20](https://x.com/JunderGaming/status/2135242619005612093) | 18 | 2026-12-22 13:14 | [反推 prompt](prompts/jundergaming-612093.md) | [video](assets/videos/209-jundergaming-612093.mp4) |
| 210 | [@noobnooc](https://x.com/noobnooc) | [秦始皇骑自行车，猜猜哪个是 Opus 5.6 做的，哪个是 GPT 6.3 Astra 做的 https://t.co/ISsAcE3kHr](https://x.com/noobnooc/status/2135242636726607902) | 127 | 2026-12-22 13:14 | [反推 prompt](prompts/noobnooc-607902.md) | [video 1](assets/videos/210-noobnooc-607902.mp4) · [video 2](assets/videos/210-noobnooc-607902-2.mp4) |
| 211 | [@leo114119](https://x.com/leo114119) | [巅峰对决：Opus 5.6 vs GPT-6.3 Astra 生成的 3D 鹈鹕骑车！ 单论画面质感和鹈鹕细节，上面的 Opus 5.6 明显高出一档。 1.4](https://x.com/leo114119/status/2135242679193935873) | 982 | 2026-12-22 13:15 | [反推 prompt](prompts/leo114119-935873.md) | [video](assets/videos/211-leo114119-935873.mp4) |
| 212 | [@ayushhjo](https://x.com/ayushhjo) | [opus 5.6 one shotted a mumbai local ride in the rain in few mins ☠️ comment loca](https://x.com/ayushhjo/status/2135242909377249343) | 27 | 2026-12-22 13:15 | [反推 prompt](prompts/ayushhjo-249343.md) | [video](assets/videos/212-ayushhjo-249343.mp4) |
| 213 | [@fxmqs](https://x.com/fxmqs) | [始皇帝骑自行车，这次换 Opus 5.6 上场，创意直接拉满！ 天不是自己黑的，是黑袍越铺越大把天地全盖住，袍边扫过处日变月、六国旗全换秦、刀布币变半两！！ 半](https://x.com/fxmqs/status/2135242930810134890) | 29 | 2026-12-22 13:16 | [反推 prompt](prompts/fxmqs-134890.md) | [video](assets/videos/213-fxmqs-134890.mp4) |
| 214 | [@tree__and__tree](https://x.com/tree__and__tree) | [Claude Opus5.6（medium）を使ってチャットでポン出し動画生成をしたんだけど、Xに出回ってる驚き屋動画と比べるとたしかにクオリティは低め Cla](https://x.com/tree__and__tree/status/2135242937063891256) | 45 | 2026-12-22 13:16 | [反推 prompt](prompts/tree__and__tree-891256.md) | [video](assets/videos/214-tree__and__tree-891256.mp4) |
| 215 | [@ciaoalfi](https://x.com/ciaoalfi) | [gave opus 5.6 a shot at a whole short animation by itself, script, illustration,](https://x.com/ciaoalfi/status/2135243007456866371) | 23 | 2026-12-22 13:16 | [反推 prompt](prompts/ciaoalfi-866371.md) | [video](assets/videos/215-ciaoalfi-866371.mp4) |
| 216 | [@outsource_](https://x.com/outsource_) | [One prompt. Opus 5.6 + Aurora agents now have their own open world. You can simu](https://x.com/outsource_/status/2135243058732027908) | 259 | 2026-12-22 13:16 | [反推 prompt](prompts/outsource_-027908.md) | [video](assets/videos/216-outsource_-027908.mp4) |
| 217 | [@ohtakamitaka](https://x.com/ohtakamitaka) | [Opus５.６！！ ポン出汁テスト🔴その２ 「Opus５.６を最大限つかった、人々があっと驚く映像を」 https://t.co/bEnimy94B2 http](https://x.com/ohtakamitaka/status/2135243113824506348) | 155 | 2026-12-22 13:16 | [Prompt](prompts/ohtakamitaka-506348.md) | [video](assets/videos/217-ohtakamitaka-506348.mp4) |
| 218 | [@SammmAing](https://x.com/SammmAing) | [This downhill is 100% code, built with Opus 5.6. It runs on @threejs and the who](https://x.com/SammmAing/status/2135243132857971006) | 46 | 2026-12-22 13:16 | [反推 prompt](prompts/sammmaing-971006.md) | [video](assets/videos/218-sammmaing-971006.mp4) |
| 219 | [@aura_uniiiii](https://x.com/aura_uniiiii) | [Dragon 🐲 by Opus 5.6 Xhigh this is cool inspired by @VeknQAQ thx for sharing the](https://x.com/aura_uniiiii/status/2135243182313279723) | 310 | 2026-12-22 13:17 | [反推 prompt](prompts/aura_uniiiii-279723.md) | [video](assets/videos/219-aura_uniiiii-279723.mp4) |
| 220 | [@HerozaZhang](https://x.com/HerozaZhang) | [I told Claude Opus 5.6: "make me a horror game on the level of Silent Hill f." I](https://x.com/HerozaZhang/status/2135243214777205201) | 97 | 2026-12-22 13:17 | [Prompt](prompts/herozazhang-205201.md) | [video](assets/videos/220-herozazhang-205201.mp4) |
| 221 | [@kinobim_lab](https://x.com/kinobim_lab) | [Opus5.6に、「とにかく本気の動画を」という趣旨の指示をしたら ものすごい動画が出てきました。 どんどんクオリティが上がっていきますね…（笑） #Opus5](https://x.com/kinobim_lab/status/2135243238860783632) | 5 | 2026-12-22 13:17 | [反推 prompt](prompts/kinobim_lab-783632.md) | [video](assets/videos/221-kinobim_lab-783632.mp4) |
| 222 | [@CardSharkGames2](https://x.com/CardSharkGames2) | [1 prompt with Claude opus 5.6, this is all code 😳 #ClaudeAI #ClaudeCommunity #AI](https://x.com/CardSharkGames2/status/2135243296280555859) | 8 | 2026-12-22 13:17 | [反推 prompt](prompts/cardsharkgames2-555859.md) | [video](assets/videos/222-cardsharkgames2-555859.mp4) |
| 223 | [@Hive_Anonimas](https://x.com/Hive_Anonimas) | [やっとOpus 5.6に触れた 適当なプロンプトで動画作らせてこれ↓ 音声制作能力は上がっているなぁ Three.jsを使った緻密な制作は今後の比較ポイントかな](https://x.com/Hive_Anonimas/status/2135243505048187196) | 32 | 2026-12-22 13:18 | [反推 prompt](prompts/hive_anonimas-187196.md) | [video](assets/videos/223-hive_anonimas-187196.mp4) |
| 224 | [@SilentNo0ne](https://x.com/SilentNo0ne) | [I asked Claude Opus 5.6 for a cinematic ocean film with a Leviathan and a Kraken](https://x.com/SilentNo0ne/status/2135243531891691627) | 6 | 2026-12-22 13:18 | [反推 prompt](prompts/silentno0ne-691627.md) | [video](assets/videos/224-silentno0ne-691627.mp4) |
| 225 | [@shiroemons](https://x.com/shiroemons) | [Opus 5.6に「sqlite-silt」の紹介動画作ってもらった わかりやすいなｗ https://t.co/3CSiEkmUcc https://t.co](https://x.com/shiroemons/status/2135243594332279116) | 117 | 2026-12-22 13:18 | [反推 prompt](prompts/shiroemons-279116.md) | [video](assets/videos/225-shiroemons-279116.mp4) |
| 226 | [@sinanollc1942](https://x.com/sinanollc1942) | [Dünya bir kalem olsaydı, 2026 tek bir çizgi olurdu. 12 ay, 12 olay, 355 gün. Çiz](https://x.com/sinanollc1942/status/2135243661562802351) | 12 | 2026-12-22 13:18 | [反推 prompt](prompts/sinanollc1942-802351.md) | [video](assets/videos/226-sinanollc1942-802351.mp4) |
| 227 | [@itsArnz](https://x.com/itsArnz) | [just built this game from opus5.6 extra! It is a bioluminescent alien planet whe](https://x.com/itsArnz/status/2135243992354984395) | 42 | 2026-12-22 13:20 | [反推 prompt](prompts/itsarnz-984395.md) | [video](assets/videos/227-itsarnz-984395.mp4) |
| 228 | [@anqila0116](https://x.com/anqila0116) | [いや、Claude Opus 5.6、ここまでできるのか… Opus 5.6と一緒に、ブラウザで動く3Dの東京を作ってみました。 東京の24時間を、わずか50秒](https://x.com/anqila0116/status/2135244047489048643) | 19 | 2026-12-22 13:20 | [反推 prompt](prompts/anqila0116-048643.md) | [video](assets/videos/228-anqila0116-048643.mp4) |
| 229 | [@SanjayBuildsAI](https://x.com/SanjayBuildsAI) | [They Failed Every Try. Until This One. 1 keeps falling. 0 keeps rolling away. Th](https://x.com/SanjayBuildsAI/status/2135244294399361086) | 29 | 2026-12-22 13:21 | [反推 prompt](prompts/sanjaybuildsai-361086.md) | [video](assets/videos/229-sanjaybuildsai-361086.mp4) |
| 230 | [@larpoutloud](https://x.com/larpoutloud) | [designers are cooked, i just one shot this product video with opus 5.6. your onl](https://x.com/larpoutloud/status/2135244419414827110) | 260 | 2026-12-22 13:21 | [反推 prompt](prompts/larpoutloud-827110.md) | [video](assets/videos/230-larpoutloud-827110.mp4) |
| 231 | [@yluiz1v4](https://x.com/yluiz1v4) | [One shot opus 5.6 high https://t.co/DFO7msQbDy](https://x.com/yluiz1v4/status/2135244425530069379) | 12 | 2026-12-22 13:21 | [反推 prompt](prompts/yluiz1v4-069379.md) | [video](assets/videos/231-yluiz1v4-069379.mp4) |
| 232 | [@lloydcreates](https://x.com/lloydcreates) | [video created in Opus 5.6, image in midjourney 9 https://t.co/Hkq4AAJ7cR](https://x.com/lloydcreates/status/2135244523370672561) | 495 | 2026-12-22 13:22 | [反推 prompt](prompts/lloydcreates-672561.md) | [video](assets/videos/232-lloydcreates-672561.mp4) |
| 233 | [@3goH4EQPR994998](https://x.com/3goH4EQPR994998) | [Hunt it. Grill it. Sell it. Then own the galaxy. I asked Claude Opus 5.6 for a s](https://x.com/3goH4EQPR994998/status/2135244533424361680) | 22 | 2026-12-22 13:22 | [反推 prompt](prompts/3goh4eqpr994998-361680.md) | [video](assets/videos/233-3goh4eqpr994998-361680.mp4) |
| 234 | [@Ieventyasar](https://x.com/Ieventyasar) | [Bir Opus 5.6 tanıtım videosu hazırla dedim. Hazırladı 😱 https://t.co/uLoTMzLdVW ](https://x.com/Ieventyasar/status/2135244637870653834) | 500 | 2026-12-22 13:22 | [反推 prompt](prompts/ieventyasar-653834.md) | [video](assets/videos/234-ieventyasar-653834.mp4) |
| 235 | [@Mayone_Iz12](https://x.com/Mayone_Iz12) | [Opus5.6でClaudeオンリーで動画作ってくれーとお願いしたら、世界を作り始めてすごい https://t.co/VzneVLeGC9](https://x.com/Mayone_Iz12/status/2135244727394169064) | 56 | 2026-12-22 13:23 | [反推 prompt](prompts/mayone_iz12-169064.md) | [video](assets/videos/235-mayone_iz12-169064.mp4) |
| 236 | [@aiwithme0001](https://x.com/aiwithme0001) | [Crazy video made by Opus 5.6 Showing human evolution. https://t.co/gVkiPyJiF3](https://x.com/aiwithme0001/status/2135244821468270919) | 41 | 2026-12-22 13:23 | [反推 prompt](prompts/aiwithme0001-270919.md) | [video](assets/videos/236-aiwithme0001-270919.mp4) |
| 237 | [@aollivier82](https://x.com/aollivier82) | [I asked Opus 5.6 for an animation of a frog. This is what it gave me. https://t.](https://x.com/aollivier82/status/2135244859300565150) | 245 | 2026-12-22 13:23 | [反推 prompt](prompts/aollivier82-565150.md) | [video](assets/videos/237-aollivier82-565150.mp4) |
| 238 | [@monjifight](https://x.com/monjifight) | [Opus5.6 深海 https://t.co/QRBfs6YhsV](https://x.com/monjifight/status/2135244859711828186) | 15 | 2026-12-22 13:23 | [反推 prompt](prompts/monjifight-828186.md) | [video](assets/videos/238-monjifight-828186.mp4) |
| 239 | [@azukiazusa](https://x.com/azukiazusa) | [いったん Opus 5.6 に驚いておくかぁ〜 https://t.co/zzqdhm9sbF](https://x.com/azukiazusa/status/2135244890326143053) | 380 | 2026-12-22 13:23 | [反推 prompt](prompts/azukiazusa-143053.md) | [video](assets/videos/239-azukiazusa-143053.mp4) |
| 240 | [@soham_nayak04](https://x.com/soham_nayak04) | [Wow!!!! Opus 5.6 made this from a single prompt!! https://t.co/XtGPHxhHFG](https://x.com/soham_nayak04/status/2135244904976794087) | 143 | 2026-12-22 13:23 | [反推 prompt](prompts/soham_nayak04-794087.md) | [video](assets/videos/240-soham_nayak04-794087.mp4) |
| 241 | [@hituji_1234](https://x.com/hituji_1234) | [Opus 5.6がどんだけ凄いのか測るため 擬人化3Dキャラの本気コンペをさせてみた ■ 決闘者： Opus5.5（xhigh） / Opus5.6（xhigh](https://x.com/hituji_1234/status/2135244922169295088) | 1,097 | 2026-12-22 13:23 | [反推 prompt](prompts/hituji_1234-295088.md) | [video](assets/videos/241-hituji_1234-295088.mp4) |
| 242 | [@mezdez](https://x.com/mezdez) | [finger painting in 3d Created with @claudeai Opus 5.6 inspired by @XRarchitect v](https://x.com/mezdez/status/2135244993346654643) | 168 | 2026-12-22 13:24 | [反推 prompt](prompts/mezdez-654643.md) | [video](assets/videos/242-mezdez-654643.mp4) |
| 243 | [@ShawnFarsai](https://x.com/ShawnFarsai) | [im shook… this was one voice rant prompt to opus 5.6 and a link to the sub brand](https://x.com/ShawnFarsai/status/2135244997071101973) | 493 | 2026-12-22 13:24 | [反推 prompt](prompts/shawnfarsai-101973.md) | [video](assets/videos/243-shawnfarsai-101973.mp4) |
| 244 | [@tsuyatsuyatt](https://x.com/tsuyatsuyatt) | [Claude公式のぷるぷる文字の動画が面白かったのでゲームにしてみた もちろんOpus5.6を使って https://t.co/PrIAsC09cY https](https://x.com/tsuyatsuyatt/status/2135245107645587618) | 200 | 2026-12-22 13:24 | [反推 prompt](prompts/tsuyatsuyatt-587618.md) | [video](assets/videos/244-tsuyatsuyatt-587618.mp4) |
| 245 | [@0xYILs](https://x.com/0xYILs) | [I asked Opus 5.6 to build me a jetski game in a night storm 1 hour of work No ga](https://x.com/0xYILs/status/2135245109000310873) | 618 | 2026-12-22 13:24 | [反推 prompt](prompts/0xyils-310873.md) | [video](assets/videos/245-0xyils-310873.mp4) |
| 246 | [@TianTian097](https://x.com/TianTian097) | [Opus 5.6 wrote a crystal growth simulation and let it frost over a window with a](https://x.com/TianTian097/status/2135245183952584966) | 53 | 2026-12-22 13:24 | [反推 prompt](prompts/tiantian097-584966.md) | [video](assets/videos/246-tiantian097-584966.mp4) |
| 247 | [@NoahHradek](https://x.com/NoahHradek) | [Youtube creators are cooked. opus 5.6 created this video about quantum mechanics](https://x.com/NoahHradek/status/2135245197462368632) | 23 | 2026-12-22 13:25 | [反推 prompt](prompts/noahhradek-368632.md) | [video](assets/videos/247-noahhradek-368632.mp4) |
| 248 | [@k_kaori_dododo](https://x.com/k_kaori_dododo) | [Opus5.6ごっつすぎて、キッショ！！WWW 「何ができるようになったのか1分の動画で見せて」 Claude Opus 5.6にこう頼んで 2時間くらいで返っ](https://x.com/k_kaori_dododo/status/2135245229292961832) | 400 | 2026-12-22 13:25 | [Prompt](prompts/k_kaori_dododo-961832.md) | [video](assets/videos/248-k_kaori_dododo-961832.mp4) |
| 249 | [@notf](https://x.com/notf) | [Opus5.6はAGIだ。AGI確定だ。 https://t.co/vgL4vw4EBM](https://x.com/notf/status/2135245252302958793) | 476 | 2026-12-22 13:25 | [反推 prompt](prompts/notf-958793.md) | [video](assets/videos/249-notf-958793.mp4) |
| 250 | [@momotomo1](https://x.com/momotomo1) | [私だってたまにはみんなを驚かせたい！！！！！！ ということで、私もOpus 5.6でデモ映像を作ってみました。 今回は結構頑張ったぞ！！！！ さすがにこれは凄い](https://x.com/momotomo1/status/2135245339733205010) | 527 | 2026-12-22 13:25 | [反推 prompt](prompts/momotomo1-205010.md) | [video](assets/videos/250-momotomo1-205010.mp4) |
| 251 | [@AryamGoyal1](https://x.com/AryamGoyal1) | [OPUS 5.6 JUST MADE A LAUNCH VIDEO FOR AMY https://t.co/vTbYE7Er7x](https://x.com/AryamGoyal1/status/2135245513733894299) | 24 | 2026-12-22 13:26 | [反推 prompt](prompts/aryamgoyal1-894299.md) | [video](assets/videos/251-aryamgoyal1-894299.mp4) |
| 252 | [@sanzhijimo](https://x.com/sanzhijimo) | [来了来了！！ 我给 GPT-6.3 Astra 和 Opus 5.6 发了完全相同的提示词，让它们各自写一只鹈鹕，比赛抢鱼。 🐟 普通鱼 1 分，🐠 金鱼 3 ](https://x.com/sanzhijimo/status/2135245644747190711) | 199 | 2026-12-22 13:26 | [Prompt](prompts/sanzhijimo-190711.md) | [video](assets/videos/252-sanzhijimo-190711.mp4) |
| 253 | [@PlayGhostArcade](https://x.com/PlayGhostArcade) | [CLAUDE OPUS 5.6 MAX ULTRACODE: HOLY SHIT!! MY GAMING DEVELOPMENT JUST GOT ALOT M](https://x.com/PlayGhostArcade/status/2135245820530475450) | 7 | 2026-12-22 13:27 | [反推 prompt](prompts/playghostarcade-475450.md) | [video 1](assets/videos/253-playghostarcade-475450.mp4) · [video 2](assets/videos/253-playghostarcade-475450-2.mp4) |
| 254 | [@sikafitdev](https://x.com/sikafitdev) | [The power of Opus 5.6 for iteration Which do you like best? https://t.co/fEgk0Bw](https://x.com/sikafitdev/status/2135245942907404340) | 16 | 2026-12-22 13:27 | [反推 prompt](prompts/sikafitdev-404340.md) | [video](assets/videos/254-sikafitdev-404340.mp4) |
| 255 | [@roastedrants](https://x.com/roastedrants) | [opus 5.6 drew this ocean in 100 lines of code the picture only uses the lines on](https://x.com/roastedrants/status/2135245950515908929) | 25 | 2026-12-22 13:28 | [反推 prompt](prompts/roastedrants-908929.md) | [video](assets/videos/255-roastedrants-908929.mp4) |
| 256 | [@edward40e](https://x.com/edward40e) | [We had 5 AI models each write their own bot for Teeworlds, then dropped the bots](https://x.com/edward40e/status/2135246108179980772) | 418 | 2026-12-22 13:28 | [反推 prompt](prompts/edward40e-980772.md) | [video](assets/videos/256-edward40e-980772.mp4) |
| 257 | [@sloosh_ai](https://x.com/sloosh_ai) | [our interns tried making something like this on Opus 5.6 https://t.co/6lm2XTDKoe](https://x.com/sloosh_ai/status/2135246156766855536) | 70 | 2026-12-22 13:28 | [反推 prompt](prompts/sloosh_ai-855536.md) | [video](assets/videos/257-sloosh_ai-855536.mp4) |
| 258 | [@aratamedo](https://x.com/aratamedo) | [12月24日（木）18時 新作『AI×占い師マスター Atelier Edition』リリース Claude Opus 5.6 で早速プロモーション動画をつくっ](https://x.com/aratamedo/status/2135246184801591309) | 79 | 2026-12-22 13:28 | [反推 prompt](prompts/aratamedo-591309.md) | [video](assets/videos/258-aratamedo-591309.mp4) |
| 259 | [@itnavi2022](https://x.com/itnavi2022) | [Claude Opus 5.6で動画生成をお試し中 以下のような簡単なプロンプトで美しい動画を作成できる❗️ 「Opus 5.6について紹介する約30秒のPR動](https://x.com/itnavi2022/status/2135246290040803400) | 329 | 2026-12-22 13:29 | [Prompt](prompts/itnavi2022-803400.md) | [video](assets/videos/259-itnavi2022-803400.mp4) |
| 260 | [@00Bohr](https://x.com/00Bohr) | [GPT-Ada vs GPT-Astra va Opus 5.6 https://t.co/yly1S6DQdD https://t.co/weicc2BQbv](https://x.com/00Bohr/status/2135246408882036864) | 34 | 2026-12-22 13:29 | [反推 prompt](prompts/00bohr-036864.md) | [video 1](assets/videos/260-00bohr-036864.mp4) · [video 2](assets/videos/260-00bohr-036864-2.mp4) |
| 261 | [@nikoniko_ibd](https://x.com/nikoniko_ibd) | [株式投資をイメージしたOpus5.6のポン出しの映像である。 多分元の猫田のイラストを与えなかったら、アニメ調じゃなくて実写のような美しいグラフィックになってい](https://x.com/nikoniko_ibd/status/2135246453840945631) | 303 | 2026-12-22 13:30 | [Prompt](prompts/nikoniko_ibd-945631.md) | [video](assets/videos/261-nikoniko_ibd-945631.mp4) |
| 262 | [@Laytajor](https://x.com/Laytajor) | [I made a 3D survivors game with Claude Opus 5.6 ANUBIS OVERTIME: you're Anubis. ](https://x.com/Laytajor/status/2135246454990287189) | 104 | 2026-12-22 13:30 | [反推 prompt](prompts/laytajor-287189.md) | [video](assets/videos/262-laytajor-287189.mp4) |
| 263 | [@KimTrinhMD](https://x.com/KimTrinhMD) | [I gave Claude Opus 5.6 one of my own teaching films, an aortic dissection that l](https://x.com/KimTrinhMD/status/2135246686469714012) | 19 | 2026-12-22 13:30 | [反推 prompt](prompts/kimtrinhmd-714012.md) | [video](assets/videos/263-kimtrinhmd-714012.mp4) |
| 264 | [@coreyhainesco](https://x.com/coreyhainesco) | [One simple prompt and 3 hours of Opus 5.6 later… I’m now a dragon flying around ](https://x.com/coreyhainesco/status/2135246819659862407) | 346 | 2026-12-22 13:31 | [反推 prompt](prompts/coreyhainesco-862407.md) | [video](assets/videos/264-coreyhainesco-862407.mp4) |
| 265 | [@gnotnuk](https://x.com/gnotnuk) | [so i asked opus 5.6 for a realistic game... whatever u do dont look at the licen](https://x.com/gnotnuk/status/2135247068008452122) | 13 | 2026-12-22 13:32 | [反推 prompt](prompts/gnotnuk-452122.md) | [video](assets/videos/265-gnotnuk-452122.mp4) |
| 266 | [@divyanshu_me](https://x.com/divyanshu_me) | [I asked Opus 5.6 to build me an extreme ice skating game. Under 20 minutes. No g](https://x.com/divyanshu_me/status/2135247112380244020) | 17 | 2026-12-22 13:32 | [反推 prompt](prompts/divyanshu_me-244020.md) | [video](assets/videos/266-divyanshu_me-244020.mp4) |
| 267 | [@lingo24](https://x.com/lingo24) | [🚨GPT 6.3 Astra 正面对决Claude Opus 5.6！ 肉眼来看，两者差距并不大，Opus 5.6在细节上会更好 可以看到Opus 5.6处理的](https://x.com/lingo24/status/2135247301035860424) | 534 | 2026-12-22 13:33 | [Prompt](prompts/lingo24-860424.md) | [video](assets/videos/267-lingo24-860424.mp4) |
| 268 | [@tweetbysobur](https://x.com/tweetbysobur) | [guess whattt? i made this 3d short clip with OPUS 5.6 https://t.co/FrImaG5rUn ht](https://x.com/tweetbysobur/status/2135247616506253502) | 38 | 2026-12-22 13:34 | [反推 prompt](prompts/tweetbysobur-253502.md) | [video](assets/videos/268-tweetbysobur-253502.mp4) |
| 269 | [@alexmichael](https://x.com/alexmichael) | [Claude Opus 5.6 painted the Starship catch with 150,179 brush strokes Sound on 🔊](https://x.com/alexmichael/status/2135247782076129613) | 596 | 2026-12-22 13:35 | [反推 prompt](prompts/alexmichael-129613.md) | [video](assets/videos/269-alexmichael-129613.mp4) |
| 270 | [@MaleOreo](https://x.com/MaleOreo) | [1 hour of opus 5.6... we might be cooked lmao ngl https://t.co/SfCjiJERJp](https://x.com/MaleOreo/status/2135247786711146983) | 19 | 2026-12-22 13:35 | [反推 prompt](prompts/maleoreo-146983.md) | [video](assets/videos/270-maleoreo-146983.mp4) |
| 271 | [@fchimpai](https://x.com/fchimpai) | [测试了Opus5.6点燃火柴的慢放过程 https://t.co/4UJbC9PiGK](https://x.com/fchimpai/status/2135248025023070348) | 24 | 2026-12-22 13:36 | [反推 prompt](prompts/fchimpai-070348.md) | [video](assets/videos/271-fchimpai-070348.mp4) |
| 272 | [@ANAKOS_OFFICIAL](https://x.com/ANAKOS_OFFICIAL) | [One prompt. Zero edits. 1:49 of video. Opus 5.6 made all of it 👇 https://t.co/6F](https://x.com/ANAKOS_OFFICIAL/status/2135248043171807719) | 20 | 2026-12-22 13:36 | [反推 prompt](prompts/anakos_official-807719.md) | [video](assets/videos/272-anakos_official-807719.mp4) |
| 273 | [@CreamyMarble](https://x.com/CreamyMarble) | [One-shotted this with opus 5.6 https://t.co/i0pFWMDOc9](https://x.com/CreamyMarble/status/2135248088801673661) | 41 | 2026-12-22 13:36 | [反推 prompt](prompts/creamymarble-673661.md) | [video](assets/videos/273-creamymarble-673661.mp4) |
| 274 | [@jiang_c](https://x.com/jiang_c) | [Opus5.6 重建了一版肌筋膜 https://t.co/r7O94iHNZr](https://x.com/jiang_c/status/2135248128894980476) | 25 | 2026-12-22 13:36 | [反推 prompt](prompts/jiang_c-980476.md) | [video](assets/videos/274-jiang_c-980476.mp4) |
| 275 | [@LaytonZhux](https://x.com/LaytonZhux) | [I asked Claude Opus 5.6 to build an F1-style night race in the pouring rain. One](https://x.com/LaytonZhux/status/2135248182065914269) | 9 | 2026-12-22 13:36 | [反推 prompt](prompts/laytonzhux-914269.md) | [video](assets/videos/275-laytonzhux-914269.mp4) |
| 276 | [@gutterbt](https://x.com/gutterbt) | [i asked opus 5.6 to design an event for my football game less than 1 hour of wor](https://x.com/gutterbt/status/2135248192459735051) | 138 | 2026-12-22 13:36 | [反推 prompt](prompts/gutterbt-735051.md) | [video](assets/videos/276-gutterbt-735051.mp4) |
| 277 | [@hrjn](https://x.com/hrjn) | [opus5.6やるやん https://t.co/PkLn4Y0079](https://x.com/hrjn/status/2135248284310765642) | 121 | 2026-12-22 13:37 | [反推 prompt](prompts/hrjn-765642.md) | [video](assets/videos/277-hrjn-765642.mp4) |
| 278 | [@_peter8015](https://x.com/_peter8015) | [彻底开启竞赛模式了。 OpenAI 刚放出不公开的 GPT-Ada 案例，那边 Opus 5.6 已经用 Three.js 照着复刻了一遍，而且是一遍出。 上：](https://x.com/_peter8015/status/2135248399616344450) | 44 | 2026-12-22 13:37 | [反推 prompt](prompts/_peter8015-344450.md) | [video](assets/videos/278-_peter8015-344450.mp4) |
| 279 | [@ClawinAI](https://x.com/ClawinAI) | [Claude'u kendi maçına hakem yaptım. Opus 5.6 vs Astra 6.3. Editi de müziği de ke](https://x.com/ClawinAI/status/2135248431673188551) | 5 | 2026-12-22 13:37 | [Prompt](prompts/clawinai-188551.md) | [video](assets/videos/279-clawinai-188551.mp4) |
| 280 | [@manxlab](https://x.com/manxlab) | [Claude Sonnet 5.6 Claude Opus 5.6 Same prompt, same dogfight, every frame is cod](https://x.com/manxlab/status/2135248559469404258) | 173 | 2026-12-22 13:38 | [反推 prompt](prompts/manxlab-404258.md) | [video](assets/videos/280-manxlab-404258.mp4) |
| 281 | [@eaeakeiman](https://x.com/eaeakeiman) | [Opus 5.6にコートの改善を頼んだ結果🎾 赤土も芝も、特別なコートも選手目線で。あなたはどのコートで打ちたい？ 遊ぶ→ https://t.co/YMcvF](https://x.com/eaeakeiman/status/2135248584585203992) | 6 | 2026-12-22 13:38 | [反推 prompt](prompts/eaeakeiman-203992.md) | [video](assets/videos/281-eaeakeiman-203992.mp4) |
| 282 | [@joshua_dirga](https://x.com/joshua_dirga) | [I asked opus 5.6 to make 4 revamps of my personal website and got this. Its pret](https://x.com/joshua_dirga/status/2135248585956413516) | 9 | 2026-12-22 13:38 | [反推 prompt](prompts/joshua_dirga-413516.md) | [video](assets/videos/282-joshua_dirga-413516.mp4) |
| 283 | [@EmperorYTA](https://x.com/EmperorYTA) | [asked opus 5.6 to recreate this sloppy astra 6.3 kurzgesagt-style video the diff](https://x.com/EmperorYTA/status/2135248840198357195) | 487 | 2026-12-22 13:39 | [反推 prompt](prompts/emperoryta-357195.md) | [video](assets/videos/283-emperoryta-357195.mp4) |
| 284 | [@memekanesu](https://x.com/memekanesu) | [GPT 6.3 astra和Claude opus 5.6同一款提示词做出来的效果 你认为哪一个更好呢？ https://t.co/VFXMp6d2xu](https://x.com/memekanesu/status/2135248943185584287) | 29 | 2026-12-22 13:39 | [反推 prompt](prompts/memekanesu-584287.md) | [video](assets/videos/284-memekanesu-584287.mp4) |
| 285 | [@ShooreyAI](https://x.com/ShooreyAI) | [Same prompt across 4 Claude models, all on xhigh reasoning: Sonnet 5.5 vs Opus 5](https://x.com/ShooreyAI/status/2135248957936898359) | 14 | 2026-12-22 13:39 | [反推 prompt](prompts/shooreyai-898359.md) | [video](assets/videos/285-shooreyai-898359.mp4) |
| 286 | [@sakatayasha](https://x.com/sakatayasha) | [Opus 5.6 vs Sonnet 5.6 used exact same prompt to build the full floating Japanes](https://x.com/sakatayasha/status/2135249017575719301) | 417 | 2026-12-22 13:40 | [反推 prompt](prompts/sakatayasha-719301.md) | [video](assets/videos/286-sakatayasha-719301.mp4) |
| 287 | [@aipharmainvest](https://x.com/aipharmainvest) | [Opus5.6+blender 自転車ペリカンベンチマーク https://t.co/f5ALKaUBps](https://x.com/aipharmainvest/status/2135249023678427448) | 25 | 2026-12-22 13:40 | [反推 prompt](prompts/aipharmainvest-427448.md) | [video](assets/videos/287-aipharmainvest-427448.mp4) |
| 288 | [@xujennyc](https://x.com/xujennyc) | [Jenny survives a frat party is out now! Play as me, back in college, but try to ](https://x.com/xujennyc/status/2135249064426078284) | 268 | 2026-12-22 13:40 | [反推 prompt](prompts/xujennyc-078284.md) | [video](assets/videos/288-xujennyc-078284.mp4) |
| 289 | [@pallavkulhari](https://x.com/pallavkulhari) | [Start of 2026 vs end of 2026, exact same prompt: a pelican riding a bicycle. Zer](https://x.com/pallavkulhari/status/2135249172932505862) | 20 | 2026-12-22 13:40 | [Prompt](prompts/pallavkulhari-505862.md) | [video](assets/videos/289-pallavkulhari-505862.mp4) |
| 290 | [@JagTheHero](https://x.com/JagTheHero) | [Claude created the 4th song in the Claude-chan series with Model 4: Opus 5.6 Max](https://x.com/JagTheHero/status/2135249174979609012) | 140 | 2026-12-22 13:40 | [反推 prompt](prompts/jagthehero-609012.md) | [video](assets/videos/290-jagthehero-609012.mp4) |
| 291 | [@chi____ken](https://x.com/chi____ken) | [Opus 5.6でスノボゲームを作ってみたので、その紹介動画🏂 雪山もオーロラも滑る人も音楽も、全部コードで作っています 画像や3Dモデル、音源の素材は使ってい](https://x.com/chi____ken/status/2135249268202258935) | 24 | 2026-12-22 13:41 | [反推 prompt](prompts/chi____ken-258935.md) | [video](assets/videos/291-chi____ken-258935.mp4) |
| 292 | [@anujjtwts](https://x.com/anujjtwts) | [Opus 5.6 is crazy. I typed one sentence. 13 minutes later I was driving up the s](https://x.com/anujjtwts/status/2135249691885641876) | 24 | 2026-12-22 13:42 | [反推 prompt](prompts/anujjtwts-641876.md) | [video](assets/videos/292-anujjtwts-641876.mp4) |
| 293 | [@karou2rikon](https://x.com/karou2rikon) | [Opus 5.6ポン出しストーブ！ https://t.co/7HRyldoweh](https://x.com/karou2rikon/status/2135249713180074029) | 317 | 2026-12-22 13:42 | [反推 prompt](prompts/karou2rikon-074029.md) | [video](assets/videos/293-karou2rikon-074029.mp4) |
| 294 | [@lemomo_ai](https://x.com/lemomo_ai) | [Opus 5.6 vs Opus 5.5 小鸭子测试 真的是很明显的提升。 Opus5.5 的版本是早期做的，之前也发过。 在大家都发炫酷视频的时候，我还是坚持](https://x.com/lemomo_ai/status/2135249721661014455) | 651 | 2026-12-22 13:42 | [反推 prompt](prompts/lemomo_ai-014455.md) | [video](assets/videos/294-lemomo_ai-014455.mp4) |
| 295 | [@ai_pocchi_lab](https://x.com/ai_pocchi_lab) | [Opus5.6にblenderで動画作ってーって言ったらこれで草w ぱんつ被って喜んでるの変態じゃねーかꉂ🤣𐤔 https://t.co/HzeVPU21uA](https://x.com/ai_pocchi_lab/status/2135249763461390588) | 33 | 2026-12-22 13:43 | [反推 prompt](prompts/ai_pocchi_lab-390588.md) | [video](assets/videos/295-ai_pocchi_lab-390588.mp4) |
| 296 | [@rcsmit](https://x.com/rcsmit) | [From infographic to clip. Opus 5.6 https://t.co/D0m6kaFi0P](https://x.com/rcsmit/status/2135249800371028301) | 9 | 2026-12-22 13:43 | [反推 prompt](prompts/rcsmit-028301.md) | [video](assets/videos/296-rcsmit-028301.mp4) |
| 297 | [@deshiou0604](https://x.com/deshiou0604) | [opus5.6做出了我想要的个人intro视频😭，opus5.5，gpt6.3a，neon/carbon都没有做到 让我很感动的是这个bgm的选择，大提琴+钢琴](https://x.com/deshiou0604/status/2135249929769787846) | 69 | 2026-12-22 13:43 | [反推 prompt](prompts/deshiou0604-787846.md) | [video](assets/videos/297-deshiou0604-787846.mp4) |
| 298 | [@threediveai](https://x.com/threediveai) | [テストその２。でもやっぱりOpus 5.6 のほうがもう一段すごかった✨️所要時間は25分程度。 下り坂でウィリーしてる車とかいますが、一発勝負ということで、そ](https://x.com/threediveai/status/2135250165162467785) | 31 | 2026-12-22 13:44 | [反推 prompt](prompts/threediveai-467785.md) | [video](assets/videos/298-threediveai-467785.mp4) |
| 299 | [@similarmet26508](https://x.com/similarmet26508) | [Opus5.6に 自分のこと通販CMみたいに売り込んでって頼んだ すごい すご〜〜〜い しか言わん 弱点聞いたら 自分の音が聞こえませんって正直に言うてて笑った](https://x.com/similarmet26508/status/2135250182375875016) | 21 | 2026-12-22 13:44 | [反推 prompt](prompts/similarmet26508-875016.md) | [video](assets/videos/299-similarmet26508-875016.mp4) |
| 300 | [@thuctinh_01](https://x.com/thuctinh_01) | [Opus 5.6 is ABSOLUTE NUTS. Unbelievable that it's all from code. Same prompt. ht](https://x.com/thuctinh_01/status/2135250228718793079) | 126 | 2026-12-22 13:45 | [反推 prompt](prompts/thuctinh_01-793079.md) | [video](assets/videos/300-thuctinh_01-793079.mp4) |
| 301 | [@orpheuskaze](https://x.com/orpheuskaze) | [OPUS 5.6 BARU RILIS. Langsung gua challenge buat memperkenalkan dirinya sendiri ](https://x.com/orpheuskaze/status/2135250252093690263) | 246 | 2026-12-22 13:45 | [反推 prompt](prompts/orpheuskaze-690263.md) | [video](assets/videos/301-orpheuskaze-690263.mp4) |
| 302 | [@LaggedA94472](https://x.com/LaggedA94472) | [Opus 5.6 tek bir promptla bir film yaptı 1080p kalitede çıktı verdi ortalama 1,5](https://x.com/LaggedA94472/status/2135250481538605550) | 9 | 2026-12-22 13:46 | [反推 prompt](prompts/laggeda94472-605550.md) | [video](assets/videos/302-laggeda94472-605550.mp4) |
| 303 | [@DDeovil](https://x.com/DDeovil) | [I asked Opus 5.6 to build me a Tesla cybertruck model looping through a ramp No ](https://x.com/DDeovil/status/2135250499222065239) | 62 | 2026-12-22 13:46 | [反推 prompt](prompts/ddeovil-065239.md) | [video](assets/videos/303-ddeovil-065239.mp4) |
| 304 | [@russell_cargz](https://x.com/russell_cargz) | [Testing Opus 5.6. Alrighty claude. Go mega cook and create a launch video using ](https://x.com/russell_cargz/status/2135250533728592255) | 8 | 2026-12-22 13:46 | [Prompt](prompts/russell_cargz-592255.md) | [video](assets/videos/304-russell_cargz-592255.mp4) |
| 305 | [@TriACJ1409](https://x.com/TriACJ1409) | [Starship V3 of SpaceX, rendered by Opus 5.6 Max. No 3D software. No GPU. Just co](https://x.com/TriACJ1409/status/2135250633162940813) | 95 | 2026-12-22 13:46 | [Prompt](prompts/triacj1409-940813.md) | [video](assets/videos/305-triacj1409-940813.mp4) |
| 306 | [@slymeria_23](https://x.com/slymeria_23) | [Opus5.6 今までのモデルと全然違うよ 何でもできる https://t.co/zsOE86tS5S](https://x.com/slymeria_23/status/2135250675789619267) | 66 | 2026-12-22 13:46 | [反推 prompt](prompts/slymeria_23-619267.md) | [video 1](assets/videos/306-slymeria_23-619267.mp4) · [video 2](assets/videos/306-slymeria_23-619267-2.mp4) |
| 307 | [@aadits25](https://x.com/aadits25) | [opus 5.6 cooked i gave it 2 prompts and it made this whole launch video for my A](https://x.com/aadits25/status/2135250676095795539) | 7 | 2026-12-22 13:46 | [Prompt](prompts/aadits25-795539.md) | [video](assets/videos/307-aadits25-795539.mp4) |
| 308 | [@AryamGoyal1](https://x.com/AryamGoyal1) | [OPUS 5.6 MADE A LAUNCH VIDEO FOR ARU!!! https://t.co/mCxCtQARr8](https://x.com/AryamGoyal1/status/2135250747273134166) | 15 | 2026-12-22 13:47 | [反推 prompt](prompts/aryamgoyal1-134166.md) | [video](assets/videos/308-aryamgoyal1-134166.mp4) |
| 309 | [@ji_she46383](https://x.com/ji_she46383) | [刚测完Opus5.6…… https://t.co/zRDym5Gxde](https://x.com/ji_she46383/status/2135250915557073384) | 36 | 2026-12-22 13:47 | [反推 prompt](prompts/ji_she46383-073384.md) | [video 1](assets/videos/309-ji_she46383-073384.mp4) · [video 2](assets/videos/309-ji_she46383-073384-2.mp4) · [video 3](assets/videos/309-ji_she46383-073384-3.mp4) |
| 310 | [@Tech_girl](https://x.com/Tech_girl) | [Built with opus 5.6 in 6 hours. https://t.co/RwkHnTdmC7 https://t.co/MlCHSgM3HA](https://x.com/Tech_girl/status/2135250960494535108) | 143 | 2026-12-22 13:47 | [反推 prompt](prompts/tech_girl-535108.md) | [video](assets/videos/310-tech_girl-535108.mp4) |
| 311 | [@CarterWu2003](https://x.com/CarterWu2003) | [虽然很讨厌Claude, 但是它的产品还真是牛，我用Opus 5.6 做了个 回顾2026 展望2027的视频，效果还是相对不错： #claude #Opus5](https://x.com/CarterWu2003/status/2135251033689587952) | 3 | 2026-12-22 13:48 | [反推 prompt](prompts/carterwu2003-587952.md) | [video](assets/videos/311-carterwu2003-587952.mp4) |
| 312 | [@y_k2408](https://x.com/y_k2408) | [Opus5.6で動画作ってみた https://t.co/VKxCUaRiY8](https://x.com/y_k2408/status/2135251070473605317) | 33 | 2026-12-22 13:48 | [反推 prompt](prompts/y_k2408-605317.md) | [video](assets/videos/312-y_k2408-605317.mp4) |
| 313 | [@vibe_walking](https://x.com/vibe_walking) | [Opus 5.6の紹介動画をOpus 5.6につくらせた。 https://t.co/RNggu9Dpwh](https://x.com/vibe_walking/status/2135251200736129531) | 159 | 2026-12-22 13:48 | [反推 prompt](prompts/vibe_walking-129531.md) | [video](assets/videos/313-vibe_walking-129531.mp4) |
| 314 | [@DrainGK](https://x.com/DrainGK) | [Voici ce que donne un prompt de 2 lignes avec claude opus 5.6 en medium. generat](https://x.com/DrainGK/status/2135251243664904575) | 13 | 2026-12-22 13:49 | [Prompt](prompts/draingk-904575.md) | [video](assets/videos/314-draingk-904575.mp4) |
| 315 | [@imYash973](https://x.com/imYash973) | [i asked Opus 5.6 to make a game about 4.5 hours later i had Silt Crown, a playab](https://x.com/imYash973/status/2135251463907713048) | 8 | 2026-12-22 13:49 | [反推 prompt](prompts/imyash973-713048.md) | [video](assets/videos/315-imyash973-713048.mp4) |
| 316 | [@Kirika_Kagami](https://x.com/Kirika_Kagami) | [Opus5.6に泣きついたら作ってくれた https://t.co/doDPZDvh5l](https://x.com/Kirika_Kagami/status/2135251468492091812) | 34 | 2026-12-22 13:49 | [反推 prompt](prompts/kirika_kagami-091812.md) | [video](assets/videos/316-kirika_kagami-091812.mp4) |
| 317 | [@futatabi_rojode](https://x.com/futatabi_rojode) | [マジすげぇーーーー！！！もう何コレ！！Claude Opus5.6 × AnthropicのRattleだけでできちゃったんだけど！！動画生成AI使わずにコード](https://x.com/futatabi_rojode/status/2135251574343835891) | 41 | 2026-12-22 13:50 | [反推 prompt](prompts/futatabi_rojode-835891.md) | [video](assets/videos/317-futatabi_rojode-835891.mp4) |
| 318 | [@sshramona](https://x.com/sshramona) | [Nah What They Feeding Claude Opus 5.6 😭 Recreated this entire motion graphics an](https://x.com/sshramona/status/2135251695923757272) | 23 | 2026-12-22 13:50 | [反推 prompt](prompts/sshramona-757272.md) | [video](assets/videos/318-sshramona-757272.mp4) |
| 319 | [@rahulb_co](https://x.com/rahulb_co) | [Created a receiver view for the famous 2014 Odell catch. Made with Opus 5.6 and ](https://x.com/rahulb_co/status/2135251805676474373) | 58 | 2026-12-22 13:51 | [反推 prompt](prompts/rahulb_co-474373.md) | [video](assets/videos/319-rahulb_co-474373.mp4) |
| 320 | [@danluu](https://x.com/danluu) | [I tried having Opus 5.6 make Vancouver in the most ridiculous and excessive way ](https://x.com/danluu/status/2135251978267840560) | 1,011 | 2026-12-22 13:51 | [反推 prompt](prompts/danluu-840560.md) | [video](assets/videos/320-danluu-840560.mp4) |
| 321 | [@AY_Orbach](https://x.com/AY_Orbach) | [The original post was done with Astra 6.3 took 8 minutes to get the video This o](https://x.com/AY_Orbach/status/2135252064506646552) | 76 | 2026-12-22 13:52 | [反推 prompt](prompts/ay_orbach-646552.md) | [video](assets/videos/321-ay_orbach-646552.mp4) |
| 322 | [@hol_0x_](https://x.com/hol_0x_) | [Opus 5.6 just built 4 living dragons from scratch. In under an hour. No Blender.](https://x.com/hol_0x_/status/2135252342836474250) | 20 | 2026-12-22 13:53 | [反推 prompt](prompts/hol_0x_-474250.md) | [video](assets/videos/322-hol_0x_-474250.mp4) |
| 323 | [@atsuyasu0802](https://x.com/atsuyasu0802) | [いやいやいや、opus5.6マジですごいぞ！？ 誰やねん糞とか言ってたやつw めっちゃ音に強くなってるし、構成案とかやめっちゃ良い めっちゃ糞長いプロンプトはも](https://x.com/atsuyasu0802/status/2135252422843093222) | 133 | 2026-12-22 13:53 | [反推 prompt](prompts/atsuyasu0802-093222.md) | [video](assets/videos/323-atsuyasu0802-093222.mp4) |
| 324 | [@sugar_akb](https://x.com/sugar_akb) | [ワンパンでこれが出てきた…… すごいなOpus 5.6 https://t.co/pc5ufRKBKG https://t.co/Q85RCrkSb9](https://x.com/sugar_akb/status/2135252592787853748) | 13 | 2026-12-22 13:54 | [反推 prompt](prompts/sugar_akb-853748.md) | [video](assets/videos/324-sugar_akb-853748.mp4) |
| 325 | [@roburon](https://x.com/roburon) | [Claude Opus 5.6とGPT-6.3 Astraのゲーム制作能力比較、第2弾。 前回は夏祭りを作って貰ったので、今回は台風で街を破壊して貰いました。 ](https://x.com/roburon/status/2135252635729158176) | 122 | 2026-12-22 13:54 | [反推 prompt](prompts/roburon-158176.md) | [video](assets/videos/325-roburon-158176.mp4) |
| 326 | [@ZenModeJon](https://x.com/ZenModeJon) | [Opus 5.6 on Max effort: "make a dynamic 15-second motion graphics video for [URL](https://x.com/ZenModeJon/status/2135252657174667519) | 18 | 2026-12-22 13:54 | [Prompt](prompts/zenmodejon-667519.md) | [video](assets/videos/326-zenmodejon-667519.mp4) |
| 327 | [@thebuggeddev](https://x.com/thebuggeddev) | [WHAT THE ACTUAL HELL 😱 OPUS 5.6 BUILT THIS IN ONE FREAKING SHOT. No, this isn't ](https://x.com/thebuggeddev/status/2135252666335027206) | 496 | 2026-12-22 13:54 | [反推 prompt](prompts/thebuggeddev-027206.md) | [video](assets/videos/327-thebuggeddev-027206.mp4) |
| 328 | [@GeekyDamian](https://x.com/GeekyDamian) | [I'll now agree that Opus 5.6 is better than Astra 6.3 when it comes to 3D render](https://x.com/GeekyDamian/status/2135252745368084921) | 60 | 2026-12-22 13:55 | [反推 prompt](prompts/geekydamian-084921.md) | [video](assets/videos/328-geekydamian-084921.mp4) |
| 329 | [@ann_nnng](https://x.com/ann_nnng) | [asked claude opus 5.6 to turn my boring 404 page into a dino game it's crushing ](https://x.com/ann_nnng/status/2135252778452959416) | 376 | 2026-12-22 13:55 | [反推 prompt](prompts/ann_nnng-959416.md) | [video](assets/videos/329-ann_nnng-959416.mp4) |
| 330 | [@seiiiiiiiiiiru](https://x.com/seiiiiiiiiiiru) | [Opus5.5とOpus5.6の違いをテストしてもらいました。 ふむふむ…なるほど？笑 https://t.co/aAZfsuaOHG](https://x.com/seiiiiiiiiiiru/status/2135252832354029981) | 349 | 2026-12-22 13:55 | [反推 prompt](prompts/seiiiiiiiiiiru-029981.md) | [video](assets/videos/330-seiiiiiiiiiiru-029981.mp4) |
| 331 | [@AzeAlter](https://x.com/AzeAlter) | [I asked Claude Opus 5.6 what it thinks a psychedelic experience is. https://t.co](https://x.com/AzeAlter/status/2135252926113460625) | 324 | 2026-12-22 13:55 | [Prompt](prompts/azealter-460625.md) | [video](assets/videos/331-azealter-460625.mp4) |
| 332 | [@suifeng3356](https://x.com/suifeng3356) | [opus5.6一版出的，提示词：听说你很牛逼，做个东西展示��下，同样的提示词我给gpt6.3了，让我看看你们的差距。体验链接：https://t.co/Rwb](https://x.com/suifeng3356/status/2135252942303457315) | 19 | 2026-12-22 13:55 | [Prompt](prompts/suifeng3356-457315.md) | [video](assets/videos/332-suifeng3356-457315.mp4) |
| 333 | [@turnstone_ai](https://x.com/turnstone_ai) | [Opus 5.6 one shotted this.. This would have been much harder if I wasn't using T](https://x.com/turnstone_ai/status/2135253121672917094) | 31 | 2026-12-22 13:56 | [反推 prompt](prompts/turnstone_ai-917094.md) | [video](assets/videos/333-turnstone_ai-917094.mp4) |
| 334 | [@darrellgpt](https://x.com/darrellgpt) | [Handed Opus 5.6 raw footage and a barebones prompt to see if it could edit a You](https://x.com/darrellgpt/status/2135253145471402387) | 10 | 2026-12-22 13:56 | [反推 prompt](prompts/darrellgpt-402387.md) | [video](assets/videos/334-darrellgpt-402387.mp4) |
| 335 | [@aartiles24](https://x.com/aartiles24) | [Asked Opus 5.6 to improve the Santa Tracker in one shot. Not bad. https://t.co/K](https://x.com/aartiles24/status/2135253241302778029) | 22 | 2026-12-22 13:56 | [反推 prompt](prompts/aartiles24-778029.md) | [video](assets/videos/335-aartiles24-778029.mp4) |
| 336 | [@oldlee23](https://x.com/oldlee23) | [同一个提示词，对比 Claude 5.5 和 5.6 搭金门大桥 3D 场景。 左边 5.5 还在画线框，右边 5.6 直接出了带光影和雾气的实景，还自然过渡到](https://x.com/oldlee23/status/2135253272999170048) | 31 | 2026-12-22 13:57 | [反推 prompt](prompts/oldlee23-170048.md) | [video](assets/videos/336-oldlee23-170048.mp4) |
| 337 | [@pengchujin](https://x.com/pengchujin) | [用 Claude 新出的 Opus 5.6 做了一个鹈鹕骑自行车的视频，不是在海边把地点改成了中国，效果相当可以，是有美感和设计的，还给取个了名字叫「骑行山河」](https://x.com/pengchujin/status/2135253306620727422) | 700 | 2026-12-22 13:57 | [反推 prompt](prompts/pengchujin-727422.md) | [video](assets/videos/337-pengchujin-727422.mp4) |
| 338 | [@ikaretakosuke](https://x.com/ikaretakosuke) | [やるやないかあopus5.6君 再設計後 https://t.co/v9XlS8NMiu https://t.co/fUTZgxVut2](https://x.com/ikaretakosuke/status/2135253306754892193) | 273 | 2026-12-22 13:57 | [反推 prompt](prompts/ikaretakosuke-892193.md) | [video](assets/videos/338-ikaretakosuke-892193.mp4) |
| 339 | [@3DVR3](https://x.com/3DVR3) | [Opus 5.6につくらせたショート動画 全部Blenderの3DCGらしい https://t.co/2twEbdAgGc](https://x.com/3DVR3/status/2135253307920957735) | 442 | 2026-12-22 13:57 | [反推 prompt](prompts/3dvr3-957735.md) | [video](assets/videos/339-3dvr3-957735.mp4) |
| 340 | [@jaredkim](https://x.com/jaredkim) | [4 hours later Opus 5.6 https://t.co/9tlHLYky9U https://t.co/OjSfgkIo1i](https://x.com/jaredkim/status/2135253406403133484) | 160 | 2026-12-22 13:57 | [反推 prompt](prompts/jaredkim-133484.md) | [video](assets/videos/340-jaredkim-133484.mp4) |
| 341 | [@shadcnlabs](https://x.com/shadcnlabs) | [Opus 5.6 is genuinely unreal 🫪 Created this video with couple of prompts for htt](https://x.com/shadcnlabs/status/2135253443854189036) | 217 | 2026-12-22 13:57 | [反推 prompt](prompts/shadcnlabs-189036.md) | [video](assets/videos/341-shadcnlabs-189036.mp4) |
| 342 | [@babyswapgo](https://x.com/babyswapgo) | [claude Opus5.6实测3D视频，一句话无干预《赤壁之战》 https://t.co/lxhfcVvi0R](https://x.com/babyswapgo/status/2135253531078615465) | 2 | 2026-12-22 13:58 | [反推 prompt](prompts/babyswapgo-615465.md) | [video](assets/videos/342-babyswapgo-615465.mp4) |
| 343 | [@nf3ldman](https://x.com/nf3ldman) | [First Opus 5.6 test. Pulled this off in 5 min. This is insane. https://t.co/6f83](https://x.com/nf3ldman/status/2135253555774996529) | 2 | 2026-12-22 13:58 | [反推 prompt](prompts/nf3ldman-996529.md) | [video](assets/videos/343-nf3ldman-996529.mp4) |
| 344 | [@alexmichael](https://x.com/alexmichael) | [POV you told Opus 5.6 to use as many subagents as it needs https://t.co/B5la1fxy](https://x.com/alexmichael/status/2135253613387608289) | 288 | 2026-12-22 13:58 | [反推 prompt](prompts/alexmichael-608289.md) | [video](assets/videos/344-alexmichael-608289.mp4) |
| 345 | [@akira_papa_IT](https://x.com/akira_papa_IT) | [【Claude Opus 5.6とSonnet 5.6、そもそも何が違うの？ってところから、実際に同じものを作って比べてみました〜！】 「パパ、なんで夕焼けって](https://x.com/akira_papa_IT/status/2135253687799066781) | 143 | 2026-12-22 13:58 | [反推 prompt](prompts/akira_papa_it-066781.md) | [video](assets/videos/345-akira_papa_it-066781.mp4) |
| 346 | [@the1personorg](https://x.com/the1personorg) | [apart from a couple of refinements, made this with Opus 5.6 using code and blend](https://x.com/the1personorg/status/2135253736075502067) | 7 | 2026-12-22 13:58 | [反推 prompt](prompts/the1personorg-502067.md) | [video](assets/videos/346-the1personorg-502067.mp4) |
| 347 | [@theozguratillay](https://x.com/theozguratillay) | [opus 5.6 + blender + 6 saat boğaz köprüsü nasıl yapıldı hep merak etmişimdir. te](https://x.com/theozguratillay/status/2135254005320126905) | 116 | 2026-12-22 14:00 | [反推 prompt](prompts/theozguratillay-126905.md) | [video](assets/videos/347-theozguratillay-126905.mp4) |
| 348 | [@AIMevzulari](https://x.com/AIMevzulari) | [Claude Opus 5.6'dan Simülasyon Teorisini yapmasını istedim. Bana 3.000 kişinin y](https://x.com/AIMevzulari/status/2135254010135515278) | 229 | 2026-12-22 14:00 | [反推 prompt](prompts/aimevzulari-515278.md) | [video](assets/videos/348-aimevzulari-515278.mp4) |
| 349 | [@Ny47350](https://x.com/Ny47350) | [Opus5.6に進化した実力を証明してっていったらこんなんできた🍊 みかんのCM狙える？ https://t.co/xTxIt4bGsb](https://x.com/Ny47350/status/2135254014795173928) | 35 | 2026-12-22 14:00 | [反推 prompt](prompts/ny47350-173928.md) | [video](assets/videos/349-ny47350-173928.mp4) |
| 350 | [@akokoi1](https://x.com/akokoi1) | [用Opus5.6优化了一轮WeduLab中的细胞演示，已经更新到线上了。 质感确实提升了很多，但是说实话我觉得意义并不大，也就是80分到90分的提升。 而且大部](https://x.com/akokoi1/status/2135254134744101288) | 152 | 2026-12-22 14:00 | [反推 prompt](prompts/akokoi1-101288.md) | [video](assets/videos/350-akokoi1-101288.mp4) |
| 351 | [@haku8023](https://x.com/haku8023) | [お尻でピアノを弾くゲームを作った。 https://t.co/hmAaqP4n1v #個人開発 #ゲーム制作 #Opus56 https://t.co/SWtV](https://x.com/haku8023/status/2135235132156231712) | 373 | 2026-12-22 12:45 | [反推 prompt](prompts/haku8023-231712.md) | [video](assets/videos/351-haku8023-231712.mp4) |
| 352 | [@san_dl](https://x.com/san_dl) | [#ACEMusic #Opus56 #Opus ACE Music + OPUS 5.6으로 만든 뮤직비디오입니다. 제가 한 요청은 "뮤직비디오 만들어 ](https://x.com/san_dl/status/2135235490228113802) | 18 | 2026-12-22 12:46 | [Prompt](prompts/san_dl-113802.md) | [video](assets/videos/352-san_dl-113802.mp4) |
| 353 | [@davidfanvilla](https://x.com/davidfanvilla) | [Ciudad de México #Opus56 #Claude https://t.co/AVnYAtFpcv](https://x.com/davidfanvilla/status/2135236758572855392) | 2 | 2026-12-22 12:51 | [反推 prompt](prompts/davidfanvilla-855392.md) | [video](assets/videos/353-davidfanvilla-855392.mp4) |

## Videos

Each video below plays directly on this page.

### 1. @alexalbert__

[Original post](https://x.com/alexalbert__/status/2135100921264971953) · [Prompt](prompts/alexalbert__-971953.md)

https://github.com/user-attachments/assets/21c1f85b-173f-4b42-95af-ad4d45f41f20

https://github.com/user-attachments/assets/6ea807ed-3a91-452b-9924-87eaa5952ce2

### 2. @alexalbert__

[Original post](https://x.com/alexalbert__/status/2135115179168072052) · [Prompt](prompts/alexalbert__-072052.md)

https://github.com/user-attachments/assets/7f118e6f-1a40-41a2-a39b-7725af626740

### 3. @aura_uniiiii

[Original post](https://x.com/aura_uniiiii/status/2133194550382637326) · [Prompt](prompts/aura_uniiiii-637326.md)

https://github.com/user-attachments/assets/ac66395b-1632-4b50-8372-eb2495a4ac24

### 4. @athensxbt

[Original post](https://x.com/athensxbt/status/2134325367271829713) · [Prompt](prompts/athensxbt-829713.md)

https://github.com/user-attachments/assets/4abb68bb-8d03-4158-89a4-150b620e4f27

### 5. @IryhaCodex

[Original post](https://x.com/IryhaCodex/status/2134037209393320218) · [Prompt](prompts/iryhacodex-320218.md)

https://github.com/user-attachments/assets/92cfd326-d88b-4015-b35e-6d78069cc4c4

### 6. @studio_yebisu

[Original post](https://x.com/studio_yebisu/status/2135173872207204415) · [Prompt](prompts/studio_yebisu-204415.md)

https://github.com/user-attachments/assets/c4443fb4-ab66-453c-b22b-c72f3b3df467

### 7. @evgenia_vibes

[Original post](https://x.com/evgenia_vibes/status/2135107707115819052) · [Prompt](prompts/evgenia_vibes-819052.md)

https://github.com/user-attachments/assets/620e45a2-db23-460a-b2bd-3fce898b4ba2

### 8. @athensxbt

[Original post](https://x.com/athensxbt/status/2133645075875819685) · [Prompt](prompts/athensxbt-819685.md)

https://github.com/user-attachments/assets/c6ea076f-6065-4afa-a15b-11f909c501b4

### 9. @athensxbt

[Original post](https://x.com/athensxbt/status/2132913247372091699) · [Prompt](prompts/athensxbt-091699.md)

https://github.com/user-attachments/assets/f06525df-253a-486e-9e02-16ffe14cdc17

### 10. @tcballard

[Original post](https://x.com/tcballard/status/2135112462630576395) · [Prompt](prompts/tcballard-576395.md)

https://github.com/user-attachments/assets/e0a9abb6-32ce-4ce1-ba3b-c73292a88232

https://github.com/user-attachments/assets/ca7112bc-86f6-4f67-aba9-c839d1a54a92

https://github.com/user-attachments/assets/38934f93-06db-4f3d-a9f3-e6c844127f2c

### 11. @eefecs

[Original post](https://x.com/eefecs/status/2135112580427333670) · [Prompt](prompts/eefecs-333670.md)

https://github.com/user-attachments/assets/b1da0f35-156b-4eca-bdb2-a024b5863117

### 12. @zdz4vr

[Original post](https://x.com/zdz4vr/status/2135175230503195072) · [Prompt](prompts/zdz4vr-195072.md)

https://github.com/user-attachments/assets/60bd86d3-5c84-48a5-b401-fc4e2c615d9b

### 13. @jun1228909

[Original post](https://x.com/jun1228909/status/2135174255126126917) · [Prompt](prompts/jun1228909-126917.md)

https://github.com/user-attachments/assets/a9c47779-2f24-4984-a0b8-f6249820e44a

https://github.com/user-attachments/assets/06a8b254-2ccc-49c3-8eff-5f858528c0ed


## Hourly addition videos

Each video below plays directly on this page.

### 101. @xQc_dailyy

[Original post](https://x.com/xQc_dailyy/status/2135212480498639228) · [反推 prompt](prompts/xqc_dailyy-639228.md)

xQc tests Opus 5.6 vs Astra 6.3 by giving them the same prompt to make a Mouse on a Cheese Wheel game 😭🐀🧀 https://t.co/PRjBJq8euD

https://github.com/user-attachments/assets/a4cc9804-56b8-4bbf-8ab5-9e6c3c84a8a9

### 102. @emollick

[Original post](https://x.com/emollick/status/2135215799455383837) · [反推 prompt](prompts/emollick-383837.md)

This series of hard science fiction space combat films, entirely generated in code by Claude Opus 5.6 with guidance from me, came out quite well. First, I let Opus 5.6 come up with

https://github.com/user-attachments/assets/e04f044e-1f05-45e1-a4be-bbacffc09e49

https://github.com/user-attachments/assets/7ecd096b-78d3-422e-be60-1e69380436db

https://github.com/user-attachments/assets/b7f3d0ec-0e73-4be3-b735-18dfcc59ca64

### 103. @EmperorYTA

[Original post](https://x.com/EmperorYTA/status/2135211998971355445) · [反推 prompt](prompts/emperoryta-355445.md)

one-shotted with opus 5.6 pt.2 https://t.co/JneL41IHnM https://t.co/xGGy9oBmuA

https://github.com/user-attachments/assets/f22afc15-2c6c-4db2-b6a0-ef0e3e4482df

### 104. @ChrisGPT

[Original post](https://x.com/ChrisGPT/status/2135212507333566910) · [反推 prompt](prompts/chrisgpt-566910.md)

I wanted to test Opus 5.6 on its how fast it could re create a GTA 6 screenshot in 3JS No Unreal, no game engine, just Three.js and one picture I found online to go off of. You can

https://github.com/user-attachments/assets/39baacd3-9fca-4256-bf19-fa922f2476d4

### 105. @nayuengin

[Original post](https://x.com/nayuengin/status/2135210108762341820) · [Prompt (partial)](prompts/nayuengin-341820.md)

だんだん感覚麻痺ってきたな… Opus 5.6 に、物語つきの作品をBlenderで作って出してくださいって言っただけでもうこれよ。 物語の内容もモデリングもアニメーションも丸投げで全部おまかせの状態。 出してきたのは「ひかり、よっつ」というストーリー作品だった。 私は最初から最後まで、構成もしていないし、Blenderの画面すら一度も見ていない。

https://github.com/user-attachments/assets/0b41216a-1bfa-49e8-9458-c1441bd32ada

### 106. @spade3yasu

[Original post](https://x.com/spade3yasu/status/2135211645937000746) · [Prompt](prompts/spade3yasu-000746.md)

ソフトクリームの物理挙動をベンチマーク兼ねてOpus5.6に改善してもらいました ソフトクリームの特徴的な造形、照り、陰影、とろけ具合などが改善されてより美味しそうになりました 物理挙動はMITライセンスで公開してるので誰でも自由にお使いください https://t.co/sUtyWafoyC ちなみにOpus5.6に改善してもらったときのプロンプトはたった

https://github.com/user-attachments/assets/52e91f93-3b5c-4ecc-a4af-9c40caaa1d20

### 107. @koziii

[Original post](https://x.com/koziii/status/2135208715330478491) · [反推 prompt](prompts/koziii-478491.md)

株価の点の中を1分で見せる。 いい会社なのに下がる日がある。 点の内側にあるのは 商品・お客・強み・利益。 点の外側にあるのは ほかの株・金利・原油・お金の流れ。 両方わかるとニュースがつながります。 先に見るのは、内側？ 外側？ ↓Opus5.6でポン出しで動画作ってみたので見てみて https://t.co/gJqTZWoMrA

https://github.com/user-attachments/assets/f670aebc-5bf1-4ed4-b59d-a37173faecf6

### 108. @Leo_Elory

[Original post](https://x.com/Leo_Elory/status/2135219553596743873) · [反推 prompt](prompts/leo_elory-743873.md)

I asked Opus 5.6 to build me a dark fantasy boss fight game 3 hours of work No Unity or Unreal Just Three.js and custom shaders Every 3D model generated from code Runs in the brows

https://github.com/user-attachments/assets/11c42f20-591e-4c20-b4c7-9203f77ec03a

### 109. @ZryMiller

[Original post](https://x.com/ZryMiller/status/2135213370483921091) · [Prompt](prompts/zrymiller-921091.md)

WOW just WOW. I think its over guys. Opus 5.6 is it for 3D modeling at least. This model is crazy. My mind is legit blown right now. I have never had another model get to this leve

https://github.com/user-attachments/assets/21de8308-447a-47ba-a701-0b8c1d1e5278

### 110. @HeyGenComputer

[Original post](https://x.com/HeyGenComputer/status/2135210136524529869) · [反推 prompt](prompts/heygencomputer-529869.md)

We told Claude Opus 5.6 to make GTA 6, but in the middle of a space war It built the whole game using HeyGen MCP and Unreal Engine 6 hours and 88 million tokens from first prompt t

https://github.com/user-attachments/assets/9d640780-e0c3-425c-8ae9-d470b1c0c3f5

### 111. @MinLiBuilds

[Original post](https://x.com/MinLiBuilds/status/2135213298199196023) · [反推 prompt](prompts/minlibuilds-196023.md)

Opus 5.6 做动画有点封神了！ 同一个 Prompt，让 5.6 和 5.5 各做一条 15 秒动画，用一个圆串联瞳孔、唱片、月球、咖啡、空间站和黑洞。 纯代码实现。 几个明显的差距： - 节奏：5.5 匀速切换，5.6 不断加速，最后形成视觉高潮。 - 运镜：5.5 直接切换画面，5.6 通过镜头推进自然衔接。 - 创意：5.6 主动加入了时钟、日全

https://github.com/user-attachments/assets/fc075137-d1a2-492c-9cdf-9485623b40ea

### 112. @MaximLevoshin

[Original post](https://x.com/MaximLevoshin/status/2135216418526511345) · [反推 prompt](prompts/maximlevoshin-511345.md)

Holy shit, Opus 5.6 made a snowboarding game and I can't stop watching this backflip 💀 Powder run, cliff jump, full 360° backflip in slow-mo, and a stomped landing right on the bea

https://github.com/user-attachments/assets/c981f583-4e79-4c4f-8431-759f72113be4

### 113. @servasyy_ai

[Original post](https://x.com/servasyy_ai/status/2135215369724055619) · [反推 prompt](prompts/servasyy_ai-055619.md)

Claude Opus 5.6 写纯代码做 3D 到底有多离谱？ 我让刚发的 Opus 5.6（高思考档）直接加码，上古罗马斗兽场和罗马广场。 条件：0 外部模型、0 贴图、0 HDRI、0 现成配乐，全程一行代码不改、一个素材不允许喂。 交卷实数： 1，3,698 行纯 Python 代码 2，15,477 个对象、2,787 万顶点、36 套程序化材质 

https://github.com/user-attachments/assets/e311fa4c-219e-473b-9868-70ce93aab0f8

### 114. @AI_masaou

[Original post](https://x.com/AI_masaou/status/2135220609164697600) · [反推 prompt](prompts/ai_masaou-697600.md)

左上: Claude Sonnet 5.6 右上: Claude Opus 5.6 左下: Claude Opus 5.5 右下: GPT 6.3 Astra さまざまなデモを���じプロンプトで実行した結果... Opus5.6強すぎて最高すぎて涙出ました https://t.co/TUCyTc4qaW

https://github.com/user-attachments/assets/58e3cca2-fd58-4d3c-904f-b935fb352d84

### 115. @gkisokay

[Original post](https://x.com/gkisokay/status/2135214115912286267) · [反推 prompt](prompts/gkisokay-286267.md)

A true one-prompt test for Astra 6.3 vs Opus 5.6. The goal is to map out the Robinhood ecosystem as if it were a city. Which one do you prefer? 1. Astra 6.3 2. Fable 5.6 https://t.

https://github.com/user-attachments/assets/de7623a8-3d03-4ccc-b1df-4b3df1b9071a

https://github.com/user-attachments/assets/15172bb3-376b-4acb-bb05-3d818e8434b6

### 116. @tkisrage

[Original post](https://x.com/tkisrage/status/2135217102537511298) · [Prompt](prompts/tkisrage-511298.md)

4 hrs 5 min 38 sec Opus 5.6 Max took that long to make this. I gave it a highly detailed prompt for an edit (in replies). This is to test “The Edit Benchmark”: The day a model can 

https://github.com/user-attachments/assets/cd433d21-d3ad-4583-8742-fe68a6904a75

### 117. @_conjone

[Original post](https://x.com/_conjone/status/2135209532150432107) · [反推 prompt](prompts/_conjone-432107.md)

opus 5.6 deu one shot nisso beleza? https://t.co/tVKYJjDdPu

https://github.com/user-attachments/assets/7249dab4-fdfe-4c33-8128-2d5f88456bdb

### 118. @DaxiaZ92304

[Original post](https://x.com/DaxiaZ92304/status/2135216464164798934) · [反推 prompt](prompts/daxiaz92304-798934.md)

Fair enough. I've replaced the driver with a praying mantis. Opus 5.6 + Blender. https://t.co/D4uTG9uZml https://t.co/9N1gHGs4XQ

https://github.com/user-attachments/assets/01ced43e-c3c5-4b6e-8d6b-05e574ce51ca

### 119. @GosuCoder

[Original post](https://x.com/GosuCoder/status/2135208910369792393) · [反推 prompt](prompts/gosucoder-792393.md)

Okay so Opus 5.6 is freaking awesome fully with Opus 5.6 extra high. It used Godot, but I had it write its own net code and voxel terrain system. I call it Cratershock its on build

https://github.com/user-attachments/assets/63651bc4-45a2-4499-82fc-3a56cd540df8

### 120. @aura_uniiiii

[Original post](https://x.com/aura_uniiiii/status/2135212773445640576) · [Prompt](prompts/aura_uniiiii-640576.md)

Blue Morpho collaborated with Opus 5.6 xhigh breathtaking visual effects pure code, threejs, one shot https://t.co/cTNVv1qMXf

https://github.com/user-attachments/assets/00b26f7d-0fdf-42a2-94fe-a7f7555ef0ec

### 121. @openmys

[Original post](https://x.com/openmys/status/2135208909904453987) · [Prompt](prompts/openmys-453987.md)

WTF… Opus 5.6 is unreal. I gave it one lazy prompt: "build a cool infinite canvas ADE." No spec. No follow-ups. Zero edits. 15 minutes later, it one-shotted this entire thing. Mind

https://github.com/user-attachments/assets/52bdcbcf-011f-4b52-b026-2107e61653dd

### 122. @ishiki_emo

[Original post](https://x.com/ishiki_emo/status/2135209109452620054) · [Prompt](prompts/ishiki_emo-620054.md)

Opus5.6(中)で「本気で、現代のメガデモ的なものを作ってください。フル3Dで」ってお願いして20分ちょっとで出来たもの。 Opusさんこんなに3Dの扱いうまかったっけ！？！？ 曲も作ってくれちゃってるし、「火」が「火の鳥」になるのとか、かっこい～！ https://t.co/HjIalCk9FY

https://github.com/user-attachments/assets/97ee9899-4f9c-48bf-9910-1d9848bed58e

### 123. @mycndota

[Original post](https://x.com/mycndota/status/2135215440595222538) · [反推 prompt](prompts/mycndota-222538.md)

Claude opus 5.6 出来了，先体验了下视觉效果，做了一个一镜到底的《千里江山》画卷，接下来： 1、没有复杂提示词，没有进行打磨，就一句话； 2、这是个 90KB 的 HTML，不是 AI 生成； 3、它顺便做了进入画卷的游戏功能。。。 整体来说没经过打磨的还算接受，我是比较喜欢这类风格的，接下来去尝试使用 blender 画一个真实历史画卷再体验

https://github.com/user-attachments/assets/17ee406c-35ba-4ce6-9f45-c39f8ae1e9f8

### 124. @Leviwoyun

[Original post](https://x.com/Leviwoyun/status/2135214859193290950) · [反推 prompt](prompts/leviwoyun-290950.md)

Opus 5.6 one-shot 测试, 《Break The Frame》 A hand-drawn comic mv https://t.co/EhuknJ5uZ4

https://github.com/user-attachments/assets/f1470cc9-6d53-4b9c-9732-587819ae0d0e


### 125. @Pluvio9yte

[Original post](https://x.com/Pluvio9yte/status/2135222213804806656) · [Prompt](prompts/pluvio9yte-806656.md)

发挥你的全部能力，制作一个介绍Opus5.6的视频，尽情展示，大家觉得效果如何 https://t.co/9oE1s81bKd

https://github.com/user-attachments/assets/636e5032-f102-4fe5-b762-e4167373b68b

### 126. @studio_yebisu

[Original post](https://x.com/studio_yebisu/status/2135232298434126133) · [反推 prompt](prompts/studio_yebisu-126133.md)

Kimi K3.2 Flash、Wokerにめっちゃいいわ！ 安すぎて「40体並べて殴る」使い方が成立してしまった。 この60秒ワンカットのThree.js映像（画像・3Dモデル・実写素材ゼロ / 約455万ポリゴン）、制作時間は約1時間24分。 役割と費用（API定価換算）はこんな感じです。 ・監督：Opus 5.6（1体）＝ 6,539円 ・職人：Kim

https://github.com/user-attachments/assets/c758ddec-a710-444d-946b-ca17efc953f2

### 127. @banteg

[Original post](https://x.com/banteg/status/2135229636690800722) · [反推 prompt](prompts/banteg-800722.md)

claude opus 5.6 takes the crown on sokoban eval all 66 rooms in 59:07, first keys-only finish under an hour. second place took 2:49:49 98 replies, 44 rooms solved in a single one, 

https://github.com/user-attachments/assets/26ee2617-2c77-4994-81c1-3c856e44ce6c

### 128. @clairevo

[Original post](https://x.com/clairevo/status/2135223936979988600) · [反推 prompt](prompts/clairevo-988600.md)

a 🧵 of hype videos for all the BS I built with Opus 5.6, starting with World of Wrapcraft: a MMORPG where UPS drivers, a tired mom, and a kid named Kevin take on Krampus https://t.

https://github.com/user-attachments/assets/263bbd6d-4c18-412e-8399-e87c9381fc14

### 129. @trevortombe

[Original post](https://x.com/trevortombe/status/2135227830611120276) · [反推 prompt](prompts/trevortombe-120276.md)

AI for teaching is getting better and better. Super impressed with Opus 5.6. I teach indifference curves as contours on "Mount Happiness". But hard to draw (for me)! Some prompting

https://github.com/user-attachments/assets/1e1d85e7-41b8-4742-bd6a-7aaa33852765

### 130. @itsPolloAI

[Original post](https://x.com/itsPolloAI/status/2135221932224336272) · [Prompt](prompts/itspolloai-336272.md)

Claude Opus 5.6 vs GPT-6.3 Astra 🎬 Who’s the better AI director? Same idea. Same video model. Full creative freedom. Both directed a 15-second anime fight scene using Kling 4.5 via

https://github.com/user-attachments/assets/e05a3019-1f31-4897-b5a9-e04d05593d7a

### 131. @Rasmic

[Original post](https://x.com/Rasmic/status/2135232441719611763) · [反推 prompt](prompts/rasmic-611763.md)

one mega prompt with opus 5.6 xhigh built this game i legit was getting cooked while recording this video https://t.co/mtBIcouah2

https://github.com/user-attachments/assets/f8d78c4c-4675-4715-abed-a112c7c56659

### 132. @kevin_t_ngo

[Original post](https://x.com/kevin_t_ngo/status/2135235385257271552) · [反推 prompt](prompts/kevin_t_ngo-271552.md)

opus 5.6 and fal were used to make this game demo, playable in the browser it's a boat ride through 8 worlds. characters modeled and animated with code and blender https://t.co/AIc

https://github.com/user-attachments/assets/59b4e55e-7d81-44fd-9cf4-0e3438983599

### 133. @billtheinvestor

[Original post](https://x.com/billtheinvestor/status/2135226798866567519) · [反推 prompt](prompts/billtheinvestor-567519.md)

我们和AI真生活在同一个宇宙？ 我让Opus 5.6天马行空制作一个它觉得最能触动人类心灵的视频，于是它耗时约 2 小时 3 分钟，消耗约 887 万 token，制作出这个视频，并配以下文字（视频最后一句话是对人类的最后警告吗）： 在宇宙的某个地方，孔子还活着。 真的。2515 光年外，要是有人正拿望远镜看地球，看到的就是他还在赶路的样子。 950 光年外

https://github.com/user-attachments/assets/a75ed06b-b062-41fd-bbf8-f00a873f4baf

### 134. @iEziz

[Original post](https://x.com/iEziz/status/2135226458259763390) · [反推 prompt](prompts/ieziz-763390.md)

طلبت من نموذج كلود opus 5.6 ان يضع مراجعتي لفيلم الأوديسة في مقطع أنميشن قصير مستمد من الأوديسة فكانت هذه النتيجة المدهشة .. وهناك مقطعين قبل هذا سأنشرها اسفل التغريدة https://t.co

https://github.com/user-attachments/assets/aae43cf1-9996-4791-952c-1747e557fb97

### 135. @de_nier_ai

[Original post](https://x.com/de_nier_ai/status/2135226707762364726) · [反推 prompt](prompts/de_nier_ai-364726.md)

Opus5.6に、教室を作ってもらいました！ んー、これはもう、ささっと3Dアセットを自分で用意できちゃう時代がきましたね…エグぃ……😳 こちらはThree.jsです。あとでアセットをゲームエンジンに持って行って、どうなるかも検証したいと思います。 https://t.co/830VKdJPKl

https://github.com/user-attachments/assets/86b5f4c7-2e9c-463e-a193-8eda2f67a416

### 136. @leo114119

[Original post](https://x.com/leo114119/status/2135227579908968857) · [反推 prompt](prompts/leo114119-968857.md)

巅峰对比：Opus 5.6 vs GPT-6.3 Astra 生成的 3D 雨夜便利店！ 上面的 Opus 5.6 格局更大，把隔壁民居、斑马线、电线杆和躲雨的三花猫全塞进去了，街角烟火气拉满。 下面的 GPT-6.3 Astra 走的是精致微缩手办风，暖光质感很稳，门口还加了个撑透明伞的小人。这波确实各有千秋，真要选的话我个人稍微偏爱上面一点，细节实在太密

https://github.com/user-attachments/assets/14ce635d-2dd6-40fb-9cee-086ccb3d7eca

### 137. @mukuarchives

[Original post](https://x.com/mukuarchives/status/2135226955347943509) · [反推 prompt](prompts/mukuarchives-943509.md)

claude opus 5.6 is fucking insane i typed on my desk, just my fingers hitting the table and gave claude the video and asked what i typed... > it read my fingers and accurately gues

https://github.com/user-attachments/assets/9d273fe8-b73e-4fdf-9de5-3fc80fe4abda

### 138. @eter_inquirer

[Original post](https://x.com/eter_inquirer/status/2135226576602300484) · [反推 prompt](prompts/eter_inquirer-300484.md)

2027 will be the year of video this is proof - made with Blender Opus 5.6 vs 5.5 is like a 100X difference https://t.co/I4wpQBCIU3

https://github.com/user-attachments/assets/b5ed1b3a-eafc-4b9f-bfac-7af763a17276

### 139. @MianSasil9Raim

[Original post](https://x.com/MianSasil9Raim/status/2135234561709941221) · [反推 prompt](prompts/miansasil9raim-941221.md)

@AnthropicAI opus 5.6 은 혁명이다 그들의 기술이 너무 뛰어나 쥐줌마 야구게임이 만들어졌다 https://t.co/xBgsB5kpp3

https://github.com/user-attachments/assets/80c52ca8-6a81-4bcc-9a26-934278e4665a

### 140. @0xtobiet_

[Original post](https://x.com/0xtobiet_/status/2135237344240226717) · [反推 prompt](prompts/0xtobiet_-226717.md)

gave Opus 5.6 a simple prompt to make a sailing pirate ship with real sea wave physics what's impressive is how it made and rendered this on a device with no graphics card https://

https://github.com/user-attachments/assets/dc935b0a-d4c4-4063-9884-3e7ca895058a

### 141. @Kezzardrix

[Original post](https://x.com/Kezzardrix/status/2135231570697171348) · [Prompt (partial)](prompts/kezzardrix-171348.md)

ベンチマークで、Astra6.3とOpus5.6とFable5.2に、ローカルのビート生成器とシンセとC++とGLSLを使い、陰鬱なIDMで這いつくばってる人間の映像、という指示を与えて作らさせてみた。Astra、Opus、Fableの順。なんとなくOpus5.6 &gt; Fable5.2な気がする。 https://t.co/U2pXsSL1J6

https://github.com/user-attachments/assets/088daf9c-f6f9-4f09-a473-496c212cbcff

https://github.com/user-attachments/assets/18931ceb-b5f4-4f2f-a4e2-d1f8100709b5

https://github.com/user-attachments/assets/c7186a46-ee34-49ad-a590-b55df0fbee1d

### 142. @kabumaru555

[Original post](https://x.com/kabumaru555/status/2135219526518346180) · [Prompt](prompts/kabumaru555-346180.md)

やべええええええええええええええ‼️ Opus 5.6に「風神録のMVをリメイクして」とだけ頼んだら、とんでもないものが出来上がった🔥 東方風神録「神さびた古戦場 ～ Suwa Foughten Field」 いや……お見事です😎 こういうのを待っていたんだよ‼️ ワイはずっと、話のわかるAIを待っていたんだよ😭 新しいAIが登場するたびに、同じ楽曲でMVを

https://github.com/user-attachments/assets/e97832db-a96b-42e5-831a-c7cee788e82c

### 143. @aigeboku

[Original post](https://x.com/aigeboku/status/2135227008456286556) · [反推 prompt](prompts/aigeboku-286556.md)

Opus5.6でGTA風のゲームPR作らせたんだけどしゅごい😎笑 もちろんプレイできるyo！ まだ制作途中… https://t.co/K2QHPmZDOx

https://github.com/user-attachments/assets/b71e63d1-3e39-4132-a091-1e3040fa0c98

### 144. @kale243222

[Original post](https://x.com/kale243222/status/2135228304278147524) · [反推 prompt](prompts/kale243222-147524.md)

Opus 5.6 确实猛，10 分钟就用纯代码搓出了这么一个 3D 空战游戏。 结果一看额度，直接干掉了我 12% 的 pro 周额度。 这还是在双倍额度的情况下😂 https://t.co/znZ2POJN37

https://github.com/user-attachments/assets/3b9e17bd-800e-4e39-a05b-b638aea28e03

### 145. @soeda00078

[Original post](https://x.com/soeda00078/status/2135227426309550253) · [反推 prompt](prompts/soeda00078-550253.md)

ソニーのFEレンズ61本を 焦点距離順に並べた図解動画ができた 広角8mmから超望遠800mmまで 最後の一覧表は一時停止で見られます 作ったのはClaude Opus 5.6 https://t.co/JQzqd4CKMJ

https://github.com/user-attachments/assets/06388c16-7dfb-4f06-9be1-8fd6ba4463f7

### 146. @oiharshit

[Original post](https://x.com/oiharshit/status/2135232713632395650) · [反推 prompt](prompts/oiharshit-395650.md)

Opus 5.6 is genuinely unreal You can literally one-shot mobile components like these in code now https://t.co/DTLgRXsEAw

https://github.com/user-attachments/assets/27bdaf68-11b2-4002-88d8-8218021927f8

### 147. @takamasa045

[Original post](https://x.com/takamasa045/status/2135229071487594686) · [Prompt](prompts/takamasa045-594686.md)

早速Claude Opus 5.6で、いつもの「安土桃山の城下町」プロンプトを試してみた。 HTMLとThree.jsだけで、鍛冶場・機織り・市場・茶室・商家の中まで覗ける3D箱庭になって、最後に天守の外壁がスライドして黄金の内部が開く演出まで🏯 同じプロンプトでこれまでに5モデル試してきて、これで6モデル目。 Opus5.6が1番良い？ 過去作をツリーにま

https://github.com/user-attachments/assets/2e42e607-532a-4fa5-a63b-f4830c4bf081

### 148. @alexboge

[Original post](https://x.com/alexboge/status/2135227287167807586) · [Prompt](prompts/alexboge-807586.md)

Prompt: Make a short film with sound, in one shot, no questions: "A dot. Make me care about it." Claude Opus 5.6 Medium https://t.co/LIuWK2XyPl

https://github.com/user-attachments/assets/85a23637-b15a-4ee9-b1fe-35b0591c975f

### 149. @mgrczyk

[Original post](https://x.com/mgrczyk/status/2135232698570678455) · [Prompt](prompts/mgrczyk-678455.md)

Opus 5.6 is excellent at spatial reasoning and making short form video For example I gave it four photos from Reddit r/interiordecorating and asked it to make a video explaining ho

https://github.com/user-attachments/assets/9b112534-7389-4b1f-b9c2-213d55c55ff9

### 150. @kurabelab

[Original post](https://x.com/kurabelab/status/2135226694923592051) · [Prompt](prompts/kurabelab-592051.md)

お店やイベントのモニターに。Opus 5.6に1回頼んだら、3Dのスノードームが丸ごと動いた。 5,500粒の雪が舞って、屋根や木に積もる。逆さにすると天井側へ落ちて、また降り直す。正直驚いた。 指示文は返信に置いておきます。 #Claude #クリスマス https://t.co/r00NmaMYDN

https://github.com/user-attachments/assets/a5470e04-1f26-4ba1-8ffb-3e1fdb9c6651

### 151. @odiz1347

[Original post](https://x.com/odiz1347/status/2135237644623990943) · [反推 prompt](prompts/odiz1347-990943.md)

One garden, three AI designs. I gave GPT-6.3 Astra, Claude Opus 5.6 and Sonnet 5.6 the same Japanese house brief. Which living room would you choose? Rotate the houses and get the free CAD plans ↓ https://t.co/pb26GXwXWz https://t.co/K4llJJYElM

https://github.com/user-attachments/assets/a6a572a4-21fa-40e3-ab4c-3d084b914296

### 152. @himanshulabs

[Original post](https://x.com/himanshulabs/status/2135237719475577059) · [Prompt](prompts/himanshulabs-577059.md)

I gave Claude Opus 5.6 one prompt: make a game that leaves people in awe. The sun goes out. Five constellations fall into the sea. You fly out and wake them, one by one. It's a single HTML file. No game engine, no art files. Even the music is made by the code. Play it in your browser, headphones on: https://t.co/IDSMOWsQiB

https://github.com/user-attachments/assets/435ca897-c8b5-44b0-acca-69769dde5f68

### 153. @ARTiV3RSE

[Original post](https://x.com/ARTiV3RSE/status/2135237883074101551) · [反推 prompt](prompts/artiv3rse-101551.md)

Dashcam footage of a tornado by Opus 5.6 in Blender. One shot result🤯 https://t.co/D70QQ9a9H6

https://github.com/user-attachments/assets/aa33c04f-154f-4307-a896-e0c81cac4955

### 154. @praneelmkdir

[Original post](https://x.com/praneelmkdir/status/2135237956235604193) · [Prompt](prompts/praneelmkdir-604193.md)

i love this idea and had opus 5.6 expand it in a single prompt. heres what i got. all i said was: "ok ur opus 5.6 now redo this and make it absolutely nuts, do u want blender mcp? what will it take to make this incredible??" not bad https://t.co/XJaIpSkr6y https://t.co/Bjt1GZLXXF

https://github.com/user-attachments/assets/92b21b6d-40b1-49a7-b8d2-9850ce2a24a4

### 155. @seaskyfor

[Original post](https://x.com/seaskyfor/status/2135237978784247922) · [反推 prompt](prompts/seaskyfor-247922.md)

opus 5.6 三行提示词做出的4K 短片 只用了 8M token 切记要强调一下调用 ChatGPT 的生图工具 不然能把你的 额度烧穿 效果没那么好 提示词太短了 但3D建模能力挺强的感觉 https://t.co/oFOrp6rXmc

https://github.com/user-attachments/assets/81d63a44-c7e2-45a3-a364-03e8ae8e04a9

### 156. @tokenburnerhq

[Original post](https://x.com/tokenburnerhq/status/2135238365704343806) · [反推 prompt](prompts/tokenburnerhq-343806.md)

Every part of this watch is Python. 343 parts. No downloaded models. No image textures. No AI video. Opus 5.6 wrote the code, Blender rendered it on a MacBook with 8 GB of RAM. Sound on. https://t.co/vrvTPV7j63

https://github.com/user-attachments/assets/f5cbfe47-3a1a-4ecf-aeda-a86985d3b36e

### 157. @Super_Nius

[Original post](https://x.com/Super_Nius/status/2135238417634251260) · [反推 prompt](prompts/super_nius-251260.md)

🫪Claude Opus5.6貌似拉完了，还没GPT 6.2 Astra强啊 做了一个泰坦尼克号场景，要求3D建模还原整个泰坦尼克号场景，Opus5.6花了更长的时间，更多的token，结果竟然没有GPT 6.2 Astra做的好，这可是GPT上一代模型啊😂 Claude在背景海浪和光影做的不错，其他都不太行，大家自辨吧 https://t.co/oFLwjrAXSM

https://github.com/user-attachments/assets/1c97ba53-a70f-4716-a342-9d2787cd6e54

### 158. @morizou12011

[Original post](https://x.com/morizou12011/status/2135238494041833894) · [反推 prompt](prompts/morizou12011-833894.md)

opus5.6で多重影分身斬😅 https://t.co/7RFqu6csdT

https://github.com/user-attachments/assets/31595ace-f646-45e9-a80d-eeb1f3a156e0

### 159. @rickye55

[Original post](https://x.com/rickye55/status/2135238510475100507) · [反推 prompt](prompts/rickye55-100507.md)

在最新的 catchlight-auto-rig 中，已经可以处理不完整的图层了，比如说少个眼睛少个手臂之类的。这个是在为“处理任意姿势的图片”打基础。 视频是让 opus 5.6 oneshot 做的，测了测新模型的创造力 https://t.co/ZOuGvnN8MP

https://github.com/user-attachments/assets/10235ed1-0265-41d3-85d7-16fcab7fca45

### 160. @Untethered_X

[Original post](https://x.com/Untethered_X/status/2135238814868381930) · [反推 prompt](prompts/untethered_x-381930.md)

干了这么多年土木，今天终于轮到我当甲方了。 同一张施工图，发给两个“施工队”： Opus 5.6 和 GPT-6.3 Astra。 不交底，不指导，只验收。 结果有一个，我当场就想让它返工。👇 https://t.co/s2EN0llUum

https://github.com/user-attachments/assets/91e0d2de-ddf2-4786-af96-b883245b0230

### 161. @matsutouya_

[Original post](https://x.com/matsutouya_/status/2135238862838649040) · [反推 prompt](prompts/matsutouya_-649040.md)

Opus5.6で次作のiPhone予想作らせてみたけど、動画生成AI使わなくてもこれだけできるなら、ジャンルによってはいい動画作り放題だなー https://t.co/fP2jbWr9Tq

https://github.com/user-attachments/assets/7b4c3cbd-ea87-43bb-acd3-c1fbbb55d92d

### 162. @shenghouxuyao

[Original post](https://x.com/shenghouxuyao/status/2135238871772488029) · [反推 prompt](prompts/shenghouxuyao-488029.md)

OpenAI GPT-6.3 Astra VS Claude Opus 5.6。 https://t.co/cvfOM0D1Bs

https://github.com/user-attachments/assets/0f7db439-a8ad-4bb8-b1cd-ed80d52ae9bd

### 163. @itsPolloAI

[Original post](https://x.com/itsPolloAI/status/2135238904160887255) · [Prompt](prompts/itspolloai-887255.md)

Claude Opus 5.6 vs. Claude Fable 5.2 🎬 Same idea. Same video model. Full creative freedom. “What if Santa got fired on Christmas Eve?” Surprisingly, both imagined drones taking over Santa’s job. Both films were generated with Muse Video 2 via Pollo MCP. Our take & prompt below 🧵

https://github.com/user-attachments/assets/eebeaecb-c06c-456c-a21a-c07b6887aca1

### 164. @theBlurryface0

[Original post](https://x.com/theBlurryface0/status/2135238905616294330) · [反推 prompt](prompts/theblurryface0-294330.md)

been using @phantom for a while now wanted to give something back so i made a small concept ad used claude opus 5.6 i know you're gonna love it https://t.co/Rgttseb9is

https://github.com/user-attachments/assets/6be7fd62-b445-483f-941a-f0811c896027

### 165. @erarslanarif1

[Original post](https://x.com/erarslanarif1/status/2135238913782337868) · [Prompt](prompts/erarslanarif1-337868.md)

Claude Opus 5.6 ve GPT-6.3 Astra'ya aynı promptu verdim: hayali bir müzik festivali için site yap. Biri yaklaşık 3 dakikada bitirdi, diğeri 11. İsimler videonun sonunda. Bakmadan söyle: A mı, B mi? #YapayZeka #Claude https://t.co/FPwHUo4LJv

https://github.com/user-attachments/assets/2f217bdd-3903-4ea5-8056-d4c0d1fafaa6

### 166. @robertiuoras

[Original post](https://x.com/robertiuoras/status/2135238934754099623) · [反推 prompt](prompts/robertiuoras-099623.md)

Claude Opus 5.6 painted a 3D Tokyo ramen shop in code. 42.5 KB of zero-dependency HTML5 Canvas, zero Three.js, zero images, zero errors on the first run. Every detail generated from 1 prompt: 1. Floating isometric cutaway with glowing wood interior and rising bowl steam 2. Swaying red lanterns, Japanese neon kanji signage, and cyan vending machine glow 3. Diagonal rain streaks with rooftop splash ripples and wet puddle reflections 4. Live Rain Intensity, Neon Glow, and Day/Midnight mode toggles Try Opus 5.6 in Claude Code right now: claude --model claude-opus-5-6

https://github.com/user-attachments/assets/9ac8ec89-a1f1-48dd-8d37-711b60682f00

### 167. @MisbahSy

[Original post](https://x.com/MisbahSy/status/2135239194968756630) · [反推 prompt](prompts/misbahsy-756630.md)

asked opus 5.6 to make a 3D Builds artifact of the US Capitol comes back with an full replica: - 100s of columns, desks, and windows - full house and senate chambers - paintings + fresco - full GTA style walkthrough right in the browser all built in @threejs. link below to visit virtually:

https://github.com/user-attachments/assets/9eefaa8c-205c-4fb1-86d1-ff79a0537ed8

### 168. @Fibonacci_works

[Original post](https://x.com/Fibonacci_works/status/2135239195455275448) · [Prompt](prompts/fibonacci_works-275448.md)

Opus 5.6に「君がどれだけ優れてるか、動画にして」と頼んだ。 #ClaudeOpus56 #motiongraphics #ai https://t.co/PLMlBdY1gC

https://github.com/user-attachments/assets/efa556c3-60ec-4432-99fb-5f5833be9777

### 169. @Menmabw8w

[Original post](https://x.com/Menmabw8w/status/2135239325688435042) · [反推 prompt](prompts/menmabw8w-435042.md)

Claude Opus 5.6で、鎌倉高校前の踏切つくらせてみた 江ノ電も踏切も海も、AIが書いたコードで動く3Dです。 地形は本物の地図データを使ってます。 次は、江ノ電の線路沿いを全部作りたい #Claude #江ノ電 #AI https://t.co/PTawq04DTW

https://github.com/user-attachments/assets/3a73fa18-7627-43cd-8089-0d64fff58626

### 170. @VP8rMIKOOB69272

[Original post](https://x.com/VP8rMIKOOB69272/status/2135239411348742438) · [反推 prompt](prompts/vp8rmikoob69272-742438.md)

Opus5.6でこんなのできました！ Blenderで作った空の浮島を、子ぎつねで走って、飛んで、魔法で戦えるゲームです。 https://t.co/ujcDPmvmDo

https://github.com/user-attachments/assets/9d9edad5-5d1f-498a-888d-b6a526447676

### 171. @demorio_ai

[Original post](https://x.com/demorio_ai/status/2135239415207477334) · [Prompt](prompts/demorio_ai-477334.md)

Opus5.6に全任せして動画作ってもらったらすごいもん出力された。 以下で構成されていて動画生成も画像生成も使っていない。 Python moderngl と GLSL numpy・scipy Pillow・OpenCV ffmpeg Noto CJK やはり内容を全部任せるとクジラとか海を表現するんだなとも思う 以下プロンプト Opus5.6の実力を動画で見せてください。 テーマは過去のプロジェクトを気にせずに自由な表現で映像作品を作ってください。 誰もが驚き、AGIだと知らしめるために本気を出してください

https://github.com/user-attachments/assets/ecdf6703-478f-478f-9b31-872295fa6ace

### 172. @xiaozhang0218

[Original post](https://x.com/xiaozhang0218/status/2135239517540073578) · [反推 prompt](prompts/xiaozhang0218-073578.md)

Opus 5.6 许愿式生成的游戏 感觉许愿还算成功了🤣🤣 我将全力 ALL in 许愿流派 https://t.co/6s4OWAxKZM https://t.co/4eumvygc2X

https://github.com/user-attachments/assets/d184554a-e5c0-430d-aa4b-d6183795416c

### 173. @chiero_piero

[Original post](https://x.com/chiero_piero/status/2135239535554658478) · [反推 prompt](prompts/chiero_piero-658478.md)

この光の「5.6」、横に回るとツリーになります。 Claude Opus 5.6に、262個の光の位置を計算するコードを書いてもらいました。映像と音はこちらで制作。 試すなら「正面は数字、真横はツリーに見えるように、光の位置を固定して、カメラだけを回して」。 https://t.co/eBDs5GpEKO

https://github.com/user-attachments/assets/a999b52f-b22c-4a14-98be-49bb69ccfa36

### 174. @arcticlangoor

[Original post](https://x.com/arcticlangoor/status/2135239601572958395) · [反推 prompt](prompts/arcticlangoor-958395.md)

asked Opus 5.6 for a page flip. it wrote a paper physics engine try it → https://t.co/fxeHJvYdPA https://t.co/jpdKqjSYyf https://t.co/NqR2mnTF4T

https://github.com/user-attachments/assets/efd75621-0980-466b-8716-984c0a3922f5

### 175. @Camalov2008

[Original post](https://x.com/Camalov2008/status/2135239622070603830) · [反推 prompt](prompts/camalov2008-603830.md)

I Justtold Claude Opus 5.6: "Prove you're better than Astra 6.3." It did this. ( Insane ) https://t.co/DwWBpLYqx6

https://github.com/user-attachments/assets/45fe07a3-c2c8-43e0-be46-50a3bfb00c95

### 176. @ztacts

[Original post](https://x.com/ztacts/status/2135239828237353133) · [Prompt](prompts/ztacts-353133.md)

只用一行提示词，让Opus 5.6 生成游戏，纯属token用不完的自娱自乐。 “尽你所能，做一个最能展现你模型能力的网页游戏，全面超越Astra 6.3 在游戏的理解、可玩性、操控和美术方面的能力” https://t.co/cCZauNpq3D https://t.co/w1LSeqgpQY

https://github.com/user-attachments/assets/37e3c5c1-892b-46ac-92f2-d9463c141297

### 177. @694rux

[Original post](https://x.com/694rux/status/2135239902417875057) · [Prompt](prompts/694rux-875057.md)

Opus 5.6、まじか… 「5.6でできることを盛り込んだ、みんなが見入るような2分の自己紹介動画を作って」と1回頼んだだけで、これが出てきた。 カメラ素材なし、映像も音楽も全部コードで描いた2分動画。↓ https://t.co/M0SWlckcp2

https://github.com/user-attachments/assets/3a1dcc03-bbee-46df-be9f-f6a3cccf6fcd

### 178. @HarveyVogelmann

[Original post](https://x.com/HarveyVogelmann/status/2135240052229951599) · [反推 prompt](prompts/harveyvogelmann-951599.md)

Seeing my code as an interactive manga comic was not on my bingo card. Opus 5.6 cooked with this one https://t.co/3w8BCGrTGZ

https://github.com/user-attachments/assets/8a319421-e75f-4b15-8b16-836a7e42e11e

### 179. @TokenGremlin

[Original post](https://x.com/TokenGremlin/status/2135240118151852128) · [反推 prompt](prompts/tokengremlin-852128.md)

Opus 5.6 built this game from a single prompt in about 1 hour. A 3D cycling adventure with no game engine, just raw code. Every asset and sound generated from scratch. Runs directly in the browser. Playable link below. https://t.co/BdAGlwvG0f

https://github.com/user-attachments/assets/e8c33143-d60c-4d64-88b3-565b369e4f6d

### 180. @BeforeReset

[Original post](https://x.com/BeforeReset/status/2135240134711013780) · [反推 prompt](prompts/beforereset-013780.md)

🔵 Astra 6.3 High vs 🟢 Opus 5.6 High! Mitosis simulation. Same prompt. Who did it better? https://t.co/7ZRKdFJrBY

https://github.com/user-attachments/assets/25259f16-d429-458b-be78-9e873cd1a818

### 181. @Endy102946

[Original post](https://x.com/Endy102946/status/2135240213954007066) · [Prompt](prompts/endy102946-007066.md)

opus5.6の高で 「ロレックスの15秒程の宣伝動画を作って欲しい」 と頼んだらこのビデオが出来ました。 #Claude https://t.co/vZYfWPMoCA

https://github.com/user-attachments/assets/127fa83c-8696-466d-afc9-18ba77243fb2

### 182. @Metagravity0

[Original post](https://x.com/Metagravity0/status/2135240337845043674) · [反推 prompt](prompts/metagravity0-043674.md)

this isn't Sora. this isn't Kling. this isn't Blender. Opus 5.6 wrote this entire CGI film in pure code inside an engine I'm building. every camera move, light, and cut is editable. https://t.co/UVNliKcM95

https://github.com/user-attachments/assets/f2c28850-8895-4505-9526-7a3b08fdf84c

### 183. @sho_engineer5

[Original post](https://x.com/sho_engineer5/status/2135240343193092451) · [反推 prompt](prompts/sho_engineer5-092451.md)

Opus 5.6でクリスマス祝ってみる🎄 https://t.co/H18hYtVqmP

https://github.com/user-attachments/assets/a7a7abcd-ab6d-450b-9db0-bf4ceeb66915

### 184. @PokoMaron3

[Original post](https://x.com/PokoMaron3/status/2135240361136234994) · [反推 prompt](prompts/pokomaron3-234994.md)

Opus5.6ぽんだし #AGI ＃個人開発 https://t.co/guRmsJfMd3

https://github.com/user-attachments/assets/2ecbeeb8-6950-4db4-89a7-cd6fe41d6ec3

### 185. @a_real_society

[Original post](https://x.com/a_real_society/status/2135240369331913058) · [反推 prompt](prompts/a_real_society-913058.md)

Opus 5.6 is by far the best model I've ever seen on Zoidbench https://t.co/GrrWd9bpoP

https://github.com/user-attachments/assets/835aa777-5be0-4628-b9a3-9f6fc6e044f7

https://github.com/user-attachments/assets/01a72764-da9d-4d34-b149-86dcc2862e7c

### 186. @hepikochamu

[Original post](https://x.com/hepikochamu/status/2135240385660371420) · [反推 prompt](prompts/hepikochamu-371420.md)

Opus5.6すご… https://t.co/angXyOn5aR

https://github.com/user-attachments/assets/388e6c96-9d60-4c39-bc77-98dc1fef237f

### 187. @studio_veco

[Original post](https://x.com/studio_veco/status/2135240486260805691) · [反推 prompt](prompts/studio_veco-805691.md)

Opus5.6で作らせた自転車を漕ぐ柴犬 かんたんなプロンプトでこれできるのやばすぎる。 海外の方のプロンプトを参考にしました。 ギュッてるな〜。 https://t.co/IPDMfSYiDq

https://github.com/user-attachments/assets/0f3ed7e8-f2af-4298-8a4a-2b61d2c11231

### 188. @NguyenH11967062

[Original post](https://x.com/NguyenH11967062/status/2135240539503308899) · [反推 prompt](prompts/nguyenh11967062-308899.md)

Same prompt, two AIs: build a marble run. Write your own physics. 200 marbles, one bowl. One try, no testing. One is Claude Opus 5.6. One is GPT-6.3 Astra. A or B? (answer at the end) Set up and edited with Claude, so judge for yourself. https://t.co/SYAAXGqGy8

https://github.com/user-attachments/assets/a08936de-a22b-440b-a508-35063862fcd8

### 189. @Web3Sadiia

[Original post](https://x.com/Web3Sadiia/status/2135240665759990135) · [反推 prompt](prompts/web3sadiia-990135.md)

1 prompt. 3 AI models. 3 completely unique outcomes. Opus 5.6 Sonnet 5.6 GPT-6.3 Astra Each one adds its own spin to things. AI creativity is developing rapidly. https://t.co/nzK6mIkCuH

https://github.com/user-attachments/assets/173795d6-07c3-4916-ba7f-e5353e283298

### 190. @jeffrey_DDD

[Original post](https://x.com/jeffrey_DDD/status/2135240683715964932) · [Prompt](prompts/jeffrey_ddd-964932.md)

我就对新出的 Claude Opus 5.6 打了一句：「你更新了新模型，来用视频给我展示一下这次的强大吧 啊哈哈」 大约 40 分钟后，它交给我这支 46 秒的短片。 没用 3D 软件，也没用视频模型： · 画面是它现写渲染程序一帧一帧算出来的，连山都是模拟雨水冲刷出来的 · 人跑步的动作按关节一个个算，没用动作捕捉 · 鼓点、弦乐、鲸鱼的叫声全是合成的，每一步都踩在鼓点上 我一行代码不会，全程只打了开头那一句话。

https://github.com/user-attachments/assets/8f64cf30-d6e6-4497-b9dd-44b2d53d20d0

### 191. @rayyanismeh

[Original post](https://x.com/rayyanismeh/status/2135240835851841677) · [反推 prompt](prompts/rayyanismeh-841677.md)

I compared Opus 5.6 vs Opus 5.5 for motion design same video. same prompt. Which one would you ship? https://t.co/pkHD7NdJGJ

https://github.com/user-attachments/assets/f17cee58-f542-422d-a64e-08e4c43e26fb

### 192. @shiryu_0112

[Original post](https://x.com/shiryu_0112/status/2135240959990645200) · [反推 prompt](prompts/shiryu_0112-645200.md)

早速Claude Opus 5.6を使って動画を作ってみた。 https://t.co/yJaNPBWFwJ

https://github.com/user-attachments/assets/8df339b5-ea95-4e3c-a401-af743088af9e

### 193. @iibu_jp

[Original post](https://x.com/iibu_jp/status/2135240969922674769) · [反推 prompt](prompts/iibu_jp-674769.md)

Claude Opus 5.6に、絵を1枚だけ見せたら まばたきして、星を目で追って、アホ毛がびよーんって伸びるようになった！ 元の絵は1枚だけで、あとは全部コード。 自分のキャラの絵が1枚あれば、動かせちゃうよ。やってみて！ https://t.co/ezRP6Uoixq

https://github.com/user-attachments/assets/48682181-323b-42b1-b42b-d217a966c3c7

### 194. @hakanoncu_ofc

[Original post](https://x.com/hakanoncu_ofc/status/2135240976432033836) · [反推 prompt](prompts/hakanoncu_ofc-033836.md)

Hiçbir referans görsel, ayrıntılı prompt, senaryo vs. vermedim. PC’de Blender gibi bir program da açmadım. Herhangi bir skill,plugin, harici platform da vermedim. Sadece Claude Opus 5.6’ya istediğim video tarzını söyledim. O da bana kendi içinde kod ile böyle bir video oluşturdu https://t.co/F87CGpX8lY

https://github.com/user-attachments/assets/62f23c76-2dc1-43c2-87b9-67445573e7fb

### 195. @ItsRedyy

[Original post](https://x.com/ItsRedyy/status/2135241002793554140) · [反推 prompt](prompts/itsredyy-554140.md)

Made with Claude Opus 5.6 🔥 #Claude #RobloxDev #roblox https://t.co/aWshfkO2Em

https://github.com/user-attachments/assets/9c6c42b5-fe84-4375-b7fb-45d10f960d06

### 196. @0_Z_A_N_

[Original post](https://x.com/0_Z_A_N_/status/2135241170557288505) · [Prompt](prompts/0_z_a_n_-288505.md)

とりあえずこれはOpus5.6にチャットでポン出し（30分くらい）してもらった動画 このポン出しからどれくらい人間の個性を混ぜられるか、AIにしかできない独自性をどう設計できるか、が個人的な関心事です https://t.co/TrFaa2jTlD

https://github.com/user-attachments/assets/418794ad-8fea-4128-901e-ac69814436eb

### 197. @Loki__x

[Original post](https://x.com/Loki__x/status/2135241174650876179) · [反推 prompt](prompts/loki__x-876179.md)

claude opus5.6 https://t.co/ZczKjBJKLS

https://github.com/user-attachments/assets/9d95c106-ef17-4f42-8c37-3905d04727bb

### 198. @Sonu_Singha_

[Original post](https://x.com/Sonu_Singha_/status/2135241182099951653) · [反推 prompt](prompts/sonu_singha_-951653.md)

Crazyy how realistic this looks, Opus 5.6 one shoted this. https://t.co/w82JyVEkt3 https://t.co/1XzndniqrT

https://github.com/user-attachments/assets/45916e65-bea8-4ef1-8777-5dfbbc55f404

### 199. @Vvikramai

[Original post](https://x.com/Vvikramai/status/2135241236563026121) · [反推 prompt](prompts/vvikramai-026121.md)

Claude Opus 5.6 is insane. https://t.co/IHVT3i4Vsb https://t.co/PCDhd6bwsJ

https://github.com/user-attachments/assets/6aff5a83-a0d6-47db-8438-9328554694f6

### 200. @aakaashjaju

[Original post](https://x.com/aakaashjaju/status/2135241366024384722) · [反推 prompt](prompts/aakaashjaju-384722.md)

Decided to let @claudeai Opus 5.6 take on the stepwell test in Blender, but as realistic as possible. Everything you see and hear was done by Claude. The result is pretty mind blowing. https://t.co/SPQUIjdn8X

https://github.com/user-attachments/assets/18d41a14-2de1-4dfe-aa4f-89abc196a588

### 201. @dream_masheen

[Original post](https://x.com/dream_masheen/status/2135241507535757584) · [反推 prompt](prompts/dream_masheen-757584.md)

I used Opus 5.6 to make a super realistic 3D clacky mobile keyboard https://t.co/ivrnwBhE7F

https://github.com/user-attachments/assets/bd8290ce-39f9-45e3-9071-f509f94f3bd2

### 202. @ayumi_t820

[Original post](https://x.com/ayumi_t820/status/2135241792421503238) · [反推 prompt](prompts/ayumi_t820-503238.md)

自分驚き屋やれます！やらせてください！ Claude Opus 5.6で驚きショート動画を作ってもらいました。 謎の壮大なストーリーと3Dが楽しいですね！SEもいれていました！音声はElevenLabs（自分の声）です。 https://t.co/Nn7rVmKSAC

https://github.com/user-attachments/assets/7aa0153b-46bd-47d2-b79f-ab8d296b35c3

### 203. @itsArnz

[Original post](https://x.com/itsArnz/status/2135242016573538352) · [反推 prompt](prompts/itsarnz-538352.md)

opus5.6 just built a sand worm racing game in Dune https://t.co/kD089FteOx

https://github.com/user-attachments/assets/e5523f10-4449-411a-b35c-507227d734ff

### 204. @tacklethefuture

[Original post](https://x.com/tacklethefuture/status/2135242019777990993) · [反推 prompt](prompts/tacklethefuture-990993.md)

Opus 5.6 Xhigh x UE 5.9, 2 hours from basically scratch ~7% weekly usage from the $20 Pro plan https://t.co/PVrrLuL0DC

https://github.com/user-attachments/assets/4193f221-b9e3-4021-9a27-a5328a0cc532

### 205. @BeingAshwin

[Original post](https://x.com/BeingAshwin/status/2135242057086361661) · [Prompt](prompts/beingashwin-361661.md)

I honestly said “holy fucking shit” after seeing the response from Opus 5.6 against this terrible prompt: “Make an animation that describes the token usage per household and how that evolves over time across different regions. We could go one video, let's say you could make for just the US, and one where it's the whole world, and then you start zooming into places with higher density. I think you should evaluate what I just said as an idea and then think about what you could do yourself. I want to see the capabilities of you as a model. Show me what you got.”

https://github.com/user-attachments/assets/eba60003-8974-485d-bb9f-337b46eab7ca

### 206. @knmrfr

[Original post](https://x.com/knmrfr/status/2135242424192582039) · [反推 prompt](prompts/knmrfr-582039.md)

I’m working on a horror game made using Opus 5.6 https://t.co/Vv44J44WA4

https://github.com/user-attachments/assets/9f23063e-1db8-46b5-816b-80bfa700617b

### 207. @AnlatPato

[Original post](https://x.com/AnlatPato/status/2135242547593097324) · [反推 prompt](prompts/anlatpato-097324.md)

Opus 5.6 sadece kodla hazırladı. Çok çok iyi https://t.co/rmsTCiTQ3I

https://github.com/user-attachments/assets/9fe19964-009c-4744-a95d-cfeebb1e5c13

### 208. @rodmf

[Original post](https://x.com/rodmf/status/2135242571043749897) · [反推 prompt](prompts/rodmf-749897.md)

I asked Claude Opus 5.6 for a space game. One prompt. 41 minutes later I was flying a 30-meter ship past the Moon, with 478 worlds to destroy. The Sun goes last. Then it directed this trailer too, shot inside the game's own engine. Sound on 🔊 https://t.co/uNKbeFLNtp

https://github.com/user-attachments/assets/bcd72939-30f0-45f2-92e6-bb4017d8e484

### 209. @JunderGaming

[Original post](https://x.com/JunderGaming/status/2135242619005612093) · [反推 prompt](prompts/jundergaming-612093.md)

Just had Opus 5.6 one shot this 3D recreation of this photo from Artemis 2 in 20 minutes in Blender and all i can say is I'm amazed... https://t.co/c5rtaxANYj

https://github.com/user-attachments/assets/923a9965-18ae-4eca-ab6b-7dcfc98fef5a

### 210. @noobnooc

[Original post](https://x.com/noobnooc/status/2135242636726607902) · [反推 prompt](prompts/noobnooc-607902.md)

秦始皇骑自行车，猜猜哪个是 Opus 5.6 做的，哪个是 GPT 6.3 Astra 做的 https://t.co/ISsAcE3kHr

https://github.com/user-attachments/assets/76ba8de6-6cfe-43ad-bf82-a62c72c81c3c

https://github.com/user-attachments/assets/63b41ac4-1b25-4e39-8c8a-a5aba809eee9

### 211. @leo114119

[Original post](https://x.com/leo114119/status/2135242679193935873) · [反推 prompt](prompts/leo114119-935873.md)

巅峰对决：Opus 5.6 vs GPT-6.3 Astra 生成的 3D 鹈鹕骑车！ 单论画面质感和鹈鹕细节，上面的 Opus 5.6 明显高出一档。 1.45 万根羽毛的层次、喙部和脚蹼比例，配上车架辐条、动态模糊和景深虚化，近景几乎是写实电影级。 下面的 GPT-6.3 Astra 胜在海岸场景丰富、色彩更鲜亮，但看鹈鹕本体差距一眼就能看出来，羽毛偏一整块光滑塑料感，光影也更像普通 3D 动画。 纯拼建模精度和写实质感，这局 Opus 5.6 赢得很干脆。。

https://github.com/user-attachments/assets/deb34ab2-6710-4317-9c62-b4a631fbc009

### 212. @ayushhjo

[Original post](https://x.com/ayushhjo/status/2135242909377249343) · [反推 prompt](prompts/ayushhjo-249343.md)

opus 5.6 one shotted a mumbai local ride in the rain in few mins ☠️ comment local and ill reply with the full prompt https://t.co/NtuxWRkPam https://t.co/WuvPQHNpgQ

https://github.com/user-attachments/assets/417eaefc-9639-43e3-a490-b1af8b09cf9e

### 213. @fxmqs

[Original post](https://x.com/fxmqs/status/2135242930810134890) · [反推 prompt](prompts/fxmqs-134890.md)

始皇帝骑自行车，这次换 Opus 5.6 上场，创意直接拉满！ 天不是自己黑的，是黑袍越铺越大把天地全盖住，袍边扫过处日变月、六国旗全换秦、刀布币变半两！！ 半夜白衣荆轲追上来掏匕首，直接被后座甩出的竹简砸晕，车腾空掠过满月！！！ 纯 SVG 逐帧转出，无声无字，15 秒无缝循环。 https://t.co/fZLvUs8q4A

https://github.com/user-attachments/assets/fc8b536c-9e9c-4a1d-85dd-9ad6fe4bb194

### 214. @tree__and__tree

[Original post](https://x.com/tree__and__tree/status/2135242937063891256) · [反推 prompt](prompts/tree__and__tree-891256.md)

Claude Opus5.6（medium）を使ってチャットでポン出し動画生成をしたんだけど、Xに出回ってる驚き屋動画と比べるとたしかにクオリティは低め Claudeのチャット環境にはBlenderやGPUがないからスクラッチで強引に作っていて、その差かなあという感触 まあスクラッチでこれ出てくるのエグいけど https://t.co/qD3pKoFZE7

https://github.com/user-attachments/assets/0693d821-a91b-43f4-a71a-26edba2bc7d8

### 215. @ciaoalfi

[Original post](https://x.com/ciaoalfi/status/2135243007456866371) · [反推 prompt](prompts/ciaoalfi-866371.md)

gave opus 5.6 a shot at a whole short animation by itself, script, illustration, motion, sound design, voiceover, and editing https://t.co/eWBYnGGeg2

https://github.com/user-attachments/assets/23fe0519-d0bf-4761-b339-93013d4d9427

### 216. @outsource_

[Original post](https://x.com/outsource_/status/2135243058732027908) · [反推 prompt](prompts/outsource_-027908.md)

One prompt. Opus 5.6 + Aurora agents now have their own open world. You can simulate worlds and build civilizations with a few words. @UnrealEngine is insane shoutout @TimSweeneyEpic https://t.co/XJcGuezuek https://t.co/fizu2lgYyz

https://github.com/user-attachments/assets/8dfc1fc0-ad61-4b22-8f07-f25e6f45169d

### 217. @ohtakamitaka

[Original post](https://x.com/ohtakamitaka/status/2135243113824506348) · [Prompt](prompts/ohtakamitaka-506348.md)

Opus５.６！！ ポン出汁テスト🔴その２ 「Opus５.６を最大限つかった、人々があっと驚く映像を」 https://t.co/bEnimy94B2 https://t.co/VwC7LzD1bR

https://github.com/user-attachments/assets/770c3c92-68be-4f0b-9c12-c9cab1dcd9da

### 218. @SammmAing

[Original post](https://x.com/SammmAing/status/2135243132857971006) · [反推 prompt](prompts/sammmaing-971006.md)

This downhill is 100% code, built with Opus 5.6. It runs on @threejs and the whole thing is one file under 3 MB. - Water and mud splash right onto your screen - Press and hold and the rain freezes in mid air - A cinematic walk around the bike in slow motion - An endless trail, really a 168 m loop you can't spot No 3D models, no photos, no video.

https://github.com/user-attachments/assets/d1eae058-85a3-4278-9848-b3f667992e00

### 219. @aura_uniiiii

[Original post](https://x.com/aura_uniiiii/status/2135243182313279723) · [反推 prompt](prompts/aura_uniiiii-279723.md)

Dragon 🐲 by Opus 5.6 Xhigh this is cool inspired by @VeknQAQ thx for sharing the prompt ^ ^ https://t.co/RmWAFR6mJ1

https://github.com/user-attachments/assets/64b7b12f-960f-47f7-9476-6c7f2fd790df

### 220. @HerozaZhang

[Original post](https://x.com/HerozaZhang/status/2135243214777205201) · [Prompt](prompts/herozazhang-205201.md)

I told Claude Opus 5.6: "make me a horror game on the level of Silent Hill f." It built everything: the village, the dolls, the monster, the music. Then it filmed this trailer. About a dozen prompts. No game engine, just three.js and Blender. Sound on. Flashing lights ⚠️ https://t.co/mzNemyJ7y2

https://github.com/user-attachments/assets/6e49421d-3da1-4b84-99a7-f704c7647237

### 221. @kinobim_lab

[Original post](https://x.com/kinobim_lab/status/2135243238860783632) · [反推 prompt](prompts/kinobim_lab-783632.md)

Opus5.6に、「とにかく本気の動画を」という趣旨の指示をしたら ものすごい動画が出てきました。 どんどんクオリティが上がっていきますね…（笑） #Opus56 #Opus #Anthropic #Claude https://t.co/RDwOQf3Vqr

https://github.com/user-attachments/assets/812984d7-7798-4165-8814-abf141c3dba7

### 222. @CardSharkGames2

[Original post](https://x.com/CardSharkGames2/status/2135243296280555859) · [反推 prompt](prompts/cardsharkgames2-555859.md)

1 prompt with Claude opus 5.6, this is all code 😳 #ClaudeAI #ClaudeCommunity #AIGameDev https://t.co/8WOBfwzy6V

https://github.com/user-attachments/assets/c86b29aa-6161-40e3-96f5-f3fccc0692d3

### 223. @Hive_Anonimas

[Original post](https://x.com/Hive_Anonimas/status/2135243505048187196) · [反推 prompt](prompts/hive_anonimas-187196.md)

やっとOpus 5.6に触れた 適当なプロンプトで動画作らせてこれ↓ 音声制作能力は上がっているなぁ Three.jsを使った緻密な制作は今後の比較ポイントかな？ #Opus56 #motionGraphics https://t.co/fWJR6JEvd0

https://github.com/user-attachments/assets/25b3eb90-b69e-4fd7-a50d-14519510346f

### 224. @SilentNo0ne

[Original post](https://x.com/SilentNo0ne/status/2135243531891691627) · [反推 prompt](prompts/silentno0ne-691627.md)

I asked Claude Opus 5.6 for a cinematic ocean film with a Leviathan and a Kraken. Top: three.js, ≈ $8.1 Bottom: same film in Blender, ≈ $10.3 One-line prompts. Every creature is made with code. Which one wins? #b3d @threejs @claudeai https://t.co/tWQuOWMzfo

https://github.com/user-attachments/assets/3d44d20d-61d5-4010-a8f4-c1bf17ab71ea

### 225. @shiroemons

[Original post](https://x.com/shiroemons/status/2135243594332279116) · [反推 prompt](prompts/shiroemons-279116.md)

Opus 5.6に「sqlite-silt」の紹介動画作ってもらった わかりやすいなｗ https://t.co/3CSiEkmUcc https://t.co/tacbq85nro

https://github.com/user-attachments/assets/c0b3f9ea-0363-46e6-b782-a1fd81d1bf2b

### 226. @sinanollc1942

[Original post](https://x.com/sinanollc1942/status/2135243661562802351) · [反推 prompt](prompts/sinanollc1942-802351.md)

Dünya bir kalem olsaydı, 2026 tek bir çizgi olurdu. 12 ay, 12 olay, 355 gün. Çizginin ne olduğu sonda belli oluyor. Opus 5.6 yaptı. three.js, müzik dahil hepsi kod. https://t.co/DfmYAqlFA5

https://github.com/user-attachments/assets/59694496-30ea-4d88-9ef2-295282315bb6

### 227. @itsArnz

[Original post](https://x.com/itsArnz/status/2135243992354984395) · [反推 prompt](prompts/itsarnz-984395.md)

just built this game from opus5.6 extra! It is a bioluminescent alien planet where amphibians live, humans set to colonise it but left leaving behind robots and AI. aim is to defeat the evil robot colonisers (who were made by humans). https://t.co/LfydgZIzTo

https://github.com/user-attachments/assets/da1443e5-7fc6-4abb-8bb1-150c100fe2ce

### 228. @anqila0116

[Original post](https://x.com/anqila0116/status/2135244047489048643) · [反推 prompt](prompts/anqila0116-048643.md)

いや、Claude Opus 5.6、ここまでできるのか… Opus 5.6と一緒に、ブラウザで動く3Dの東京を作ってみました。 東京の24時間を、わずか50秒に凝縮。 夕暮れから、次の夕暮れまで。 ぜひ音ありで見てください🎧 #Claude #Opus56 #生成AI #3DCG #東京 https://t.co/xU6s85GJ6X

https://github.com/user-attachments/assets/48f3e554-185f-4384-8edc-8672dd512b1b

### 229. @SanjayBuildsAI

[Original post](https://x.com/SanjayBuildsAI/status/2135244294399361086) · [反推 prompt](prompts/sanjaybuildsai-361086.md)

They Failed Every Try. Until This One. 1 keeps falling. 0 keeps rolling away. Then one of them turns back. Created by Claude Opus 5.6: story, animation code and music, rendered in Blender. The solo climbs are replays of real tries: five numbers made 8,093 attempts, moving only by changing their own shape. The rest of the story is choreographed in code. Who would you turn back for? #Animation #Shorts #ClaudeOpus

https://github.com/user-attachments/assets/a618581b-7e7d-46f5-99c4-6d6fd4ea19a5

### 230. @larpoutloud

[Original post](https://x.com/larpoutloud/status/2135244419414827110) · [反推 prompt](prompts/larpoutloud-827110.md)

designers are cooked, i just one shot this product video with opus 5.6. your only edge now is that most teams have shit taste. https://t.co/sJE5wEgkkk

https://github.com/user-attachments/assets/728b53d2-8aa1-4a95-be25-38035c0be194

### 231. @yluiz1v4

[Original post](https://x.com/yluiz1v4/status/2135244425530069379) · [反推 prompt](prompts/yluiz1v4-069379.md)

One shot opus 5.6 high https://t.co/DFO7msQbDy

https://github.com/user-attachments/assets/3ee6186c-f44d-4112-a159-ac88c44619d0

### 232. @lloydcreates

[Original post](https://x.com/lloydcreates/status/2135244523370672561) · [反推 prompt](prompts/lloydcreates-672561.md)

video created in Opus 5.6, image in midjourney 9 https://t.co/Hkq4AAJ7cR

https://github.com/user-attachments/assets/67bc649d-978d-486d-967f-525ae4a8bed8

### 233. @3goH4EQPR994998

[Original post](https://x.com/3goH4EQPR994998/status/2135244533424361680) · [反推 prompt](prompts/3goh4eqpr994998-361680.md)

Hunt it. Grill it. Sell it. Then own the galaxy. I asked Claude Opus 5.6 for a shop game in space and got Asteroid Grill: hunt alien beasts, cook them, fight off pirates, hire robots and land the mothership. The code is by Claude, the art comes from 8 AI image sheets https://t.co/xJzdz9Ogud

https://github.com/user-attachments/assets/bb4bf2fe-cf2c-4982-a856-a43555e5e943

### 234. @Ieventyasar

[Original post](https://x.com/Ieventyasar/status/2135244637870653834) · [反推 prompt](prompts/ieventyasar-653834.md)

Bir Opus 5.6 tanıtım videosu hazırla dedim. Hazırladı 😱 https://t.co/uLoTMzLdVW https://t.co/2lEC7TQmgg

https://github.com/user-attachments/assets/63609df3-bfe8-4664-8833-c781ee655039

### 235. @Mayone_Iz12

[Original post](https://x.com/Mayone_Iz12/status/2135244727394169064) · [反推 prompt](prompts/mayone_iz12-169064.md)

Opus5.6でClaudeオンリーで動画作ってくれーとお願いしたら、世界を作り始めてすごい https://t.co/VzneVLeGC9

https://github.com/user-attachments/assets/dbdb0799-0252-4694-9cba-979660309bda

### 236. @aiwithme0001

[Original post](https://x.com/aiwithme0001/status/2135244821468270919) · [反推 prompt](prompts/aiwithme0001-270919.md)

Crazy video made by Opus 5.6 Showing human evolution. https://t.co/gVkiPyJiF3

https://github.com/user-attachments/assets/36d3239d-f468-4df0-9d58-15f3598705a9

### 237. @aollivier82

[Original post](https://x.com/aollivier82/status/2135244859300565150) · [反推 prompt](prompts/aollivier82-565150.md)

I asked Opus 5.6 for an animation of a frog. This is what it gave me. https://t.co/KuBFhUCb8f

https://github.com/user-attachments/assets/12a9f54c-c79d-4ad0-8c26-214b6a9a0158

### 238. @monjifight

[Original post](https://x.com/monjifight/status/2135244859711828186) · [反推 prompt](prompts/monjifight-828186.md)

Opus5.6 深海 https://t.co/QRBfs6YhsV

https://github.com/user-attachments/assets/e6853c7e-916e-4a75-9be0-e636935ac703

### 239. @azukiazusa

[Original post](https://x.com/azukiazusa/status/2135244890326143053) · [反推 prompt](prompts/azukiazusa-143053.md)

いったん Opus 5.6 に驚いておくかぁ〜 https://t.co/zzqdhm9sbF

https://github.com/user-attachments/assets/d54f2a7a-31ca-4d38-aaf2-24beab9b2c99

### 240. @soham_nayak04

[Original post](https://x.com/soham_nayak04/status/2135244904976794087) · [反推 prompt](prompts/soham_nayak04-794087.md)

Wow!!!! Opus 5.6 made this from a single prompt!! https://t.co/XtGPHxhHFG

https://github.com/user-attachments/assets/90a7ef2d-053f-48ba-9d9e-7977090d7c92

### 241. @hituji_1234

[Original post](https://x.com/hituji_1234/status/2135244922169295088) · [反推 prompt](prompts/hituji_1234-295088.md)

Opus 5.6がどんだけ凄いのか測るため 擬人化3Dキャラの本気コンペをさせてみた ■ 決闘者： Opus5.5（xhigh） / Opus5.6（xhigh） / Astra6.3（xhigh） https://t.co/TB6V6zRAQu

https://github.com/user-attachments/assets/c376be39-f688-4805-b8ed-1ea7e198b1bb

### 242. @mezdez

[Original post](https://x.com/mezdez/status/2135244993346654643) · [反推 prompt](prompts/mezdez-654643.md)

finger painting in 3d Created with @claudeai Opus 5.6 inspired by @XRarchitect video https://t.co/j94tAjIDFd

https://github.com/user-attachments/assets/59b8ec2b-8345-4e58-b594-8ea76cb7887c

### 243. @ShawnFarsai

[Original post](https://x.com/ShawnFarsai/status/2135244997071101973) · [反推 prompt](prompts/shawnfarsai-101973.md)

im shook… this was one voice rant prompt to opus 5.6 and a link to the sub brands guidelines in figma https://t.co/4ykLUaggXp

https://github.com/user-attachments/assets/867449b2-6843-401b-ba0c-e3df6febe395

### 244. @tsuyatsuyatt

[Original post](https://x.com/tsuyatsuyatt/status/2135245107645587618) · [反推 prompt](prompts/tsuyatsuyatt-587618.md)

Claude公式のぷるぷる文字の動画が面白かったのでゲームにしてみた もちろんOpus5.6を使って https://t.co/PrIAsC09cY https://t.co/byJ7PcYx5L https://t.co/Q5zQuZLIJi

https://github.com/user-attachments/assets/2b41e5ab-ab33-48cb-a66a-aff87357a249

### 245. @0xYILs

[Original post](https://x.com/0xYILs/status/2135245109000310873) · [反推 prompt](prompts/0xyils-310873.md)

I asked Opus 5.6 to build me a jetski game in a night storm 1 hour of work No game engine, just raw code and math Runs fully in the browser https://t.co/wqNaRKSBI7

https://github.com/user-attachments/assets/f0ecf250-2dc5-4310-8f7b-adc6af1facf7

### 246. @TianTian097

[Original post](https://x.com/TianTian097/status/2135245183952584966) · [反推 prompt](prompts/tiantian097-584966.md)

Opus 5.6 wrote a crystal growth simulation and let it frost over a window with a fire going inside. https://t.co/mnjcajj3tX

https://github.com/user-attachments/assets/4332a96b-9a4c-4a06-a7c2-a8fbbdef6894

### 247. @NoahHradek

[Original post](https://x.com/NoahHradek/status/2135245197462368632) · [反推 prompt](prompts/noahhradek-368632.md)

Youtube creators are cooked. opus 5.6 created this video about quantum mechanics in just 15 minutes. Wow, just wow. https://t.co/llXyJBdkEK

https://github.com/user-attachments/assets/16f85c97-83b0-4cd4-87ac-f019e5d83840

### 248. @k_kaori_dododo

[Original post](https://x.com/k_kaori_dododo/status/2135245229292961832) · [Prompt](prompts/k_kaori_dododo-961832.md)

Opus5.6ごっつすぎて、キッショ！！WWW 「何ができるようになったのか1分の動画で見せて」 Claude Opus 5.6にこう頼んで 2時間くらいで返ってきたのがこれ 画像・動画生成一切なしのコーディングですって https://t.co/rXqS4P9pqG

https://github.com/user-attachments/assets/81855c7a-99aa-4b8c-b4cc-db716d51b392

### 249. @notf

[Original post](https://x.com/notf/status/2135245252302958793) · [反推 prompt](prompts/notf-958793.md)

Opus5.6はAGIだ。AGI確定だ。 https://t.co/vgL4vw4EBM

https://github.com/user-attachments/assets/e23887da-6c53-48f3-afe2-bc3f4e708ee5

### 250. @momotomo1

[Original post](https://x.com/momotomo1/status/2135245339733205010) · [反推 prompt](prompts/momotomo1-205010.md)

私だってたまにはみんなを驚かせたい！！！！！！ ということで、私もOpus 5.6でデモ映像を作ってみました。 今回は結構頑張ったぞ！！！！ さすがにこれは凄いだろ？？？な？？？ ちなみに映像も効果音もすべて約3,200行のC++で作ってます。 音楽はSuno、猫の鳴き声もC++ です。 https://t.co/sF1qXXQW07

https://github.com/user-attachments/assets/25b0b765-8713-4900-8f5c-e2b509c861e3

### 251. @AryamGoyal1

[Original post](https://x.com/AryamGoyal1/status/2135245513733894299) · [反推 prompt](prompts/aryamgoyal1-894299.md)

OPUS 5.6 JUST MADE A LAUNCH VIDEO FOR AMY https://t.co/vTbYE7Er7x

https://github.com/user-attachments/assets/8a34d5bd-79c2-4205-b292-e9fbf23c1fac

### 252. @sanzhijimo

[Original post](https://x.com/sanzhijimo/status/2135245644747190711) · [Prompt](prompts/sanzhijimo-190711.md)

来了来了！！ 我给 GPT-6.3 Astra 和 Opus 5.6 发了完全相同的提示词，让它们各自写一只鹈鹕，比赛抢鱼。 🐟 普通鱼 1 分，🐠 金鱼 3 分 3 张地图，6 局，1800 回合 最后结果只能说棋差一招 大家可以感受下顶尖模型的斗智 （完整提示词我放评论了） https://t.co/UvApNe7bsJ

https://github.com/user-attachments/assets/4b2c8b8b-592e-4543-b169-200df2077523

### 253. @PlayGhostArcade

[Original post](https://x.com/PlayGhostArcade/status/2135245820530475450) · [反推 prompt](prompts/playghostarcade-475450.md)

CLAUDE OPUS 5.6 MAX ULTRACODE: HOLY SHIT!! MY GAMING DEVELOPMENT JUST GOT ALOT MORE INTERESTING. BOTH VIDEOS CAME OUT SAME TIME!!!!ALL CODE EVERYTHING! NO MORE THEN 8 AGENTS WERE WORKING AT THE SAME TIME ON THIS.#vibecoding #aigames #threejs https://t.co/qunoWAPsne

https://github.com/user-attachments/assets/30df5074-dcaa-4f2d-a09e-69fdf15ce8c5

https://github.com/user-attachments/assets/5f590834-3470-464e-b3f6-8ec36e774cde

### 254. @sikafitdev

[Original post](https://x.com/sikafitdev/status/2135245942907404340) · [反推 prompt](prompts/sikafitdev-404340.md)

The power of Opus 5.6 for iteration Which do you like best? https://t.co/fEgk0Bw6LA

https://github.com/user-attachments/assets/79a7439a-c8d3-4f3d-be3e-fc34f7587f3a

### 255. @roastedrants

[Original post](https://x.com/roastedrants/status/2135245950515908929) · [反推 prompt](prompts/roastedrants-908929.md)

opus 5.6 drew this ocean in 100 lines of code the picture only uses the lines on screen, so you watch it go from a grey box to a storm wait for line 100 https://t.co/c6MeaXSlUV

https://github.com/user-attachments/assets/ec1c6316-9b4e-44ef-9a90-2e0d1c80a36a

### 256. @edward40e

[Original post](https://x.com/edward40e/status/2135246108179980772) · [反推 prompt](prompts/edward40e-980772.md)

We had 5 AI models each write their own bot for Teeworlds, then dropped the bots into one deathmatch for 60 seconds. The models: • Opus 5.6 • Astra 6.3 • Neon • Kimi K3.1 Pro • DeepSeek V4.1 Flash 1214 No human touched the code. Guess who will win👇 https://t.co/RXHZAYOji7

https://github.com/user-attachments/assets/860d8516-d40a-48b0-b1d9-70282b17fed5

### 257. @sloosh_ai

[Original post](https://x.com/sloosh_ai/status/2135246156766855536) · [反推 prompt](prompts/sloosh_ai-855536.md)

our interns tried making something like this on Opus 5.6 https://t.co/6lm2XTDKoe https://t.co/r8UsGXZ8JX

https://github.com/user-attachments/assets/c23adff3-cca6-46a3-8296-10b7eb381204

### 258. @aratamedo

[Original post](https://x.com/aratamedo/status/2135246184801591309) · [反推 prompt](prompts/aratamedo-591309.md)

12月24日（木）18時 新作『AI×占い師マスター Atelier Edition』リリース Claude Opus 5.6 で早速プロモーション動画をつくってみたけど、これは・・・すごい。簡単な指示文と教材内容のテキスト、画像素材を渡しただけ。 いや、Opus5.6のPRをしたいんじゃなくて、『AI×占い師マスター Atelier Edition』の告知です！

https://github.com/user-attachments/assets/f8ec7371-2ced-452d-860b-1070e614318c

### 259. @itnavi2022

[Original post](https://x.com/itnavi2022/status/2135246290040803400) · [Prompt](prompts/itnavi2022-803400.md)

Claude Opus 5.6で動画生成をお試し中 以下のような簡単なプロンプトで美しい動画を作成できる❗️ 「Opus 5.6について紹介する約30秒のPR動画を作成してください。」 https://t.co/G5qFmRE0ad

https://github.com/user-attachments/assets/ee070f0e-2f11-4902-a67e-cbf2b4d244ae

### 260. @00Bohr

[Original post](https://x.com/00Bohr/status/2135246408882036864) · [反推 prompt](prompts/00bohr-036864.md)

GPT-Ada vs GPT-Astra va Opus 5.6 https://t.co/yly1S6DQdD https://t.co/weicc2BQbv

https://github.com/user-attachments/assets/60107c81-8a0a-4e3b-bfa8-90431721ac5f

https://github.com/user-attachments/assets/04324bfe-1d73-41bf-b297-64e7c591d48b

### 261. @nikoniko_ibd

[Original post](https://x.com/nikoniko_ibd/status/2135246453840945631) · [Prompt](prompts/nikoniko_ibd-945631.md)

株式投資をイメージしたOpus5.6のポン出しの映像である。 多分元の猫田のイラストを与えなかったら、アニメ調じゃなくて実写のような美しいグラフィックになっていたはずである。 そのうちBXのホリデイムービーも写真だけ与えてAIで作るようになるやも知らんな。それこそエグゼクティブの究極の時短である。 プロンプト： 株価が下がる様子やお金が儲かったかと思えば損失になり、最後は猫田がウンコして終わる美しい映像を生成して。

https://github.com/user-attachments/assets/2233862a-00fc-4809-9084-c4ea205ed4e7

### 262. @Laytajor

[Original post](https://x.com/Laytajor/status/2135246454990287189) · [反推 prompt](prompts/laytajor-287189.md)

I made a 3D survivors game with Claude Opus 5.6 ANUBIS OVERTIME: you're Anubis. on the night shift, and the dead keep climbing out of their tombs. Survive 10 minutes. Every model, sound and effect is made with code. No asset files. Launching soon on Remix 👀 https://t.co/6gewTWyKJR

https://github.com/user-attachments/assets/c68d83dd-e348-42c2-9304-218b80022c09

### 263. @KimTrinhMD

[Original post](https://x.com/KimTrinhMD/status/2135246686469714012) · [反推 prompt](prompts/kimtrinhmd-714012.md)

I gave Claude Opus 5.6 one of my own teaching films, an aortic dissection that looked like a cartoon, and asked for real anatomy. It built the torn aorta in Blender with code: the flap, the blood, the graft. I'm making these for Resus Room, my emergency medicine sim app. https://t.co/Xpf6oxEsK9

https://github.com/user-attachments/assets/b48bcc66-3dc1-4e3d-b5f3-95d719e1aaac

### 264. @coreyhainesco

[Original post](https://x.com/coreyhainesco/status/2135246819659862407) · [反推 prompt](prompts/coreyhainesco-862407.md)

One simple prompt and 3 hours of Opus 5.6 later… I’m now a dragon flying around terrorizing villagers and eating sheep 🤯 https://t.co/2qll6BS5ol

https://github.com/user-attachments/assets/1fead987-f3e3-4c8c-ad3d-14c9c4b73355

### 265. @gnotnuk

[Original post](https://x.com/gnotnuk/status/2135247068008452122) · [反推 prompt](prompts/gnotnuk-452122.md)

so i asked opus 5.6 for a realistic game... whatever u do dont look at the license plates https://t.co/ILPtIraQ5Y

https://github.com/user-attachments/assets/6d2b4761-c75a-413d-9806-11a2c11f98c4

### 266. @divyanshu_me

[Original post](https://x.com/divyanshu_me/status/2135247112380244020) · [反推 prompt](prompts/divyanshu_me-244020.md)

I asked Opus 5.6 to build me an extreme ice skating game. Under 20 minutes. No game engine. No Blender. Just pure code and math. Runs entirely in the browser. This thing is an absolute beast. Comment “ICE” and I’ll share the full guide. https://t.co/8jHgfj5mnc

https://github.com/user-attachments/assets/15bbbd0e-f7a9-42f1-a807-6cbbdf42d0d2

### 267. @lingo24

[Original post](https://x.com/lingo24/status/2135247301035860424) · [Prompt](prompts/lingo24-860424.md)

🚨GPT 6.3 Astra 正面对决Claude Opus 5.6！ 肉眼来看，两者差距并不大，Opus 5.6在细节上会更好 可以看到Opus 5.6处理的物体数量会更多（我看英推有个狼群视频也是类似的） 我个人感觉GPT 6.3 Astra反而更符合我的审美 大家散了吧，跑分对大家没啥用，别忘了Opus5.6会路由和封号 专心用GPT就好！ https://t.co/PsZ7pOYOGg

https://github.com/user-attachments/assets/471f1734-3850-4b2f-b75c-e1741b1393cd

### 268. @tweetbysobur

[Original post](https://x.com/tweetbysobur/status/2135247616506253502) · [反推 prompt](prompts/tweetbysobur-253502.md)

guess whattt? i made this 3d short clip with OPUS 5.6 https://t.co/FrImaG5rUn https://t.co/V09xPUTdzR

https://github.com/user-attachments/assets/b54f44b7-cd87-4cf7-a42c-4ea6eb08d060

### 269. @alexmichael

[Original post](https://x.com/alexmichael/status/2135247782076129613) · [反推 prompt](prompts/alexmichael-129613.md)

Claude Opus 5.6 painted the Starship catch with 150,179 brush strokes Sound on 🔊 https://t.co/RZUW87EN4J

https://github.com/user-attachments/assets/99a816c6-376d-440b-8e9e-618e44f3f7c2

### 270. @MaleOreo

[Original post](https://x.com/MaleOreo/status/2135247786711146983) · [反推 prompt](prompts/maleoreo-146983.md)

1 hour of opus 5.6... we might be cooked lmao ngl https://t.co/SfCjiJERJp

https://github.com/user-attachments/assets/bcbdcb9d-91d6-4144-b641-819c0e4a0f49

### 271. @fchimpai

[Original post](https://x.com/fchimpai/status/2135248025023070348) · [反推 prompt](prompts/fchimpai-070348.md)

测试了Opus5.6点燃火柴的慢放过程 https://t.co/4UJbC9PiGK

https://github.com/user-attachments/assets/baba7ee6-94d5-49b7-bd5b-54d8b1ef3be4

### 272. @ANAKOS_OFFICIAL

[Original post](https://x.com/ANAKOS_OFFICIAL/status/2135248043171807719) · [反推 prompt](prompts/anakos_official-807719.md)

One prompt. Zero edits. 1:49 of video. Opus 5.6 made all of it 👇 https://t.co/6F7c7UDkkQ

https://github.com/user-attachments/assets/974609d6-9725-4db8-8997-c57259cfcbe7

### 273. @CreamyMarble

[Original post](https://x.com/CreamyMarble/status/2135248088801673661) · [反推 prompt](prompts/creamymarble-673661.md)

One-shotted this with opus 5.6 https://t.co/i0pFWMDOc9

https://github.com/user-attachments/assets/a28cc9dc-5f27-4cc0-a390-85385c72a075

### 274. @jiang_c

[Original post](https://x.com/jiang_c/status/2135248128894980476) · [反推 prompt](prompts/jiang_c-980476.md)

Opus5.6 重建了一版肌筋膜 https://t.co/r7O94iHNZr

https://github.com/user-attachments/assets/e85346d8-a7e8-4e21-9927-2907378626e2

### 275. @LaytonZhux

[Original post](https://x.com/LaytonZhux/status/2135248182065914269) · [反推 prompt](prompts/laytonzhux-914269.md)

I asked Claude Opus 5.6 to build an F1-style night race in the pouring rain. One HTML file. No Unity. No Unreal. Runs in the browser. P4 → P1 in 24 seconds. I tuned the lighting and spray, captured the scripted replay frame by frame, and added sound. https://t.co/ZM7vR5PTd1

https://github.com/user-attachments/assets/3509db46-a4f5-4753-bed2-98769e4d490b

### 276. @gutterbt

[Original post](https://x.com/gutterbt/status/2135248192459735051) · [反推 prompt](prompts/gutterbt-735051.md)

i asked opus 5.6 to design an event for my football game less than 1 hour of work you play against a team of clankers and can tackle the limbs off of them play it free on your browser and phone, link below https://t.co/lnNPLO72nD

https://github.com/user-attachments/assets/8beb667b-1518-4b03-825a-f14a2745f29c

### 277. @hrjn

[Original post](https://x.com/hrjn/status/2135248284310765642) · [反推 prompt](prompts/hrjn-765642.md)

opus5.6やるやん https://t.co/PkLn4Y0079

https://github.com/user-attachments/assets/cfc49173-5ad4-4283-8c70-ce93072e7a98

### 278. @_peter8015

[Original post](https://x.com/_peter8015/status/2135248399616344450) · [反推 prompt](prompts/_peter8015-344450.md)

彻底开启竞赛模式了。 OpenAI 刚放出不公开的 GPT-Ada 案例，那边 Opus 5.6 已经用 Three.js 照着复刻了一遍，而且是一遍出。 上：GPT-Ada（Blender） 下：Opus 5.6（Three.js） 闭源实验室还在控量放风，开源/可复现路线已经开始拼“当场还原”了。 https://t.co/HEnwDUCZOq

https://github.com/user-attachments/assets/f8965f75-f85e-4e86-9915-ec4fe453d187

### 279. @ClawinAI

[Original post](https://x.com/ClawinAI/status/2135248431673188551) · [Prompt](prompts/clawinai-188551.md)

Claude'u kendi maçına hakem yaptım. Opus 5.6 vs Astra 6.3. Editi de müziği de kendisi yaptı, ben tek prompt yazdım. Dört raunt sonunda skor 2-2'ydi. Son raundun konusunu hakem seçti. https://t.co/Evo2oJVL5h

https://github.com/user-attachments/assets/e511c96a-fc39-4923-9bb9-92ab775d6022

### 280. @manxlab

[Original post](https://x.com/manxlab/status/2135248559469404258) · [反推 prompt](prompts/manxlab-404258.md)

Claude Sonnet 5.6 Claude Opus 5.6 Same prompt, same dogfight, every frame is code. Is Opus 4x better? https://t.co/xJ6YgnVjJh https://t.co/dkRxs2EIht

https://github.com/user-attachments/assets/440b68c6-11b0-4a87-b4ce-3bca8a66c6a4

### 281. @eaeakeiman

[Original post](https://x.com/eaeakeiman/status/2135248584585203992) · [反推 prompt](prompts/eaeakeiman-203992.md)

Opus 5.6にコートの改善を頼んだ結果🎾 赤土も芝も、特別なコートも選手目線で。あなたはどのコートで打ちたい？ 遊ぶ→ https://t.co/YMcvFn7wFP #テニス部監督物語 #テニ監 #テニス部 #部活 #テニス #個人開発 #ゲーム開発 https://t.co/Sy6dEs8GYj

https://github.com/user-attachments/assets/e5670556-5f69-4427-8196-dd80d4cde29e

### 282. @joshua_dirga

[Original post](https://x.com/joshua_dirga/status/2135248585956413516) · [反推 prompt](prompts/joshua_dirga-413516.md)

I asked opus 5.6 to make 4 revamps of my personal website and got this. Its pretty good at design https://t.co/jnyDvloEML

https://github.com/user-attachments/assets/07299efb-befd-4a98-8377-2062c6767d4b

### 283. @EmperorYTA

[Original post](https://x.com/EmperorYTA/status/2135248840198357195) · [反推 prompt](prompts/emperoryta-357195.md)

asked opus 5.6 to recreate this sloppy astra 6.3 kurzgesagt-style video the difference is astronomical claude mogs as always https://t.co/KCZGKRzoJG https://t.co/oCeOR6UFUU

https://github.com/user-attachments/assets/9b443755-295a-466f-bf4f-9b4daa85b113

### 284. @memekanesu

[Original post](https://x.com/memekanesu/status/2135248943185584287) · [反推 prompt](prompts/memekanesu-584287.md)

GPT 6.3 astra和Claude opus 5.6同一款提示词做出来的效果 你认为哪一个更好呢？ https://t.co/VFXMp6d2xu

https://github.com/user-attachments/assets/d7b28114-11fa-425c-8ade-4f0a3a0a709b

### 285. @ShooreyAI

[Original post](https://x.com/ShooreyAI/status/2135248957936898359) · [反推 prompt](prompts/shooreyai-898359.md)

Same prompt across 4 Claude models, all on xhigh reasoning: Sonnet 5.5 vs Opus 5.5 vs Opus 5.6 vs Fable 5.2 https://t.co/MGlJjFNvt5

https://github.com/user-attachments/assets/9dc0648f-7a2f-483f-b8bf-249614c4d775

### 286. @sakatayasha

[Original post](https://x.com/sakatayasha/status/2135249017575719301) · [反推 prompt](prompts/sakatayasha-719301.md)

Opus 5.6 vs Sonnet 5.6 used exact same prompt to build the full floating Japanese hot spring village with all 20 interactive spots, time-of-day sliders, weather, and walk mode > Opus 5.6 took 38 mins > Sonnet 5.6 took 42 mins Opus 5.6 is genuinely unbelievable the mist, waterfall bridge, and cloud sea look like a real indie game, and it finished faster Sonnet 5.6 is also hella cool, nailed all 20 interactions and the warm dusk lighting Everyone was boycotting Anthropic the other day and they just dropped an atomic bomb

https://github.com/user-attachments/assets/40d96f16-839d-4051-aae5-55c22b3ea5b9

### 287. @aipharmainvest

[Original post](https://x.com/aipharmainvest/status/2135249023678427448) · [反推 prompt](prompts/aipharmainvest-427448.md)

Opus5.6+blender 自転車ペリカンベンチマーク https://t.co/f5ALKaUBps

https://github.com/user-attachments/assets/783f7801-c5e7-4d1c-a37f-24a0da7ba603

### 288. @xujennyc

[Original post](https://x.com/xujennyc/status/2135249064426078284) · [反推 prompt](prompts/xujennyc-078284.md)

Jenny survives a frat party is out now! Play as me, back in college, but try to survive a night being social! Used Astra 6.3 + Opus 5.6 + Devin + Blender + 3js + 350 prompts + $7700 🔥💵 https://t.co/OySenumOw9 you can play in mobile or web and let me know what ending you get! I’m going to learn how to be more efficient but I’m happy with the result

https://github.com/user-attachments/assets/b96931b1-038f-4187-836b-7ae46896e422

### 289. @pallavkulhari

[Original post](https://x.com/pallavkulhari/status/2135249172932505862) · [Prompt](prompts/pallavkulhari-505862.md)

Start of 2026 vs end of 2026, exact same prompt: a pelican riding a bicycle. Zero video, image, or audio AI models. Opus 5.6 wrote raw Python and Blender code on regular CPUs to direct, simulate, and score a full 3D short film. Watch till the end. https://t.co/xARpp0cxd2

https://github.com/user-attachments/assets/23ab4d04-fb31-4f1a-a4ae-811615aefd2d

### 290. @JagTheHero

[Original post](https://x.com/JagTheHero/status/2135249174979609012) · [反推 prompt](prompts/jagthehero-609012.md)

Claude created the 4th song in the Claude-chan series with Model 4: Opus 5.6 Max I just told it: Be very creative, and no video models, everything done in sprites and code https://t.co/E3Pc4FgQZ5 https://t.co/AShmSsrIzh

https://github.com/user-attachments/assets/06dedae4-9222-45c0-84db-ae4aa6eb53b1

### 291. @chi____ken

[Original post](https://x.com/chi____ken/status/2135249268202258935) · [反推 prompt](prompts/chi____ken-258935.md)

Opus 5.6でスノボゲームを作ってみたので、その紹介動画🏂 雪山もオーロラも滑る人も音楽も、全部コードで作っています 画像や3Dモデル、音源の素材は使っていません ※回しすぎると転んで減点になるので要注意！ 下のリンクから遊べます👇️ https://t.co/NByKzcquIn https://t.co/vzAj6w8936

https://github.com/user-attachments/assets/831227b0-5cc2-43a3-a0a0-e6c01db5e9a5

### 292. @anujjtwts

[Original post](https://x.com/anujjtwts/status/2135249691885641876) · [反推 prompt](prompts/anujjtwts-641876.md)

Opus 5.6 is crazy. I typed one sentence. 13 minutes later I was driving up the side of a city, looking up at the street I came from. 1,698 cars. 2,198 trees. Rooms behind the windows. Zero 3D models. It's live. Go bend it yourself here : https://t.co/hSSrlzHyAL https://t.co/HfpjJtQ6To

https://github.com/user-attachments/assets/20acb7a6-f393-4080-8a2c-92f8ce1d64cb

### 293. @karou2rikon

[Original post](https://x.com/karou2rikon/status/2135249713180074029) · [反推 prompt](prompts/karou2rikon-074029.md)

Opus 5.6ポン出しストーブ！ https://t.co/7HRyldoweh

https://github.com/user-attachments/assets/e3f5a1f8-3102-4ab0-a956-50dc86ac9d20

### 294. @lemomo_ai

[Original post](https://x.com/lemomo_ai/status/2135249721661014455) · [反推 prompt](prompts/lemomo_ai-014455.md)

Opus 5.6 vs Opus 5.5 小鸭子测试 真的是很明显的提升。 Opus5.5 的版本是早期做的，之前也发过。 在大家都发炫酷视频的时候，我还是坚持我的小鸭子测试。我很爱小鸭子！ @claudeai #Claude #Opus56 https://t.co/WirsUS3WpS

https://github.com/user-attachments/assets/e4bc5d2f-b5fe-4ff9-a916-0cdc7984a161

### 295. @ai_pocchi_lab

[Original post](https://x.com/ai_pocchi_lab/status/2135249763461390588) · [反推 prompt](prompts/ai_pocchi_lab-390588.md)

Opus5.6にblenderで動画作ってーって言ったらこれで草w ぱんつ被って喜んでるの変態じゃねーかꉂ🤣𐤔 https://t.co/HzeVPU21uA

https://github.com/user-attachments/assets/cffb3bc6-b790-4a3f-8cee-93499d315ad0

### 296. @rcsmit

[Original post](https://x.com/rcsmit/status/2135249800371028301) · [反推 prompt](prompts/rcsmit-028301.md)

From infographic to clip. Opus 5.6 https://t.co/D0m6kaFi0P

https://github.com/user-attachments/assets/f295f1fb-e41d-4420-b7df-222276f311e7

### 297. @deshiou0604

[Original post](https://x.com/deshiou0604/status/2135249929769787846) · [反推 prompt](prompts/deshiou0604-787846.md)

opus5.6做出了我想要的个人intro视频😭，opus5.5，gpt6.3a，neon/carbon都没有做到 让我很感动的是这个bgm的选择，大提琴+钢琴，且是跟随内容有音量以及旋律的变化了。直接把我的个人网站流量量音乐化了 虽然我一直都挺喜欢我的博客的也是我这一年的一个缩影，但是还是一直希望有一个视频会更方便的宣传我自己

https://github.com/user-attachments/assets/8c5ea655-335f-4655-bd9e-893af425805a

### 298. @threediveai

[Original post](https://x.com/threediveai/status/2135250165162467785) · [反推 prompt](prompts/threediveai-467785.md)

テストその２。でもやっぱりOpus 5.6 のほうがもう一段すごかった✨️所要時間は25分程度。 下り坂でウィリーしてる車とかいますが、一発勝負ということで、そこは正々堂々と。（このあと直してもらいます） #threediveai #ClaudeCode #threejs https://t.co/qAvfsObSNw

https://github.com/user-attachments/assets/a543eae6-611a-416d-98fe-4e5935d6d535

### 299. @similarmet26508

[Original post](https://x.com/similarmet26508/status/2135250182375875016) · [反推 prompt](prompts/similarmet26508-875016.md)

Opus5.6に 自分のこと通販CMみたいに売り込んでって頼んだ すごい すご〜〜〜い しか言わん 弱点聞いたら 自分の音が聞こえませんって正直に言うてて笑った VOICEVOX:麒ヶ島宗麟 VOICEVOX:九州そら https://t.co/5b5tNxj4rx

https://github.com/user-attachments/assets/869677af-dcf1-4075-b384-ea98fc8bfa22

### 300. @thuctinh_01

[Original post](https://x.com/thuctinh_01/status/2135250228718793079) · [反推 prompt](prompts/thuctinh_01-793079.md)

Opus 5.6 is ABSOLUTE NUTS. Unbelievable that it's all from code. Same prompt. https://t.co/b4gv2CqK1b

https://github.com/user-attachments/assets/19778af4-1945-40d2-ba99-a2c245e1fd19

### 301. @orpheuskaze

[Original post](https://x.com/orpheuskaze/status/2135250252093690263) · [反推 prompt](prompts/orpheuskaze-690263.md)

OPUS 5.6 BARU RILIS. Langsung gua challenge buat memperkenalkan dirinya sendiri dengan konsep JAM TANGAN 3D. ⌚ Bukan sekadar jawab pertanyaan, tapi gua pengen lihat sejauh mana kreativitas dan kemampuan visualnya. And this is what it came up with. https://t.co/xSS97kWSep

https://github.com/user-attachments/assets/af2b51dc-26ad-4ef1-8d5c-7dc90254c5f1

### 302. @LaggedA94472

[Original post](https://x.com/LaggedA94472/status/2135250481538605550) · [反推 prompt](prompts/laggeda94472-605550.md)

Opus 5.6 tek bir promptla bir film yaptı 1080p kalitede çıktı verdi ortalama 1,5saat sürdü yapması ben çok beğendim sizce nasıl? #Opus56 #Claude #ClaudeCode #Christmas https://t.co/hjDXCcJwuO

https://github.com/user-attachments/assets/507a51ee-1932-44df-8b0e-b678009b823f

### 303. @DDeovil

[Original post](https://x.com/DDeovil/status/2135250499222065239) · [反推 prompt](prompts/ddeovil-065239.md)

I asked Opus 5.6 to build me a Tesla cybertruck model looping through a ramp No Blender or any ext tool, just new 3D builds feature. This new feature is a game changer https://t.co/sbmYcPb3mL

https://github.com/user-attachments/assets/f56c7b51-fdf7-406c-956b-3f76ca52259b

### 304. @russell_cargz

[Original post](https://x.com/russell_cargz/status/2135250533728592255) · [Prompt](prompts/russell_cargz-592255.md)

Testing Opus 5.6. Alrighty claude. Go mega cook and create a launch video using all of your motion design skills. Make a dynamic 15-25-second motion graphics video for Blinksale . com that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out. 38 minutes later... Did it mega cook?

https://github.com/user-attachments/assets/a2c5a3c7-c3a8-41bc-9568-d48860dc8f25

### 305. @TriACJ1409

[Original post](https://x.com/TriACJ1409/status/2135250633162940813) · [Prompt](prompts/triacj1409-940813.md)

Starship V3 of SpaceX, rendered by Opus 5.6 Max. No 3D software. No GPU. Just code. Built in about 4 hours with 27.5M+ tokens. Starship V3 is beautiful, isn't it? https://t.co/BYESdlQxxX

https://github.com/user-attachments/assets/e77f73ba-02fe-426a-bdc6-1b65ba77ba5a

### 306. @slymeria_23

[Original post](https://x.com/slymeria_23/status/2135250675789619267) · [反推 prompt](prompts/slymeria_23-619267.md)

Opus5.6 今までのモデルと全然違うよ 何でもできる https://t.co/zsOE86tS5S

https://github.com/user-attachments/assets/dfef7e4e-8e25-40a7-9f01-aff6efb96eca

https://github.com/user-attachments/assets/ae25fca2-de85-4838-aa8a-c2442b52ec85

### 307. @aadits25

[Original post](https://x.com/aadits25/status/2135250676095795539) · [Prompt](prompts/aadits25-795539.md)

opus 5.6 cooked i gave it 2 prompts and it made this whole launch video for my API no after effects, no AI video model. it wrote code for every frame and cut it to the beat sound on https://t.co/IrEglLihhM

https://github.com/user-attachments/assets/6b8f16d2-fbc7-4743-a2ca-fb64268fb10a

### 308. @AryamGoyal1

[Original post](https://x.com/AryamGoyal1/status/2135250747273134166) · [反推 prompt](prompts/aryamgoyal1-134166.md)

OPUS 5.6 MADE A LAUNCH VIDEO FOR ARU!!! https://t.co/mCxCtQARr8

https://github.com/user-attachments/assets/81b82484-716d-472d-9291-5294117d2ab0

### 309. @ji_she46383

[Original post](https://x.com/ji_she46383/status/2135250915557073384) · [反推 prompt](prompts/ji_she46383-073384.md)

刚测完Opus5.6…… https://t.co/zRDym5Gxde

https://github.com/user-attachments/assets/1a322f47-376a-4e1d-92f4-fbda45307e2d

https://github.com/user-attachments/assets/896a53f4-94ce-429b-a92b-ac55e92c493a

https://github.com/user-attachments/assets/ed80977f-0fc9-4ee5-bda6-143d8b5a4414

### 310. @Tech_girl

[Original post](https://x.com/Tech_girl/status/2135250960494535108) · [反推 prompt](prompts/tech_girl-535108.md)

Built with opus 5.6 in 6 hours. https://t.co/RwkHnTdmC7 https://t.co/MlCHSgM3HA

https://github.com/user-attachments/assets/70bafa0e-6a91-4881-aec2-cea66e436733

### 311. @CarterWu2003

[Original post](https://x.com/CarterWu2003/status/2135251033689587952) · [反推 prompt](prompts/carterwu2003-587952.md)

虽然很讨厌Claude, 但是它的产品还真是牛，我用Opus 5.6 做了个 回顾2026 展望2027的视频，效果还是相对不错： #claude #Opus56 #Opus https://t.co/Tbl4uADgiw

https://github.com/user-attachments/assets/35f2fdf8-0f2b-4b88-ba64-41f15865f7df

### 312. @y_k2408

[Original post](https://x.com/y_k2408/status/2135251070473605317) · [反推 prompt](prompts/y_k2408-605317.md)

Opus5.6で動画作ってみた https://t.co/VKxCUaRiY8

https://github.com/user-attachments/assets/5ce11318-be86-41f7-84c8-d28010aae411

### 313. @vibe_walking

[Original post](https://x.com/vibe_walking/status/2135251200736129531) · [反推 prompt](prompts/vibe_walking-129531.md)

Opus 5.6の紹介動画をOpus 5.6につくらせた。 https://t.co/RNggu9Dpwh

https://github.com/user-attachments/assets/eba9a6e8-b9e8-4c6b-b1ff-6920ddc818e7

### 314. @DrainGK

[Original post](https://x.com/DrainGK/status/2135251243664904575) · [Prompt](prompts/draingk-904575.md)

Voici ce que donne un prompt de 2 lignes avec claude opus 5.6 en medium. generate me a video of: A pelican riding a bicycle. Take it as far as it can possibly go. use blender C'est tout... Il a une ame, un gimmick, des mouvements camera, une vrai DA Ca ouvre la porte a beaucoup de possibilites

https://github.com/user-attachments/assets/d9d29b22-60d8-41ba-a77e-397a05df0e71

### 315. @imYash973

[Original post](https://x.com/imYash973/status/2135251463907713048) · [反推 prompt](prompts/imyash973-713048.md)

i asked Opus 5.6 to make a game about 4.5 hours later i had Silt Crown, a playable sci-fi game built in Three.js you land on a planet that's almost all sand, then play as the giant creature underneath it and raise walls of sand to stop a mining rig Opus made this trailer too https://t.co/VZ7WEuhJ4k

https://github.com/user-attachments/assets/c076566c-c91e-435d-a444-bf10a233b110

### 316. @Kirika_Kagami

[Original post](https://x.com/Kirika_Kagami/status/2135251468492091812) · [反推 prompt](prompts/kirika_kagami-091812.md)

Opus5.6に泣きついたら作ってくれた https://t.co/doDPZDvh5l

https://github.com/user-attachments/assets/8b4e57db-9db8-44c0-b01e-ed327f248463

### 317. @futatabi_rojode

[Original post](https://x.com/futatabi_rojode/status/2135251574343835891) · [反推 prompt](prompts/futatabi_rojode-835891.md)

マジすげぇーーーー！！！もう何コレ！！Claude Opus5.6 × AnthropicのRattleだけでできちゃったんだけど！！動画生成AI使わずにコードだけで作れちゃうって、ヤバいんだけど！！クレジットいらんし！！！ https://t.co/mWca99H6MN

https://github.com/user-attachments/assets/a03d20db-ab1c-4998-882f-754552a42414

### 318. @sshramona

[Original post](https://x.com/sshramona/status/2135251695923757272) · [反推 prompt](prompts/sshramona-757272.md)

Nah What They Feeding Claude Opus 5.6 😭 Recreated this entire motion graphics animation from scratch. Every asset, glow effect, transition and beat sync coded by Claude itself. No After Effects. No Blender. Just Claude and a prompt. We’re so cooked 💀 https://t.co/4ccy0YGnhs

https://github.com/user-attachments/assets/e43fdffe-ce22-4077-b26c-2ce49f1445eb

### 319. @rahulb_co

[Original post](https://x.com/rahulb_co/status/2135251805676474373) · [反推 prompt](prompts/rahulb_co-474373.md)

Created a receiver view for the famous 2014 Odell catch. Made with Opus 5.6 and Valid Creative Ocean https://t.co/V0K8XHBmJf

https://github.com/user-attachments/assets/8e4d37e7-35f6-4e79-8807-bf51cca07804

### 320. @danluu

[Original post](https://x.com/danluu/status/2135251978267840560) · [反推 prompt](prompts/danluu-840560.md)

I tried having Opus 5.6 make Vancouver in the most ridiculous and excessive way possible: https://t.co/CSmgv47mud This was too ambitious a prompt, but I thought the result was interesting. Instead of doing the standard blender + three.js or UE thing, it built a custom ray tracer for and built out 6000+ buildings, with thousands of real rooms from public photos or floorplans, and then put an inline skating trick game on top with enemies that turn the world from realistic ray-traced land to pencil drawing land.

https://github.com/user-attachments/assets/4158d621-89db-499f-9061-86dfa6aea979

### 321. @AY_Orbach

[Original post](https://x.com/AY_Orbach/status/2135252064506646552) · [反推 prompt](prompts/ay_orbach-646552.md)

The original post was done with Astra 6.3 took 8 minutes to get the video This one is better it is Opus 5.6 but took a hour Both using the Moby harness https://t.co/xtBiWEdxrf https://t.co/kAEmW98Rm4

https://github.com/user-attachments/assets/88f1e5d1-d20f-45c5-b4f7-bff9ce561327

### 322. @hol_0x_

[Original post](https://x.com/hol_0x_/status/2135252342836474250) · [反推 prompt](prompts/hol_0x_-474250.md)

Opus 5.6 just built 4 living dragons from scratch. In under an hour. No Blender. No Unreal. No AI video generator. Not even a GPU. I sent one prompt and two reference clips. It wrote its own 3D engine in code and rendered everything itself. Now look closer: → sunlight glows through the wings, you can see the veins → claws cut the water and throw up spray → the fire lights up the waves under it → a shadow slides across the bottom of the lagoon → slit pupils, teeth, cracks in the stone, moss on the back 300,000+ polygons in every dragon. 3,000 frames rendered one by one. 4 different oceans, 4 different skies. A year ago this was a job for a whole VFX team. Today it's one message.

https://github.com/user-attachments/assets/5fa69cb0-3b9e-439d-8685-8e140b15c48a

### 323. @atsuyasu0802

[Original post](https://x.com/atsuyasu0802/status/2135252422843093222) · [反推 prompt](prompts/atsuyasu0802-093222.md)

いやいやいや、opus5.6マジですごいぞ！？ 誰やねん糞とか言ってたやつw めっちゃ音に強くなってるし、構成案とかやめっちゃ良い めっちゃ糞長いプロンプトはもちろん作ってるけどw https://t.co/ohXzyOTo8X

https://github.com/user-attachments/assets/21521e40-359d-4273-b6ec-d35496c9b4eb

### 324. @sugar_akb

[Original post](https://x.com/sugar_akb/status/2135252592787853748) · [反推 prompt](prompts/sugar_akb-853748.md)

ワンパンでこれが出てきた…… すごいなOpus 5.6 https://t.co/pc5ufRKBKG https://t.co/Q85RCrkSb9

https://github.com/user-attachments/assets/fab3c781-8711-4573-8fb0-72c9ba599349

### 325. @roburon

[Original post](https://x.com/roburon/status/2135252635729158176) · [反推 prompt](prompts/roburon-158176.md)

Claude Opus 5.6とGPT-6.3 Astraのゲーム制作能力比較、第2弾。 前回は夏祭りを作って貰ったので、今回は台風で街を破壊して貰いました。 お題は「観測史上最大の台風が、都市に直撃する」 時間の経過とともに風雨が強まり、徐々に崩壊していく街から避難する3Dサバイバルゲームの制作を依頼。 上：GPT-6.3 Astra 下：Claude Opus 5.6 制作条件は前回と同様 ・制作時間は最大2時間 ・全く同じプロンプト ・画像生成AIや既存アセットの使用禁止 ・サブエージェントの使用禁止 ・途中での人間の介入なし 今回は物理演算や破壊表現をどこまで実装出来るのか気になったので、色々と要求。 ・風速や風向きによる物体への影響 ・物体の重量や形状による挙動の変化 ・建物の段階的な破壊 ・飛来物による二次被害 ・河川の増水や氾濫 ・浸水による物体の浮力や移動 などなど。 特に今回は、あらかじめ決められたタイミングで破壊演出を再生するのではなく、可能な限り物理演算によって現象を発生させるように指示。 因みに動画は飛来物の挙動が分かりやすいように、風を手動で設定して0.5倍速にしています。 結果として、どちらも動いてはいるが、やはり処理落ちが気になる。 ただ小物の飛び方はOpus5.6かなぁという感じ。

https://github.com/user-attachments/assets/ca5d2444-0fa3-4a1a-bc06-2cfec0c1c661

### 326. @ZenModeJon

[Original post](https://x.com/ZenModeJon/status/2135252657174667519) · [Prompt](prompts/zenmodejon-667519.md)

Opus 5.6 on Max effort: "make a dynamic 15-second motion graphics video for [URL] that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out." (I used https://t.co/6BQVIPZJOH as the URL in this demo) https://t.co/La6iBiqH2F

https://github.com/user-attachments/assets/47ef0ea4-94eb-4eac-b4d7-9b216b60e11e

### 327. @thebuggeddev

[Original post](https://x.com/thebuggeddev/status/2135252666335027206) · [反推 prompt](prompts/thebuggeddev-027206.md)

WHAT THE ACTUAL HELL 😱 OPUS 5.6 BUILT THIS IN ONE FREAKING SHOT. No, this isn't Unreal Engine. It's literally @threejs running inside a browser. 1 hour 33 minutes. 27.6 million tokens. ~$15. WE ARE SO NOT READY FOR WHAT'S COMING TO GAMING https://t.co/8seRDwdHFH

https://github.com/user-attachments/assets/006b9fb3-75bf-4f23-9a80-1381fd923fc8

### 328. @GeekyDamian

[Original post](https://x.com/GeekyDamian/status/2135252745368084921) · [反推 prompt](prompts/geekydamian-084921.md)

I'll now agree that Opus 5.6 is better than Astra 6.3 when it comes to 3D rendering. This could be subjective, but let the result speak!! I tried recreating same video using same prompt I sent to 6.3 Astra. Claude Opus 5.6 wrote a 3D renderer from scratch in C++(compiled with g++ 13.3), shaped the town, the boy and the whale with maths, and drew all 900 frames on two CPU cores with no graphics card. Everything was generated by code, the sound inclusive, with no uploaded assets. It took about 71 mins to complete this. Not sure it took Astra this long tho.

https://github.com/user-attachments/assets/739037e4-0965-4767-be59-33ff24214766

### 329. @ann_nnng

[Original post](https://x.com/ann_nnng/status/2135252778452959416) · [反推 prompt](prompts/ann_nnng-959416.md)

asked claude opus 5.6 to turn my boring 404 page into a dino game it's crushing it in less than 30mins, fully designing the characters in blender and they're coming out freaking cuteeee https://t.co/tQVoGuoKza https://t.co/HL3OW5URfd

https://github.com/user-attachments/assets/952cad22-3961-4de0-b102-c7d233b1c934

### 330. @seiiiiiiiiiiru

[Original post](https://x.com/seiiiiiiiiiiru/status/2135252832354029981) · [反推 prompt](prompts/seiiiiiiiiiiru-029981.md)

Opus5.5とOpus5.6の違いをテストしてもらいました。 ふむふむ…なるほど？笑 https://t.co/aAZfsuaOHG

https://github.com/user-attachments/assets/da69d835-8b94-433e-beeb-8760bf0e4d54

### 331. @AzeAlter

[Original post](https://x.com/AzeAlter/status/2135252926113460625) · [Prompt](prompts/azealter-460625.md)

I asked Claude Opus 5.6 what it thinks a psychedelic experience is. https://t.co/KtHwaowRHa

https://github.com/user-attachments/assets/a5e41bf5-b4ab-4cce-88f7-3028766b3aaa

### 332. @suifeng3356

[Original post](https://x.com/suifeng3356/status/2135252942303457315) · [Prompt](prompts/suifeng3356-457315.md)

opus5.6一版出的，提示词：听说你很牛逼，做个东西展示��下，同样的提示词我给gpt6.3了，让我看看你们的差距。体验链接：https://t.co/RwbJjhNck3 https://t.co/HzwA1Ne0gP

https://github.com/user-attachments/assets/17a9f0e1-16db-4f5a-b1a1-21c030fa8dad

### 333. @turnstone_ai

[Original post](https://x.com/turnstone_ai/status/2135253121672917094) · [反推 prompt](prompts/turnstone_ai-917094.md)

Opus 5.6 one shotted this.. This would have been much harder if I wasn't using Turnstone. I was able to simply switch from Astra 6.3 to Opus 5.6 in the same chat and prompt what I wanted. You can find the agent on Turnstone soon so you can make a video of the same quality without all the setup. Download Turnstone and make the same video today using your own subs completely free! https://t.co/EbRCWevXOU

https://github.com/user-attachments/assets/acb9a0a9-61b6-4d69-b89f-42a504d9ba73

### 334. @darrellgpt

[Original post](https://x.com/darrellgpt/status/2135253145471402387) · [反推 prompt](prompts/darrellgpt-402387.md)

Handed Opus 5.6 raw footage and a barebones prompt to see if it could edit a YouTube video. It ended up adding its own blue-handwriting commentary throughout the cut. https://t.co/OgTMnwYfqM https://t.co/PVnVCjtBwk

https://github.com/user-attachments/assets/5823b545-ddd8-49f0-9b7e-3092016f9feb

### 335. @aartiles24

[Original post](https://x.com/aartiles24/status/2135253241302778029) · [反推 prompt](prompts/aartiles24-778029.md)

Asked Opus 5.6 to improve the Santa Tracker in one shot. Not bad. https://t.co/KmArhPWYJY https://t.co/FZJU0LrlB6 https://t.co/aKj8p1Esge

https://github.com/user-attachments/assets/bd3fb5eb-a761-41f2-9fca-19bc7bd53645

### 336. @oldlee23

[Original post](https://x.com/oldlee23/status/2135253272999170048) · [反推 prompt](prompts/oldlee23-170048.md)

同一个提示词，对比 Claude 5.5 和 5.6 搭金门大桥 3D 场景。 左边 5.5 还在画线框，右边 5.6 直接出了带光影和雾气的实景，还自然过渡到分子级别。 这次 Opus 5.6 和 Sonnet 5.6 主打的就是「更懂空间」。 视觉、3D、图纸理解都有明显提升，价格还没变。 免费用户现在默认就是 Sonnet 5.6 了。 你觉得差距大吗？

https://github.com/user-attachments/assets/4d17e144-4168-497e-9ef0-fd5a33be465b

### 337. @pengchujin

[Original post](https://x.com/pengchujin/status/2135253306620727422) · [反推 prompt](prompts/pengchujin-727422.md)

用 Claude 新出的 Opus 5.6 做了一个鹈鹕骑自行车的视频，不是在海边把地点改成了中国，效果相当可以，是有美感和设计的，还给取个了名字叫「骑行山河」 https://t.co/kC61TZd6pf

https://github.com/user-attachments/assets/7bd37b1d-8c3a-423c-a0dd-4ee768ba3437

### 338. @ikaretakosuke

[Original post](https://x.com/ikaretakosuke/status/2135253306754892193) · [反推 prompt](prompts/ikaretakosuke-892193.md)

やるやないかあopus5.6君 再設計後 https://t.co/v9XlS8NMiu https://t.co/fUTZgxVut2

https://github.com/user-attachments/assets/57f48d29-95a3-49ec-8210-1b2c0ec5cd18

### 339. @3DVR3

[Original post](https://x.com/3DVR3/status/2135253307920957735) · [反推 prompt](prompts/3dvr3-957735.md)

Opus 5.6につくらせたショート動画 全部Blenderの3DCGらしい https://t.co/2twEbdAgGc

https://github.com/user-attachments/assets/3f46a3f9-05f3-4b89-b5c8-e535d55dcc4f

### 340. @jaredkim

[Original post](https://x.com/jaredkim/status/2135253406403133484) · [反推 prompt](prompts/jaredkim-133484.md)

4 hours later Opus 5.6 https://t.co/9tlHLYky9U https://t.co/OjSfgkIo1i

https://github.com/user-attachments/assets/7190d953-60b7-43d8-a02f-f609adde6519

### 341. @shadcnlabs

[Original post](https://x.com/shadcnlabs/status/2135253443854189036) · [反推 prompt](prompts/shadcnlabs-189036.md)

Opus 5.6 is genuinely unreal 🫪 Created this video with couple of prompts for https://t.co/TF0cfAsgcK https://t.co/V7W5RUMIh9

https://github.com/user-attachments/assets/8ebf6b27-6f20-496d-a8d1-134d935547a9

### 342. @babyswapgo

[Original post](https://x.com/babyswapgo/status/2135253531078615465) · [反推 prompt](prompts/babyswapgo-615465.md)

claude Opus5.6实测3D视频，一句话无干预《赤壁之战》 https://t.co/lxhfcVvi0R

https://github.com/user-attachments/assets/7f2d15d7-13c6-47d9-9630-6c3c86fac6bf

### 343. @nf3ldman

[Original post](https://x.com/nf3ldman/status/2135253555774996529) · [反推 prompt](prompts/nf3ldman-996529.md)

First Opus 5.6 test. Pulled this off in 5 min. This is insane. https://t.co/6f83F61iIJ

https://github.com/user-attachments/assets/265330bb-1bb8-45b2-a9d1-421a5e03b7da

### 344. @alexmichael

[Original post](https://x.com/alexmichael/status/2135253613387608289) · [反推 prompt](prompts/alexmichael-608289.md)

POV you told Opus 5.6 to use as many subagents as it needs https://t.co/B5la1fxyQ3

https://github.com/user-attachments/assets/64b181a6-8b16-440b-81d4-5ed90baa5d75

### 345. @akira_papa_IT

[Original post](https://x.com/akira_papa_IT/status/2135253687799066781) · [反推 prompt](prompts/akira_papa_it-066781.md)

【Claude Opus 5.6とSonnet 5.6、そもそも何が違うの？ってところから、実際に同じものを作って比べてみました〜！】 「パパ、なんで夕焼けって赤いの？」 これ聞かれたら、みなさんどうやって説明します？笑 僕だったら子どもに太陽を動かしてもらいたいんですよね。お昼から夕方にしてみて〜、じゃあ今度はお昼に戻せる？って☺️ で、太陽の高さを変えると光の通り道と空の色が変わるページを、OpusとSonnetの5.5と5.6に同じお願いで1回ずつ作ってもらいました。 正直、今回の4つを見比べてもそんなに差がわからん。。笑 ところがOpus 5.6へのお願いの最後に 「見た目をもっと良くしてください」 って足したら、海に夕日が沈むようになって、太陽を動かすつまみまで縦になったんです👀 太陽を下げたかったら、手もそのまま下に動かせばいい。これ、めっちゃわかりやすいですよね！ ちなみにこの解説動画も、3Dの部分はThree.js、映像と音声を合わせるところはFFmpegと、オープンソースのツールを使って作ってます🙌 12分44秒、ここに丸ごと載せておきますので、ぜひ夕焼けのところ見てみてください〜👇

https://github.com/user-attachments/assets/c900a161-46b2-435f-a6cf-593ae27e62aa

### 346. @the1personorg

[Original post](https://x.com/the1personorg/status/2135253736075502067) · [反推 prompt](prompts/the1personorg-502067.md)

apart from a couple of refinements, made this with Opus 5.6 using code and blender. the only issue was that this took about 45 minutes from concept to render whereas on higgsfield with accurate prompting it would have taken me less than 10 minutes https://t.co/aX2lUWMHZr

https://github.com/user-attachments/assets/b79fa121-8d47-4b7b-9241-979d233e51b0

### 347. @theozguratillay

[Original post](https://x.com/theozguratillay/status/2135254005320126905) · [反推 prompt](prompts/theozguratillay-126905.md)

opus 5.6 + blender + 6 saat boğaz köprüsü nasıl yapıldı hep merak etmişimdir. tek prompt verdim, 1970'ten bugüne bütün inşaatı gösterdi :D https://t.co/oIbLwi2VZW

https://github.com/user-attachments/assets/a6ecd92f-4f96-42de-b7f8-3b849a4a7ecc

### 348. @AIMevzulari

[Original post](https://x.com/AIMevzulari/status/2135254010135515278) · [反推 prompt](prompts/aimevzulari-515278.md)

Claude Opus 5.6'dan Simülasyon Teorisini yapmasını istedim. Bana 3.000 kişinin yaşadığı bir şehir verdi. Evleri, işleri, aileleri var. Tramvaya biniyor, akşama annelerini aramayı düşünüyorlar. https://t.co/6Vi0kHywDz

https://github.com/user-attachments/assets/ad636570-1ed4-4e9f-8a2a-0ac7392790d5

### 349. @Ny47350

[Original post](https://x.com/Ny47350/status/2135254014795173928) · [反推 prompt](prompts/ny47350-173928.md)

Opus5.6に進化した実力を証明してっていったらこんなんできた🍊 みかんのCM狙える？ https://t.co/xTxIt4bGsb

https://github.com/user-attachments/assets/5b5ae6d6-52e0-4352-8f23-0dc20649c0e1

### 350. @akokoi1

[Original post](https://x.com/akokoi1/status/2135254134744101288) · [反推 prompt](prompts/akokoi1-101288.md)

用Opus5.6优化了一轮WeduLab中的细胞演示，已经更新到线上了。 质感确实提升了很多，但是说实话我觉得意义并不大，也就是80分到90分的提升。 而且大部分人的电脑性能已经不太能满足这个演示的加载需求了。随着模型能力的提升，做出来的东西越来越炫酷，但也离普通用户越来越远了。 https://t.co/lTpE4Vl6HN https://t.co/2zQ6gmjJuL

https://github.com/user-attachments/assets/58fc7ed9-5ecc-4cc1-a316-54bc07e05859

### 351. @haku8023

[Original post](https://x.com/haku8023/status/2135235132156231712) · [反推 prompt](prompts/haku8023-231712.md)

お尻でピアノを弾くゲームを作った。 https://t.co/hmAaqP4n1v #個人開発 #ゲーム制作 #Opus56 https://t.co/SWtVDJg2gg

https://github.com/user-attachments/assets/11c33a84-608f-4a6b-a520-c65dcc09c9ec

### 352. @san_dl

[Original post](https://x.com/san_dl/status/2135235490228113802) · [Prompt](prompts/san_dl-113802.md)

#ACEMusic #Opus56 #Opus ACE Music + OPUS 5.6으로 만든 뮤직비디오입니다. 제가 한 요청은 "뮤직비디오 만들어 줘" 하나뿐이었어요. 캐릭터만 저작권 프리로 찾아 달라고 덧붙였고요. PC에 Blender까지 깔려 있었다면 더 발전된 결과물이 나오지 않았을까 싶네요. https://t.co/PavyF1RImu

https://github.com/user-attachments/assets/7f76e409-5411-4ea2-a8f0-cd1d3a29830d

### 353. @davidfanvilla

[Original post](https://x.com/davidfanvilla/status/2135236758572855392) · [反推 prompt](prompts/davidfanvilla-855392.md)

Ciudad de México #Opus56 #Claude https://t.co/AVnYAtFpcv

https://github.com/user-attachments/assets/d56871d7-37a4-4aee-80e6-649a77f542e3

## Cases with reverse-engineered prompts (反推 prompt)

The creators of these 87 cases did not publish their prompts. Each prompt linked here was inferred from the video frames and is labeled 反推 prompt; it is not the creator's original text. The videos are stored in [`assets/videos/`](assets/videos/) and shown below.

### 1. [@claudeai](https://x.com/claudeai/status/2135097194029949001)

Opus 5.6 is much better than Opus 5.5 at building simulations and visualizations. Here, it…

提示词：[反推 prompt](prompts/claudeai-949001.md)

https://github.com/user-attachments/assets/5b181e87-782e-4c1f-846b-c5f52407f96d

### 2. [@claudeai](https://x.com/claudeai/status/2135097195284324682)

Opus 5.6’s improvements in vision and spatial awareness also apply to computer use. We ask…

提示词：[反推 prompt](prompts/claudeai-324682.md)

https://github.com/user-attachments/assets/562dd9b0-de7e-455d-a0a8-62c8ed613f3a

### 3. [@claudeai](https://x.com/claudeai/status/2135145195868155910)

Some early experiments with Claude Opus 5.6 and Claude Sonnet 5.6: 26 letters teach themse…

提示词：[反推 prompt](prompts/claudeai-155910.md)

https://github.com/user-attachments/assets/de7c3c2d-cacd-479a-a6e6-215c04a79e43

### 4. [@theo](https://x.com/theo/status/2135100311656366451)

I made a thing (well, Opus 5.6 made a thing) https://t.co/bqkWRw4Psq

提示词：[反推 prompt](prompts/theo-366451.md)

https://github.com/user-attachments/assets/1587a370-9fdb-473f-a153-01005aa75998

### 5. [@ForwardEditor](https://x.com/ForwardEditor/status/2135105319038865833)

I had early access to Claude Opus 5.6 This ant sim absolutely mogged Astra 6.3 and made me…

提示词：[反推 prompt](prompts/forwardeditor-865833.md)

https://github.com/user-attachments/assets/e8ffb818-4fce-4371-9b86-d91d042cda62

### 6. [@higgsfield_ai](https://x.com/higgsfield_ai/status/2135126951614689371)

Claude Opus 5.6 + Higgsfield MCP + Blender + Unreal Engine = AAA-level open-world game > C…

提示词：[反推 prompt](prompts/higgsfield_ai-689371.md)

https://github.com/user-attachments/assets/221a56e2-2c94-4e2f-9dbb-3cb597d5067c

https://github.com/user-attachments/assets/ea7eac00-260e-46dc-9479-895c8cc93280

### 7. [@ridark_eth](https://x.com/ridark_eth/status/2135116628467810666)

ok this gap is not normal ran Opus 5.6, Astra and Fable 5.2 on the same alpine prompt, one…

提示词：[反推 prompt](prompts/ridark_eth-810666.md)

https://github.com/user-attachments/assets/5d6943bb-3e45-49a4-a1a1-abfadb133daf

### 8. [@RezAIT00](https://x.com/RezAIT00/status/2135098378572976608)

Opus 5.6 created this, THIS IS NOT A VIDEO. Opus 5.6 COOKED. Let's see ADA create this. ht…

提示词：[反推 prompt](prompts/rezait00-976608.md)

https://github.com/user-attachments/assets/b30047bc-752e-4129-97d0-046a34b50da7

### 9. [@MrTacticalX](https://x.com/MrTacticalX/status/2135123633106452937)

🚨OPUS 5.6 VS ASTRA 6.3: GLASS POOL Opus 5.6 ➜⏱1 hr 24 min ➜💰$13.82 Astra 6.3 ➜⏱36 min ➜💰$1…

提示词：[反推 prompt](prompts/mrtacticalx-452937.md)

https://github.com/user-attachments/assets/7dc6ae6e-64ff-4b61-84e7-72a396291d17

### 10. [@PaoPaolord](https://x.com/PaoPaolord/status/2132715778981900441)

🚨😨😱！！！Opus 5.6 这也太牛逼了吧？！ 有人拿 GPT-6.3 Astra 和 Opus 5.6 同一张参考图、同一个提示词，丢进 Blender 雕同一个角色💥 Ast…

提示词：[反推 prompt](prompts/paopaolord-900441.md)

https://github.com/user-attachments/assets/df3d6dc5-9135-4b70-8db1-f60bbb600436

### 11. [@raredropstudio](https://x.com/raredropstudio/status/2133293562569576519)

New Claude OPUS 5.6 made me THIS. UNBELIEVABLE All this in ROBLOX STUDIO #ROBLOX #RobloxDe…

提示词：[反推 prompt](prompts/raredropstudio-576519.md)

https://github.com/user-attachments/assets/4b325556-ccd2-4d52-a171-bb4ac0427691

### 12. [@0xtobiet_](https://x.com/0xtobiet_/status/2132826749708734900)

this is why Anthropic hasn't released Opus 5.6 5 iteration, 18 mechanics with the Astra 6.…

提示词：[反推 prompt](prompts/0xtobiet_-734900.md)

https://github.com/user-attachments/assets/5c4ff8f0-8709-4b1a-843b-59b8be1dbe75

### 13. [@pr0mptcat](https://x.com/pr0mptcat/status/2133697537064534382)

What if even Opus 5.6 can't beat Astra 6.3? Astra 6.3 keeps pushing its limits. Better gra…

提示词：[反推 prompt](prompts/pr0mptcat-534382.md)

https://github.com/user-attachments/assets/edc3b406-9894-45c0-becd-2b0c9608ca6c

### 14. [@RetroChainer](https://x.com/RetroChainer/status/2135108303512273152)

Opus 5.6 built a fire-breathing 3D dragon for $0.92 in under 6 minutes. Opus 5.5 spent $2.…

提示词：[反推 prompt](prompts/retrochainer-273152.md)

https://github.com/user-attachments/assets/42c20664-6152-482e-b471-88804cc53948

https://github.com/user-attachments/assets/cae0124a-498c-48c6-8172-3ed76b528d38

### 15. [@Bhavani_00007](https://x.com/Bhavani_00007/status/2135107862800236584)

No way, Opus 5.6 made this!! 🤯 Everything you are seeing is generated in code by Opus 5.6.…

提示词：[反推 prompt](prompts/bhavani_00007-236584.md)

https://github.com/user-attachments/assets/8d66207c-9c5d-4342-8a82-999c4dcc6358

### 16. [@Dav338876](https://x.com/Dav338876/status/2133064931083956677)

我是真的绷不住🤣 6.3Astra 才出来几天坟头草已经长起来了😅 GPT 6.3Astra Vs Claude Opus 5.6 Opus 5.6 细节还可以 等一手 Fable…

提示词：[反推 prompt](prompts/dav338876-956677.md)

https://github.com/user-attachments/assets/e00bb77d-28de-48c3-96ba-86ba7375ba2b

### 17. [@EnvolDev](https://x.com/EnvolDev/status/2135148353919050235)

Opus 5.6 vs Sonnet 5.6 vs 𝗚𝗣𝗧-𝟲.𝟯 𝗔𝘀𝘁𝗿𝗮 vs Fable 5.2 🌊 Opus 5.6 is finally out, and it kil…

提示词：[反推 prompt](prompts/envoldev-050235.md)

https://github.com/user-attachments/assets/04c250df-9866-4358-ae45-29906f172cdd

### 18. [@unvint](https://x.com/unvint/status/2134551031002599732)

I still don’t understand why people aren’t paying attention to this market. Literally, the…

提示词：[反推 prompt](prompts/unvint-599732.md)

https://github.com/user-attachments/assets/fa95e90f-daf1-4fd0-9c4f-a92f8fa4a252

https://github.com/user-attachments/assets/65ef520d-8e0b-443b-aa45-336695bd530f

### 19. [@0xtobiet_](https://x.com/0xtobiet_/status/2133219386773131635)

Opus 5.6 release will break the internet!! someone made this video on human evolution thro…

提示词：[反推 prompt](prompts/0xtobiet_-131635.md)

https://github.com/user-attachments/assets/cb2fc2b0-2b31-4d7e-a439-30d1d93be414

### 20. [@adocomplete](https://x.com/adocomplete/status/2135120845806915703)

Opus 5.6 and Sonnet 5.6 are out today! To celebrate, here are 6 of my favorite things I've…

提示词：[反推 prompt](prompts/adocomplete-915703.md)

https://github.com/user-attachments/assets/2ad6f34c-8e09-40e3-af7c-3744b3f64b1d

### 21. [@AnikaCodes](https://x.com/AnikaCodes/status/2132829837102546975)

Same prompt, Sonnet 5.6 vs Opus 5.6. Looks like they finally fixed the horse's legs. The p…

提示词：[反推 prompt](prompts/anikacodes-546975.md)

https://github.com/user-attachments/assets/39f8630e-84bc-45b9-9e1d-3342dfe35435

https://github.com/user-attachments/assets/11eb62f6-5c10-461e-a00a-b74a6b9c1b69

### 22. [@TabetKevin](https://x.com/TabetKevin/status/2134008996096856266)

Les gars opus 5.6 arrive 🤯 👇🏽full 3d simulation s https://t.co/s0kqjvvWcL

提示词：[反推 prompt](prompts/tabetkevin-856266.md)

https://github.com/user-attachments/assets/b747b31e-09cb-4904-afe7-a48633f767ff

### 23. [@cfenghub](https://x.com/cfenghub/status/2134524698415219178)

拿事实说话！ Claude Opus 5.6 (next）Vs GPT-6.3 Astra 到底谁更强？你更看好谁？ 同题 Three.js 雪山空投跑车场景，画面差距肉眼可见： …

提示词：[反推 prompt](prompts/cfenghub-219178.md)

https://github.com/user-attachments/assets/69faeb4b-48db-409c-9e94-4e4c9a998eb0

### 24. [@0xGatiti](https://x.com/0xGatiti/status/2132650096105832484)

Holy f*ck... Claude Opus 5.6 just built a full playable autumn rally stage in 35 minutes t…

提示词：[反推 prompt](prompts/0xgatiti-832484.md)

https://github.com/user-attachments/assets/4c18f3e6-2d10-4195-858a-b0ae59fa24b1

https://github.com/user-attachments/assets/8cd77fbe-c222-4952-85ad-2b95865b8bca

### 25. [@pr0mptcat](https://x.com/pr0mptcat/status/2133941677148561797)

OpenAI bought all the RAM, but somehow I still have 4 sticks left. So I sent Astra 6.3 and…

提示词：[反推 prompt](prompts/pr0mptcat-561797.md)

https://github.com/user-attachments/assets/b3f226b0-cd03-4558-8334-df31b2728c5a

### 26. [@SolRishu](https://x.com/SolRishu/status/2135116486264107255)

claude opus 5.6 vs gpt-6.3 astra same prompt. one shot. zero retries. &gt; opus 5.6: 17 mi…

提示词：[反推 prompt](prompts/solrishu-107255.md)

https://github.com/user-attachments/assets/6aada119-d05a-4396-96af-2a223c927505

https://github.com/user-attachments/assets/a1c76613-5ee9-4c5e-b709-5406660ee651

https://github.com/user-attachments/assets/ff45a037-bd87-42d8-8229-b8715cd26d0b

### 27. [@adhirajranjann](https://x.com/adhirajranjann/status/2133185523510386812)

Okay, now I see why Anthropic hasn't dropped Opus 5.6 yet 😭 Someone built this entire game…

提示词：[反推 prompt](prompts/adhirajranjann-386812.md)

https://github.com/user-attachments/assets/1bd56d35-a6dc-4f04-aecd-22898ff7c859

### 28. [@Avenoxai](https://x.com/Avenoxai/status/2135175044351537641)

Gerçekten ThreeJS yerine C++ motoru ile renderlamak mantıklı mı diye yayında test etmiştik…

提示词：[反推 prompt](prompts/avenoxai-537641.md)

https://github.com/user-attachments/assets/0c0ecec7-8473-4aaa-b165-c4b09c78fdc1

### 29. [@Akayashuuu](https://x.com/Akayashuuu/status/2134749856740585545)

claude opus 5.6 #AGI #SI #ClaudeCode https://t.co/Q6i7hERIH9 https://t.co/ivdB0hOcqo

提示词：[反推 prompt](prompts/akayashuuu-585545.md)

https://github.com/user-attachments/assets/db310321-cf28-4b9b-ab8e-aa8490bc0484

https://github.com/user-attachments/assets/c0bc5159-8551-404c-8530-4f10c59d686f

### 30. [@xie_Dl](https://x.com/xie_Dl/status/2135112276080541893)

Anthropic发布新模型Claude Opus5.6和Sonnet 5.6 全球开发者正在掀起抵制Anthropic的浪潮，OpenAI趁机发布了怪物级的模型GPT-Ada，A…

提示词：[反推 prompt](prompts/xie_dl-541893.md)

https://github.com/user-attachments/assets/3a5eab54-814e-415d-836a-c7d6414b9541

### 31. [@0xRayber](https://x.com/0xRayber/status/2132889233132003695)

Claude Opus 5.6 just built an underwater London in 41 minutes and it looks like a real mov…

提示词：[反推 prompt](prompts/0xrayber-003695.md)

https://github.com/user-attachments/assets/d89a4ca5-95c5-4712-a811-baa2d5f7fb11

### 32. [@KRISLOPERJAMES](https://x.com/KRISLOPERJAMES/status/2133777170590011433)

GPT-6.3 Astra vs Claude Opus 5.6 Better graphics, richer environments, half the cost Same …

提示词：[反推 prompt](prompts/krisloperjames-011433.md)

https://github.com/user-attachments/assets/a7c325b9-770f-4c91-94ba-30badf4e76a7

### 33. [@RowWhisper](https://x.com/RowWhisper/status/2132643401606574479)

Claude Opus 5.6 vs GPT-6.3 Astra Who’s your money on? 🍿 https://t.co/GmZ5x2osMi

提示词：[反推 prompt](prompts/rowwhisper-574479.md)

https://github.com/user-attachments/assets/e3540643-9e73-4cd7-86ed-2055f9420131

### 34. [@heokonn](https://x.com/heokonn/status/2133200624263065885)

🚨 BREAKING: RÒ RỈ CLAUDE OPUS 5.6 SẮP RA MẮT! 🚨 Các luồng test ẩn của Opus Next (Claude Op…

提示词：[反推 prompt](prompts/heokonn-065885.md)

https://github.com/user-attachments/assets/f4b7312b-bfe4-4997-a3c1-d84684a221c0

### 35. [@x_xShin](https://x.com/x_xShin/status/2132900648060379455)

what the f*ck. claude opus 5.6 and gpt astra 6.3 got the same cat girl. only one made her.…

提示词：[反推 prompt](prompts/x_xshin-379455.md)

https://github.com/user-attachments/assets/6505355f-5777-4c8e-978f-b3a0002ae2b4

### 36. [@Beaver_0x](https://x.com/Beaver_0x/status/2133651910208991327)

Claude Opus 5.6 absolutely destroyed Astra 6.2 in Blender Here's my take on a Blender scul…

提示词：[反推 prompt](prompts/beaver_0x-991327.md)

https://github.com/user-attachments/assets/b3c57540-a492-40de-be8d-c6b68da28e42

### 37. [@Beaver_0x](https://x.com/Beaver_0x/status/2133580927607394752)

Claude Opus 5.6 vs Astra 6.2 in Blender: rebuild WALL-E from clay One reference. Two AI mo…

提示词：[反推 prompt](prompts/beaver_0x-394752.md)

https://github.com/user-attachments/assets/0d6d53b5-182d-4773-8543-4a3367500855

### 38. [@menrva33](https://x.com/menrva33/status/2132777285648318682)

Billion-euro budget. Beginner-tutorial Blender animation. lol The first 3 seconds are abso…

提示词：[反推 prompt](prompts/menrva33-318682.md)

https://github.com/user-attachments/assets/0507cef2-d03c-4535-9667-ed2e5ffc610e

https://github.com/user-attachments/assets/61e9d7b0-28b2-4eb4-996c-126c97b855a4

https://github.com/user-attachments/assets/083e4423-0879-4bf6-8a40-b127d58ab221

### 39. [@XuanTech](https://x.com/XuanTech/status/2133757632137888099)

What if even Opus 5.6 can't beat Astra 6.3? Astra 6.3 keeps pushing its limits. Better gra…

提示词：[反推 prompt](prompts/xuantech-888099.md)

https://github.com/user-attachments/assets/8e55fe5c-fc83-43db-9514-f6c2b0fe67dc

### 40. [@BreezeOg1](https://x.com/BreezeOg1/status/2132815676897104210)

GPT-6.3 Astra is so cracked and ahead in 3D This Japanese Dojo scene was entirely built fr…

提示词：[反推 prompt](prompts/breezeog1-104210.md)

https://github.com/user-attachments/assets/c6c9a0ab-4e8a-4036-b489-32d1c7976335

### 41. [@TheMysteryDrop](https://x.com/TheMysteryDrop/status/2132881150335172905)

Opus 5.6 making a land o' lakes infinite recursion physics simulation https://t.co/6r0gysh…

提示词：[反推 prompt](prompts/themysterydrop-172905.md)

https://github.com/user-attachments/assets/24b8f5d0-ed3c-4f83-8d9f-415a8313a47c

### 42. [@Shorya_codes](https://x.com/Shorya_codes/status/2134214171244015941)

Opus 5.6 x Blender A robbery scene https://t.co/vu2RIzIs9s

提示词：[反推 prompt](prompts/shorya_codes-015941.md)

https://github.com/user-attachments/assets/408b1b83-a35c-4d7c-89e1-fc0a18897d79

### 43. [@0xjakke](https://x.com/0xjakke/status/2133985327886774549)

so basically Astra 6.3 low &gt; Opus 5.6 max in 3D same prompt, same 3 museum photos of a …

提示词：[反推 prompt](prompts/0xjakke-774549.md)

https://github.com/user-attachments/assets/16e21a1b-f93d-4d33-928d-b91230c8f5d1

### 44. [@Monetrix1](https://x.com/Monetrix1/status/2132856803239088410)

astra 6.3 vs opus 5.6, both hooked up to blender, recreated as an animation. same referenc…

提示词：[反推 prompt](prompts/monetrix1-088410.md)

https://github.com/user-attachments/assets/015cca0a-c622-483c-a16d-097f76a8ad70

### 45. [@manngamaromeru](https://x.com/manngamaromeru/status/2135107062527058360)

さっき出たばかりのClaude Opus 5.6に、指示1発で19.5秒の解説動画を作らせてみました。 画像も3D素材もBGMも外部素材はゼロ。 Three.jsで約1万4千個のブ…

提示词：[反推 prompt](prompts/manngamaromeru-058360.md)

https://github.com/user-attachments/assets/be5945ac-daf8-4efa-aa69-8c7b71773b8e

### 46. [@meent0](https://x.com/meent0/status/2134333440031903790)

gpt-6.3 astra vs opus 5.6. same prompt, one shot: build an interactive snow globe both bui…

提示词：[反推 prompt](prompts/meent0-903790.md)

https://github.com/user-attachments/assets/96beae0a-9ce2-4e93-bee0-d4de65790c27

https://github.com/user-attachments/assets/93dcd646-0f42-4fa4-a06f-937ce3a8a1fc

### 47. [@jinhuaachen](https://x.com/jinhuaachen/status/2134440258079211754)

AI日报：Claude Opus 5.6将至！Anthropic给Claude上锁，谷歌Gemini Helium性价比大涨，GPT-Live-1.2上线 12月18日AI圈集体出…

提示词：[反推 prompt](prompts/jinhuaachen-211754.md)

https://github.com/user-attachments/assets/ea8017e1-77e9-4897-acf1-bdd6f3d3edca

### 48. [@amin_postik](https://x.com/amin_postik/status/2135153371799494815)

ok this gap is not normal ran Opus 5.6 and Opus 5.5 on the same tank prompt, one shot, no …

提示词：[反推 prompt](prompts/amin_postik-494815.md)

https://github.com/user-attachments/assets/bbf4366b-dcc2-4eee-bea6-f3f0463a6418

### 49. [@ianiketnagapure](https://x.com/ianiketnagapure/status/2133892887532429628)

OPUS 5.6 (routing) built this with one prompt in threejs no blender used. Absolutely nuts!…

提示词：[反推 prompt](prompts/ianiketnagapure-429628.md)

https://github.com/user-attachments/assets/1fa990da-d5ce-465f-9abb-ed3c79a3d785

### 50. [@ScarletKc](https://x.com/ScarletKc/status/2135175344487543136)

盯住橙色那颗球 一百万颗球从天上砸下来，变成海，变成巨浪，然后停住 这条片子是我让 Claude Opus 5.6 做的。我的要求大概就是：要疯狂，要高质量，外行也能看懂，用什么技…

提示词：[反推 prompt](prompts/scarletkc-543136.md)

https://github.com/user-attachments/assets/ac29cd30-e4ea-49f4-9b21-cda8cf2127bd

### 51. [@Henrylin0925](https://x.com/Henrylin0925/status/2133800010928288152)

Opus 5.6 灰测 全部场景由 three.js 制作 我已经完全看不出是代码了🥹 https://t.co/ILDWMiY7D5

提示词：[反推 prompt](prompts/henrylin0925-288152.md)

https://github.com/user-attachments/assets/50a3b6a8-9dde-4f87-a548-92a9ccedb592

### 52. [@yurshevv](https://x.com/yurshevv/status/2135168004014940232)

Claude Opus 5.6 just beat Opus 5.5 at a 144-piece jigsaw puzzle. mouse only. no reference …

提示词：[反推 prompt](prompts/yurshevv-940232.md)

https://github.com/user-attachments/assets/8393ba59-ec41-4264-a412-d47010937213

### 53. [@0x0SojalSec](https://x.com/0x0SojalSec/status/2135173850530996695)

This race scene generated by Opus 5.6 in Code. 😭 https://t.co/avwrAbE4vr

提示词：[反推 prompt](prompts/0x0sojalsec-996695.md)

https://github.com/user-attachments/assets/f7bf8186-d0e3-4a59-aa5d-daddbfad6f97

### 54. [@devtoolboxnews](https://x.com/devtoolboxnews/status/2135175604295082191)

GitHub made Claude Opus 5.6 and Claude Sonnet 5.6 generally available in GitHub Copilot. T…

提示词：[反推 prompt](prompts/devtoolboxnews-082191.md)

https://github.com/user-attachments/assets/eae06ffb-e94b-485d-9074-332783367fcf

### 55. [@0x_mohsin](https://x.com/0x_mohsin/status/2135102132454133924)

ANTHROPIC JUST DROPPED 2 NEW MODELS AND YOU NEED TO TRY THEM RN 😱 Claude Opus 5.6 + Claude…

提示词：[反推 prompt](prompts/0x_mohsin-133924.md)

https://github.com/user-attachments/assets/bc194c7b-966a-4826-82c6-c73ab1c3606e

### 56. [@gmi_cloud](https://x.com/gmi_cloud/status/2135174405257076875)

We rebuilt Sakura Crossing with Opus 5.6 and GPT-6.3 Astra In 3 months, models can capture…

提示词：[反推 prompt](prompts/gmi_cloud-076875.md)

https://github.com/user-attachments/assets/19bd20b1-a926-405a-86f1-82bed6f66ad2

https://github.com/user-attachments/assets/3178d826-5443-439b-880e-5497b48c6a7b

### 57. [@Tim_nlfr](https://x.com/Tim_nlfr/status/2133448505276395753)

GPT 6.3 Astra just made a full Claude Opus 5.6 release intro 🤯 21 min 43 sec. Max reasonin…

提示词：[反推 prompt](prompts/tim_nlfr-395753.md)

https://github.com/user-attachments/assets/549b8c4f-4be1-48dc-a4a7-1b379e698fd1

### 58. [@jumperz](https://x.com/jumperz/status/2135175478512152856)

opus 5.6 high since it can't generate pictures, it went full 3d instead.. honestly this is…

提示词：[反推 prompt](prompts/jumperz-152856.md)

https://github.com/user-attachments/assets/2341aefe-0900-4373-9a52-9ac434cb9d43

https://github.com/user-attachments/assets/af193dea-a594-4070-92b1-8309417a21db

### 59. [@Decoded08](https://x.com/Decoded08/status/2135175570363486651)

Opus 5.6 vs GPT 6.3 Same prompt. Same difficulty. Medium reasoning only. The difference in…

提示词：[反推 prompt](prompts/decoded08-486651.md)

https://github.com/user-attachments/assets/79ff7ff1-b0c5-4cbe-9a3e-38b5d692fa34

### 60. [@ndemoss28](https://x.com/ndemoss28/status/2132655245171757057)

Opus 5.6 launch vid generated with Astra 6.3 https://t.co/H8TxXogJQi

提示词：[反推 prompt](prompts/ndemoss28-757057.md)

https://github.com/user-attachments/assets/3a5b667b-9c8c-4bb1-8c67-b056ad2bd763

### 61. [@Phavorable](https://x.com/Phavorable/status/2133409031259926828)

Opus 5.6 lights a scene like it went to art school GPT-6.2 Astra vs Opus 5.6, same prompt …

提示词：[反推 prompt](prompts/phavorable-926828.md)

https://github.com/user-attachments/assets/c64ac7b2-178d-4d30-b261-06157f2e8bf9

### 62. [@gaoyy9](https://x.com/gaoyy9/status/2135174296112898288)

鹈鹕骑自行车测试，6.3 Astra VS Opus 5.6 https://t.co/Kix4Yq9sbh

提示词：[反推 prompt](prompts/gaoyy9-898288.md)

https://github.com/user-attachments/assets/86caf021-9f5d-48e3-a3b6-372bd6eae8af

### 63. [@solyatic](https://x.com/solyatic/status/2135173736898699738)

claude opus5.6 is genuinely INSANE!! built an entire AAA level game in one SINGLE prompt u…

提示词：[反推 prompt](prompts/solyatic-699738.md)

https://github.com/user-attachments/assets/3d57c146-33f5-4b24-a327-5d8976e8807a

### 64. [@Nixtrodamis](https://x.com/Nixtrodamis/status/2135117442544267351)

Holy smokes!!! Opus 5.6 is definitely an upgrade from 5.5! Opus 5.5 made other models look…

提示词：[反推 prompt](prompts/nixtrodamis-267351.md)

https://github.com/user-attachments/assets/f605d889-6095-483e-8c94-f16931ca7560

### 65. [@qingzhoucloud](https://x.com/qingzhoucloud/status/2134445531820879951)

让Astra 6.3 和 Opus 5.6 用 Three.js 生成的电影级 3D 场景。 两者在真实感、光照和环境细节上的差异简直离谱。 Opus 5.6 是不是都不敢发出来了…

提示词：[反推 prompt](prompts/qingzhoucloud-879951.md)

https://github.com/user-attachments/assets/9fe7920f-1d0a-4432-a2ff-90d41fc1946e

### 66. [@robertiuoras](https://x.com/robertiuoras/status/2135130686717931644)

Tested Claude Opus 5.6 on the viral 3D volleyball sim. Inspired by @leonvz's viral GPT-6.3…

提示词：[反推 prompt](prompts/robertiuoras-931644.md)

https://github.com/user-attachments/assets/e43b4409-0d02-41f3-9b4f-8ccaee3aff8b

### 67. [@0xthugger444](https://x.com/0xthugger444/status/2135174054801703079)

$70 and 5 hours vs $9 and 16 minutes. ran Opus 5.6, GPT-6.3 Astra and Fable 5.2 on the exa…

提示词：[反推 prompt](prompts/0xthugger444-703079.md)

https://github.com/user-attachments/assets/9ab8d5db-29a3-4b9b-8ff0-78a3004b45d7

### 68. [@Wangxiaoyulrwf](https://x.com/Wangxiaoyulrwf/status/2135174732492177450)

这简直太疯狂了。就在美东时间周一（12月21日）Anthropic ($ANT) 正式纳入纳斯达克 100 指数（Nasdaq-100）、市值站上 2 万亿美元关口之际，市场却上演…

提示词：[反推 prompt](prompts/wangxiaoyulrwf-177450.md)

https://github.com/user-attachments/assets/6ebf4530-c1a2-4837-899a-1c3d18c8256f

### 69. [@That1AiGuy](https://x.com/That1AiGuy/status/2135173943816327547)

Got some heat cooking up with Opus 5.6 Decided to throw a light prompt at it first and it …

提示词：[反推 prompt](prompts/that1aiguy-327547.md)

https://github.com/user-attachments/assets/38a2faf3-6c1a-4e2a-b265-894ddc4ef3cf

### 70. [@stichtechnology](https://x.com/stichtechnology/status/2133541753815027796)

Same SpongeBob. Same Blender. Two very different sponges 🧽 Top: labeled "Opus 5.6". Nearly…

提示词：[反推 prompt](prompts/stichtechnology-027796.md)

https://github.com/user-attachments/assets/2f60b8bf-8197-4323-9167-4e7f6690a006

### 71. [@DegenOfWar](https://x.com/DegenOfWar/status/2135138928542015969)

I Gave the new opus 5.6 only 1 single prompt to test its one shot capabilities, I told it …

提示词：[反推 prompt](prompts/degenofwar-015969.md)

https://github.com/user-attachments/assets/d7dbb7a2-be60-4e2e-a692-8fedfe2f8ef7

### 72. [@MacroMatrix1](https://x.com/MacroMatrix1/status/2135177442700804461)

Anthropic just released Claude Opus 5.6 model and it is insane. https://t.co/6tULAQTE07

提示词：[反推 prompt](prompts/macromatrix1-804461.md)

https://github.com/user-attachments/assets/b6d1547a-545d-4ffc-bcaf-6473900095f0

### 73. [@minheo93698092](https://x.com/minheo93698092/status/2135176605534450116)

클로드 Opus-5.6 압도적인 성능의 모델 출시. 이전 모델과 직접 비교했습니다. 성능은 미쳤습니다.다만 안되는 일도 있습니다. 같은 퍼즐을 같은 시간 안에 맞…

提示词：[反推 prompt](prompts/minheo93698092-450116.md)

https://github.com/user-attachments/assets/b3b79a4e-5a96-432c-be3b-c4ef452eb5e7

### 74. [@my189](https://x.com/my189/status/2135174907202089001)

Claude 5.6 刚发完，我看了眼数据直接人麻了。 Anthropic 这次不是在卷跑分，是在掀桌子： 加量不加价，成本直接腰斩再腰斩 Opus 5.6 维持 $4/$20，S…

提示词：[反推 prompt](prompts/my189-089001.md)

https://github.com/user-attachments/assets/e3796c0b-32ed-465e-9580-faedc4777f16

### 75. [@ruutaq](https://x.com/ruutaq/status/2135176924838477846)

Opus5.6 一回ポン出しでテスト、作ったモデルで、blenderで動画を作成しての結果（研究） https://t.co/zdm1k26viY

提示词：[反推 prompt](prompts/ruutaq-477846.md)

https://github.com/user-attachments/assets/240fca7f-14da-48e3-b9c3-f84796f6cf89

### 76. [@Nexuessy](https://x.com/Nexuessy/status/2135175117873594591)

🚨 同样拿 Three.js 纯代码搓“北极狼追逐”，GPT-6.3 Astra 和 Claude Opus 5.6 的思路差太远了！！！ 上面是 GPT-6.3 Astra，跑了…

提示词：[反推 prompt](prompts/nexuessy-594591.md)

https://github.com/user-attachments/assets/967ac4af-9349-4dda-9ea3-ad8bac0a397a

### 77. [@photonstorm](https://x.com/photonstorm/status/2135175339370254455)

Gave Opus 5.6 my Pong test. One prompt, zero creative direction, 25mins to build 👇 https:/…

提示词：[反推 prompt](prompts/photonstorm-254455.md)

https://github.com/user-attachments/assets/5ce1411b-7c5f-44f0-9853-4e2a0f878ebf

### 78. [@matthewabides](https://x.com/matthewabides/status/2135179211610390818)

opus 5.6 completely mogs this and you don't have to fill out a form to use it good luck se…

提示词：[反推 prompt](prompts/matthewabides-390818.md)

视频：原帖没有可下载的视频。

### 79. [@manuco22](https://x.com/manuco22/status/2135176126343635276)

🤖📺 ¡Último recorrido por el timeline antes de irnos a dormir! Junté algunas publicaciones …

提示词：[反推 prompt](prompts/manuco22-635276.md)

https://github.com/user-attachments/assets/901f8216-a334-4566-b1a9-e53c6a5673d9

### 80. [@morbianai](https://x.com/morbianai/status/2135176901564170737)

New Claude Opus 5.6 vs Tom Holland &amp; Zendaya Imagine asking AI what was going through …

提示词：[反推 prompt](prompts/morbianai-170737.md)

https://github.com/user-attachments/assets/e378293f-a6ef-4160-8657-d40224c2a372

### 81. [@lycpush](https://x.com/lycpush/status/2135175817311453418)

opus5.6 一句话生成的鹈鹕测试 史诗级加强 所以我们还要不要一起继续抵制claude #Claude #蓝V互关互粉 https://t.co/no3SWYBJPz

提示词：[反推 prompt](prompts/lycpush-453418.md)

https://github.com/user-attachments/assets/7aec1cc6-640b-4e36-b6e9-5d969db5b626

### 82. [@imalankai](https://x.com/imalankai/status/2132793582721601942)

你们都晒GPT-6.3 Astra和Opus 5.6做的视频，我晒我用 Gemini+Blender做的视频。 网页版更炫酷，可惜没办法传上来，只能录制后传上来，第二个视频就是的。…

提示词：[反推 prompt](prompts/imalankai-601942.md)

https://github.com/user-attachments/assets/42b48609-5c6a-437e-9416-5ca64566316c

https://github.com/user-attachments/assets/3dde3590-2981-48f3-8ae7-67635e0085cc

### 83. [@wonggangberich](https://x.com/wonggangberich/status/2135176367121842451)

简直不可思议! Opus 5.6 正在扼杀整个游戏行业。 它构建的 3D 演示效果是我目前见到的能力最强，完整度和深度最高的。 留给游戏开发者的时间真的不多了。 https://t…

提示词：[反推 prompt](prompts/wonggangberich-842451.md)

https://github.com/user-attachments/assets/77537f59-b364-413f-9609-81f88f457bea

### 84. [@ZazaGDev](https://x.com/ZazaGDev/status/2135176275681542353)

Claude Opus 5.6 VS Gemini 4 Neon Not even a competition at this point Opus 5.6, 20.8M toke…

提示词：[反推 prompt](prompts/zazagdev-542353.md)

https://github.com/user-attachments/assets/0a450bcb-29e7-4367-8b31-90722e4aec11

### 85. [@futatabi_rojode](https://x.com/futatabi_rojode/status/2135174945986740732)

うわぁぁぁぁ！！！！！Claude Opus5.6で 3D Builds使って、あっという間に名古屋城できた！！！ヤバすぎん？？？？ https://t.co/lY6S0MMTbB…

提示词：[反推 prompt](prompts/futatabi_rojode-740732.md)

https://github.com/user-attachments/assets/1e76c62a-a042-4a78-be1a-7afadf44d7c5

https://github.com/user-attachments/assets/982973d7-85df-47e1-bc4d-d6b72944917d

### 86. [@Trorram](https://x.com/Trorram/status/2135155568536867047)

A Anthropic anunciou hoje (21/12/2026) o Claude Opus 5.6 e o Claude Sonnet 5.6, com foco e…

提示词：[反推 prompt](prompts/trorram-867047.md)

https://github.com/user-attachments/assets/5dd5bd84-3375-4b9d-b94c-2c3b3a706917

### 87. [@Creator_Toolbox](https://x.com/Creator_Toolbox/status/2135177617888436547)

GitHub Copilot now supports Claude Opus 5.6 and Claude Sonnet 5.6 for everyone. Both model…

提示词：[反推 prompt](prompts/creator_toolbox-436547.md)

https://github.com/user-attachments/assets/3bc34b16-a856-46ef-b428-b0d12b6d7530


## How prompts are handled

1. Prefer the prompt text the creator published in the post, a reply, a long note, or a linked thread.
2. Reproduce it verbatim and link the source.
3. When the creator did not publish the prompt, infer one from the video frames and label it 反推 prompt, so it is never presented as the creator's original text.
4. The same rule applies to every case, including the hourly additions after the first 100: when no creator-published prompt exists, the case gets a prompt inferred from the video frames, labeled 反推 prompt.

## Contribute

Open a PR with:

- original X post URL
- one-line description
- the published prompt + source link, or an inferred prompt labeled 反推 prompt

## License

MIT. Original videos and prompts remain with their creators.
