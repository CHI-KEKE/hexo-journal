---
title: BBPOS
date: 2026-11-17 15:50:34
categories: career
top_img: https://pub-d7e550ef212547d888a6e01348459946.r2.dev/journal/career/landingv2.png
cover : https://pub-d7e550ef212547d888a6e01348459946.r2.dev/journal/career/landingv2.png
tags:
toc:
toc_number:
comments :
---

{% tabs BBPOS %}

<!-- tab BBPOS 是什麼公司 -->



![](https://pub-d7e550ef212547d888a6e01348459946.r2.dev/journal/career/BBPOS/BBPOS.png)


走進餐廳或商店，結帳時只要將手機靠近刷卡機，幾秒後便能完成付款。這個看似平常的動作，背後其實連著終端設備、支付標準、銀行系統與資安規範。BBPOS 的工作，正是打造其中最靠近商家與消費者的那一環。

BBPOS 成立於 2008 年，總部位於香港，主要開發電子支付終端設備與相關支付技術。2022 年 3 月，Stripe 收購 BBPOS，並將其納入 Stripe Terminal 業務。這項整合讓 BBPOS 的硬體能力，與 Stripe 原有的線上支付基礎設施逐漸接在一起。

BBPOS 的產品讓實體商店接受信用卡、感應式付款與行動支付。餐廳店員拿著刷卡機讓顧客感應 Apple Pay，便是這類設備最容易理解的使用場景。

## BBPOS 涉及的技術領域

| 技術領域 | 主要內容 |
|:---|:---|
| Payment Terminal | 刷卡機、感應式支付終端等收款設備 |
| EMV 與 NFC | 晶片卡與非接觸式付款技術 |
| Embedded Systems | 支付設備的韌體、作業系統與硬體整合 |
| Payment SDK 與 API | 讓 POS 系統、手機應用程式與支付設備互相溝通 |
| Payment Security | 支付資料加密、裝置安全與 PCI 相關規範 |

從這些領域可以看出，BBPOS 並不只是在製造一台刷卡機。它處理的是硬體、韌體、軟體、支付標準與安全規範交會的問題。



<!-- endtab -->

<!-- tab 一般的 POS Terminal -->



![](https://pub-d7e550ef212547d888a6e01348459946.r2.dev/journal/career/BBPOS/coffee-shop.png)


理解 BBPOS 之前，可以先回到實體商店最基本的收款情境。假設一間咖啡店賣出一杯 NT$150 的拿鐵，顧客希望使用 Apple Pay 結帳。桌面上看似只有一台刷卡機，實際上至少需要四個部分合作

## 商家需要準備什麼

| 項目 | 用途 |
|:---|:---|
| POS 收銀系統 | 點餐、計算金額與管理訂單 |
| POS Terminal | 接受信用卡或 Apple Pay 感應付款 |
| 收單銀行或支付服務商 | 處理刷卡交易、結算與撥款 |
| 網路連線 | 讓終端機與支付服務保持連線 |


`POS System` 指的是整套收銀系統，可能包含螢幕、點餐、庫存與發票功能。`POS Terminal` 或 `Payment Terminal` 則是負責讀取信用卡或行動裝置，並執行支付交易的終端設備。

兩者可以整合在一起，也可以各自獨立。小商店即使沒有完整的收銀系統，也能向銀行申請獨立刷卡機，直接在機器上輸入交易金額。


## 一杯拿鐵如何完成付款

1. **店員建立訂單**：店員在 POS 收銀系統輸入一杯拿鐵，系統算出應收金額為 NT$150。
2. **終端機取得金額**：整合式 POS 會自動把 NT$150 傳給刷卡終端機。若兩套設備沒有整合，店員便需要在刷卡機上手動輸入金額。
3. **顧客感應 Apple Pay**：刷卡終端機透過 NFC 與手機通訊，交換 EMV 交易所需的資料。
4. **支付網路進行授權**：交易經由收單機構與卡組織送往發卡銀行，由發卡銀行判斷是否核准。
5. **系統更新交易結果**：授權成功後，刷卡終端機顯示成功；整合式 POS 也會收到結果並更新訂單狀態。
6. **商家收到款項**：收單服務依清算、結算與撥款週期，將款項匯入商家帳戶。

短短幾秒的感應付款，其實是一段跨越設備、網路與金融機構的接力。POS Terminal 就站在這段接力的最前線

<!-- endtab -->

<!-- tab BBPOS mPOS -->


傳統刷卡機通常固定放在櫃台，BBPOS 表示，太麻煩了還要買一台收銀機，所以他們開發了 mPOS ，mPOS 把收款能力帶到手機或平板上，店員可以在手機應用程式輸入 150 元，再透過藍牙控制小型讀卡機，讓顧客感應信用卡或行動支付


## 傳統終端機與 mPOS 的交易方式

| 比較項目 | 傳統 POS Terminal | mPOS |
|:---|:---|:---|
| 輸入金額 | 收銀系統或刷卡機 | 手機應用程式 |
| 讀取付款資訊 | POS Terminal | mPOS 讀卡機 |
| 傳送交易 | 終端機或整合系統 | 通常由手機應用程式配合讀卡機 |
| 顧客付款體驗 | 感應信用卡或行動支付 | 感應信用卡或行動支付 |
| 收款服務 | 收單銀行或支付服務商 | 支援 mPOS 的支付服務商 |

傳統 POS Terminal 並不一定要搭配昂貴的整套收銀系統，小商店可以向銀行申請一台獨立刷卡機，由店員直接輸入 NT$150，再讓顧客感應付款

mPOS 真正有吸引力的地方，在於設備輕巧、部署容易、能與手機應用程式整合，也更適合行動收款。商家可以沿用既有的手機或平板，搭配一台小型讀卡機，便能接受信用卡與 Apple Pay，減少部分傳統收銀設備的前期成本


如果是一台平板加上 mPOS 這會帶來什麼改變?

| 比較項目 | 傳統 POS 收銀機 | 平板加 mPOS |
|:---|:---|:---|
| 初期硬體成本 | 通常較高 | 通常較低 |
| 攜帶便利性 | 較差 | 較好 |
| 安裝部署 | 可能需要專人設定 | 通常較簡單 |
| 軟體更新 | 依廠商系統而定 | 應用程式更新通常較方便 |
| 功能擴充 | 可能受廠商限制 | 可透過應用程式或 API 擴充 |
| 硬體維修 | 可能依賴原廠 | 平板通常較容易替換 |
| 周邊整合 | 通常較成熟 | 需要確認相容性 |
| 長時間營運 | 通常較穩定 | 需要考慮電池與連線問題 |


## 傳統 POS 仍有自己的位置

我們知道，沒有覺得好或絕對壞的方案，雖然設備變輕，這不代表所有櫃台都適合改用平板，像是全聯、超市或大型餐廳每天需要長時間連續運作，還要快速掃描條碼、列印發票、操作錢櫃並處理大量訂單，或許專用 POS 硬體在耐用性、周邊設備整合與現場維護方面，通常還是比較有優勢

傳統 POS 也可以使用有線網路，降低對 Wi-Fi、藍牙與電池的依賴。mPOS 與傳統 POS 並不是單純的新舊替代關係，而是針對不同營業規模與收款場景，各自發展出的工具


![](https://pub-d7e550ef212547d888a6e01348459946.r2.dev/journal/career/BBPOS/pos.png)


<!-- endtab -->

<!-- tab QR Code 支付 -->


另外一種付款方式也很值得注意，是台灣消費者已經很熟悉手機付款，就是那個夜市攤商可以擺出 LINE Pay、街口支付或 TWQR 的 QR Code，由消費者拿出手機掃碼，連小型讀卡機都不需要!

![](https://pub-d7e550ef212547d888a6e01348459946.r2.dev/journal/career/BBPOS/qrcode-pay.png)


## QR Code 與 NFC 的差異

| 比較面向 | QR Code 支付 | NFC 感應支付 |
|:---|:---|:---|
| 商家設備 | 可使用印刷或螢幕顯示的 QR Code | 需要支援感應付款的終端設備 |
| 消費者操作 | 通常需要開啟應用程式並掃碼 | 將卡片或手機靠近終端機 |
| 支付服務相容性 | 不同服務的 QR Code 未必互通 | 以 EMV 等標準化技術為基礎 |
| 適合情境 | 小額收款、攤商與低設備成本場景 | 重視速度、國際卡片與一致體驗的場景 |


QR Code 支付的門檻低，但通常需要消費者主動操作增加了一些消費者本身的門檻，而且不同支付服務未必互通，商家可能需要同時支援 LINE Pay、街口支付與 TWQR，才能涵蓋不同使用者


信用卡感應付款則有 EMV 等標準化技術作為基礎。只要商家的收單服務與終端設備支援相關卡組織，便能接受不同發卡銀行提供的信用卡


## 從夜市裡看見 mPOS 的價值

想像一位日本觀光客來台灣逛夜市。他可能沒有台灣版 LINE Pay 或街口支付帳戶，也沒有台灣的銀行帳戶，但手上有一張 Visa 或 Mastercard 信用卡。

只要商家使用支援相關卡組織與跨境交易的 mPOS，就有機會直接接受這張信用卡，對觀光區、夜市、老街與特色小店而言，支付方式不只是結帳工具，也可能決定一筆交易能不能發生。

從這個角度來看，BBPOS 值得研究的競爭力，是它如何協助不同規模的商家，用較低的設備成本與較簡單的部署方式，接入全球標準化的信用卡支付網路。對外國觀光客較多的商圈而言，接受國際信用卡可能是一項值得優先投資的基礎服務


<!-- endtab -->

<!-- tab 職缺 Developer Productivity Engineer -->



![](https://pub-d7e550ef212547d888a6e01348459946.r2.dev/journal/career/BBPOS/developer-productivity-engineer.png)



職缺連結：[LinkedIn 職缺頁面](https://www.linkedin.com/jobs/view/4408239070/)



支付終端設備同時牽涉韌體、Android、後端服務與 Payment SDK。當產品橫跨這麼多技術層次，工程師能不能順利取得程式碼、建立環境、執行測試與發布版本，就會直接影響整個團隊的速度，Developer Productivity Engineer 關注的，正是這些看不見卻每天都在發生的工程成本


`Developer Infrastructure` 著重支撐開發流程的底層平台，`Developer Productivity` 更直接關注工程師如何開發、測試與交付軟體


## 為什麼需要這個角色

假設 BBPOS 有 100 位工程師，分別負責 Firmware、Android、Backend 與 Payment SDK。他們每天可能需要完成下列工作

- 從 Git 取得程式碼
- 在本機建立開發環境
- 編譯程式並執行單元測試
- 建立 Pull Request 並接受 Code Review
- 透過 CI/CD 發布新版本
- 追蹤建置失敗、測試不穩定與環境設定問題



如果每位工程師每天因編譯緩慢、CI 排隊或環境設定問題而多花 30 分鐘，100 人一天便會損失 50 個工程小時。Developer Productivity Engineer 的任務，就是透過工具、平台與流程改善，逐步取回這些時間


上述人數與時間是用來理解角色價值的假設情境，不代表 BBPOS 的實際團隊規模或內部數據


## 相關能力可以分成五個領域


#### CI/CD 與 Git 工作流程

相關技術包括 Jenkins、GitHub Actions、GitLab CI、Webhook、Pipeline 與 Artifact 管理。例如改善 Pull Request 建立後的自動測試、建置及部署流程


#### Linux、Docker 與 Kubernetes

相關能力包括容器化、Kubernetes Workload、CPU、Memory、網路、儲存與權限管理。例如讓 CI Job 在 Kubernetes 中動態建立 Runner，工作完成後再自動釋放資源

#### 程式開發與自動化

相關技術包括 Python、Go、Shell Script、REST API 與並行處理。例如開發 CLI 工具，讓工程師用一個指令建立測試環境

#### Observability 與效能分析

相關技術包括 Grafana、Prometheus、Loki、Metrics 與 Tracing。例如追查某個專案的 CI Pipeline 為何從 5 分鐘增加到 20 分鐘

#### Build System 與測試架構

相關主題包括 Build Cache、Incremental Build、Parallel Testing、Test Flakiness 與 Artifact Registry。例如只重新編譯受到程式碼異動影響的模組，縮短等待時間。

職缺內容明確提到開發工具、建置、CI/CD 與測試自動化。Linux、Docker、Kubernetes、Terraform、Python、Shell、Grafana、Prometheus 與 Loki，則是從這類工作延伸出的能力方向，不代表每一項都是該職缺明列的必要條件。

### 一次 Pull Request 背後的系統

假設 BBPOS 工程師每次提交 Pull Request，都要等待 30 分鐘才能取得測試結果。改善流程時，可能需要設計下列系統：

1. 工程師在 GitHub 或 GitLab 建立 Pull Request。
2. Webhook 通知 CI Orchestrator。
3. 系統判斷程式碼異動範圍，安排需要執行的測試。
4. Build Runner A 編譯 Firmware。
5. Build Runner B 執行自動化測試。
6. 系統整合測試結果並回寫 Pull Request。
7. 工程師取得建置結果與清楚的錯誤資訊。

這套流程還能繼續加入不同的改善手段：

- 使用 Build Cache，減少重複編譯。
- 使用 Parallel Testing，平行執行測試。
- 使用動態 Runner，自動調整 CI 運算資源。
- 建立 Grafana Dashboard，追蹤各專案的建置時間。
- 導入 AI Code Review，協助工程師提早發現問題。

這些工作與目前參與的 AI Code Review Service 有相近之處。兩者都不是直接替終端使用者開發功能，而是在改善工程師取得回饋的速度與品質。

## 能力準備順序

如果往 Developer Productivity 方向發展，需要補強這些能力

1. **Linux 與 Shell**：熟悉 Process、File System、Permission、Networking、Systemd 與故障排查
2. **Python 或 Go**：至少熟練一種能開發 CLI、API 與自動化工具的語言
3. **CI/CD 原理**：理解 Runner 如何排程、Job 如何隔離、Cache 如何運作，以及 Artifact 如何保存
4. **Kubernetes 與 Terraform**：理解如何建立、部署與維護開發平台
5. **Build System**：理解 Incremental Build、Dependency Graph、Build Cache 與測試平行化


從刷卡機一路看到 Developer Productivity，可以發現 BBPOS 的技術挑戰不只存在於支付交易本身。當硬體、韌體、行動應用程式與後端服務必須一起交付時，如何讓工程團隊穩定而快速地前進，也成了產品能力的一部分


<!-- endtab -->

{% endtabs %}
