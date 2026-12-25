# 尾牙抽獎機｜手機打開就能用的抽獎機，貼上名單就能抽

> A 3D lucky-draw machine for year-end parties, on phone or projector. Paste a list of names, add prizes, and draw. Winners are picked first with crypto.getRandomValues (no modulo bias); the balls are real Rapier physics. Traditional Chinese UI, everything stays on your device. Made by Claude Opus 5.6.

尾牙、社區活動都能用的抽獎機。名單直接貼上，獎項自己加，球會真的在機器裡被風吹得亂滾，最後滾出一顆、打開，名字放到最大。中獎人是先用加密等級的亂數公平選好的，不是看哪顆球剛好掉下來。

**直接用（手機、電腦都可以，不用下載、不用註冊）：https://emilyduet.github.io/party-lucky-draw/**

影片：https://youtu.be/8T8Johy1hc4

![名字放到最大，最後一排也看得到](media/win.jpg)

## 怎麼用

1. 按「名單」，把名字貼進去：一行一個，用逗號、頓號隔開，或從 Excel 整欄複製都可以。名字重複會問你「都算」還是「只算一次」。
2. 按「獎項」，改獎名和名額，從小獎排到大獎。
3. 按「抽一位」，或「一次抽完」。人不在就按「人不在，重抽」，按錯可以「復原上一個」。
4. 抽完到「結果」，複製貼到群組，或下載 CSV 用 Excel 打開。
5. 接投影機：電腦瀏覽器打開網址，按 F11 全螢幕。名單只存在這台裝置，換一台要重貼。

| 球被風吹得亂滾，是真的物理 | 手機直式 |
|---|---|
| ![球被風吹得亂滾，是真的物理](media/mix.jpg) | ![手機直式](media/phone.jpg) |

## 我們的實測

- Claude Opus 5.6 做這一個花了 39 分 05 秒，輸出 168,018 個 token，網頁程式 496 行。
- 公平抽連抽 10 萬次，7 人、30 人、300 人、500 人都測，卡方檢定看不出偏心；一次抽 10 個，抽 2 萬輪，0 次重複。
- 純物理模式（哪顆球先掉出來就是誰）30 顆球抽 6,000 次：最少的中 175 次、最多的中 234 次，公平應該 200 次，看不出偏心。
- 球要攪幾秒才公平？30 顆、每種抽 1,200 次：完全不攪，1 號球每次都中；攪 0.5 秒，最常中的球是平均的 5.2 倍；攪 1 秒是 2.8 倍；攪 3 秒看不出偏心（再抽 6,000 次確認，最常中的 227 次，公平應該 200 次）；只攪 2 秒還是偏的（295 次）。
- 手機和電腦都真的操作過一遍：貼名單、重複名字、抽獎、重抽、復原、一次抽完、下載 CSV、關掉再開，結果都還在。
- 還沒測過：真的投影機、用 Excel 實際打開 CSV。
- 用電腦模擬的手機觸控（390x844）和滑鼠（1280x720）玩過，沒有在每一種實體手機上測過，有問題歡迎開 issue。

## 踩到的坑

- **不攪就開門，1 號球中了 200 次**：純物理模式一開始沒有先攪，永遠是最底下那顆先掉。改成攪 5 秒才開門。
- **中獎球 10 秒才掉得下來**：72 顆球擠在一起。讓中獎球變重 8 倍、不吃風，最慢 1.9 秒就掉下來。
- **手機上獎名被切掉**：「現金 1 萬元」只看得到「現金 1」。改成照紙的寬度算字的大小。

## 自己改

1. 按右上角 Code → Download ZIP，解壓縮。
2. 在資料夾裡開一個本機網站（直接點兩下 index.html 不行，瀏覽器會擋）：有 Python 就執行 `python -m http.server 8000`，再打開 http://localhost:8000 。
3. 把 `prompt.txt` 和 `KIT.md` 貼給 Claude Code，說你想改什麼。

網址加 `?demo=1` 會自動示範，加 `?perf=1` 會顯示 fps 和物理花的時間。

## 裡面有什麼

- `index.html`：整個網頁
- `vendor/kit.js`：我們寫的小工具，把畫面、物理、聲音接起來（用法看 `KIT.md`）
- `prompt.txt`：給 Claude 的題目原文
- `design-notes.md`：Claude 做完自己寫的筆記
- `vendor/rapier`、`vendor/tone`、`vendor/three`：原專案的檔案和授權

## 授權

我們寫的部分採 [CC BY-NC 4.0](LICENSE)：歡迎玩、改、分享，請標示 EmilyDuet 並附上這個專案的連結，不可以商業使用。

[Rapier](https://github.com/dimforge/rapier.js)（Apache-2.0）、[Tone.js](https://github.com/Tonejs/Tone.js)（MIT）、[three.js](https://github.com/mrdoob/three.js)（MIT）照原專案的授權。這是個人研究作品，跟這三個專案沒有合作關係。

製作：[EmilyDuet](https://www.youtube.com/channel/UC3T-DiCgDp4_JdcTGE6ZIFQ)
