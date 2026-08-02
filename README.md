# P & 🦋 英文小教室 · 慣用語花信

一份自成一檔的互動式英文學習單,以《P & 🦋 的祕密花園 · 花草篇》為主題,
帶學生從一句路跑名言 **"butterflies in my stomach"**,走進慣用語、詞彙、語法與比喻的世界。

> 「一句好的比喻,就是把看不見的感覺,變成看得見的畫面。」

---

## 內容(花信十一篇)

| 花信 | 篇章 | 內容 |
|------|------|------|
| 迷迭香 | 楔子 | 主題導入、Scott 的名句、封面 |
| 馬鬱蘭 | 讀本 | 《The Secret Garden》Chapter 1(含 42 秒朗讀音檔、逐句 TTS) |
| 鼠尾草 | 字卡 | 單字/片語 × 語法句型 雙牌組翻卡 |
| 茉莉 | 核心慣用語 | butterflies in my stomach 的意思、搭配、近義表達 |
| 薄荷 | 情境 | 那個四公里的時刻 |
| 薰衣草 | 詞彙花園 | butterflies / fluttering / crazed 三張標本卡 |
| 玫瑰 | 比喻的力量 | 從優雅的蝶到發狂的蜂 · 情緒張力視覺化 |
| 百里香 | 互動練習 | 配對、選擇、填空(即時計分、成績存本機) |
| 月桂 | 換你說說看 | 造句練習、朗讀、收藏 |
| 洋甘菊 | 花園巡禮 | 全書投影片畫廊(點按放大) |
| 檸檬香蜂草 | 尾聲 Podcast | 《把回憶種進花園》22 分鐘 podcast |

## 功能

- 單檔 `index.html`,無外部程式相依
- 全站英文語音朗讀(Web Speech API)
- 20+ 張投影片可點按放大、切換原尺寸
- 翻面字卡、互動練習,進度以 localStorage 保存
- 頁首/頁尾 YouTube 影片、頁首花蝶相框
- 手機、平板、電腦皆可,支援鍵盤操作與 reduced-motion

---

## 檔案

```
index.html     主程式(拖拉即用)
podcast.mp3    尾聲 podcast《把回憶種進花園》
README.md      本說明
```

`index.html` 以相對路徑 `podcast.mp3` 引用音檔,兩檔須放在**同一層**。

## 部署到 GitHub Pages

1. 建立 **Public** repository,名稱用英文(例:`butterfly-garden`)。
2. **Add file → Upload files**,把 `index.html` 與 `podcast.mp3` 一起拖入根目錄(勿包進子資料夾),Commit。
3. **Settings → Pages → Source** 選 **Deploy from a branch**,Branch 選 **main**、資料夾 **/(root)**,Save。
4. 約 1–2 分鐘後開啟:`https://<帳號>.github.io/butterfly-garden/`

> 更新內容:重新 Upload 覆蓋同名檔 → Commit,1–2 分鐘生效(看不到變化按 Ctrl+F5 清快取)。

也可直接拖上 **Netlify**,或接 **Cloudflare Pages / Vercel** 做 push 自動部署。

## 備註

- 讀本課文為《The Secret Garden》(1911,公版)的簡化教學版。
- YouTube 影片需原影片開放嵌入才能播放。
- 這份預覽在缺少並排 `podcast.mp3` 時 podcast 不會出聲;部署後兩檔同層即正常。

---

*獻給 Scott 和他親愛的家人 · FLOWERS & TIME*
