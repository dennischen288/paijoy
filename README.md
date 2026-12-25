# 拍聚 PaiJoy

**個人專案，2026 年 11 月，和 Claude 協作完成。** 自動找出我有空、又適合新手的運動活動。

活動分散在不同網站，要一個一個看，還要自己對日曆、判斷程度合不合適。拍聚把這些事一次做完。

[English version below](#paijoy)

![示意圖：讀取活動和日曆，篩選後寄通知並更新網頁](images/overview-diagram.png)

## 功能

- 讀取兩個運動平台未來 30 天的活動
- 比對 Google 日曆、地區、運動和程度，挑出能參加的場次
- 每天早晚各寄一封通知信
- 在網頁上改看其他地區和運動
- 按一下就把活動加入 Google 日曆，時間衝突時先詢問

## 畫面

<img src="images/activity-card.png" alt="截圖：活動卡片，標示有空和加入 Google 行事曆按鈕" width="480">

<img src="images/conflict-dialog.png" alt="截圖：時間衝突時詢問要保留或取代原行程" width="420">

*截圖裡的個人行程是虛構的示意資料。*

## 我負責的部分

需求、篩選規則和試用修改由我提出，程式由 Claude 協助產生。除了網頁，也打包了 Windows 和 Android 的示意版。

## 使用工具

Claude（排程和網頁）、Google 日曆、Gmail、HTML / JavaScript

這裡放說明和截圖，沒有附程式。更多作品在[我的作品集](https://dennischen288.github.io/)。

---

# PaiJoy

**Personal project, November 2026, made with Claude.** It finds beginner-friendly sports events that fit my free time.

Events are spread across different sites, and I had to check each one against my calendar and skill level. PaiJoy does this in one go.

## What it does

- Reads the next 30 days of events from two sports platforms
- Checks Google Calendar, area, sport and level to pick events I can join
- Sends a notification email every morning and evening
- Shows other areas and sports on a web page
- Adds an event to Google Calendar in one click, and asks first when times clash

The app pictures above are real screenshots with made-up calendar entries. The first picture is a diagram.

## My part

I set the requirements and filtering rules, tested it and asked for changes. Claude helped generate the code. Besides the web page, there are demo versions for Windows and Android.

## Built with

Claude (scheduled task and web page), Google Calendar, Gmail, HTML / JavaScript

This page holds the description and screenshots only, without the code. More work is on [my portfolio](https://dennischen288.github.io/).
