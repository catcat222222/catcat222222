把投資工作流做成會動的工具。

日常做研究、做風控，也做出版。這裡放的東西都是為了讓那些日常少一點手工：有的做成套件，有的是給人看的頁面。

目前正在找有沒有公司有工作給我做

---

### [twchips](https://github.com/catcat222222/twchips) — 台灣市場籌碼資料

這裡唯一能 `pip install` 的東西。期交所三大法人與日行情、證交所三大法人買賣超與融資融券，不用註冊不用 token，一行拿到乾淨的 DataFrame。會做它是因為這段爬蟲每個看籌碼的人大概都自己重寫過一遍。

### [台指部位盤後結算 Dashboard](https://github.com/catcat222222/my-trading-dashboard)

選擇權部位的盤後風險管線。拿收盤結算價反推 IV（Newton-Raphson，掛了二分法備援），Greeks 逐腳填回部位、翻成台幣風險，最後是到期與 T+0 的損益曲線。Black-76 評價，純前端單檔，頁面上每個上游數字都能改、整條管線即時重算。

**[線上互動頁 →](https://catcat222222.github.io/my-trading-dashboard/)**

### [B Brain](https://github.com/catcat222222/b-brain)

用 Claude 和 Obsidian 搭的投資研究系統。研究筆記彼此連結成網絡，數據每天自己更新，架構改版留版本紀錄——說人話就是一個會自己長大的第二大腦，skills 目前三十幾個。

**[介紹頁 →](https://catcat222222.github.io/b-brain/)**

### [Weekly Macro Brief](https://github.com/catcat222222/weekly-macro-brief)

七頁 A4 的財經週報。數據用 Python 抓，版面用 HTML 模板排，印出來就是 PDF。含市場整理、下週前瞻和三頁產業特稿（樣本已遮蔽機構資訊）。

**[線上閱讀 →](https://catcat222222.github.io/weekly-macro-brief/)**
