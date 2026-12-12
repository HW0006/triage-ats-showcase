# Triage — a hiring system built from the ground up / 從地基蓋起的招聘系統

**A resume-screening system I built from the ground up: it reads PDF, Word and scanned resumes, finds and ranks the right candidates with a reason for each, and checks itself for bias.**

**我從地基自己蓋的履歷篩選系統：讀得懂 PDF、Word 和掃描履歷，找出並排序合適的人選、說明每個排名的理由，還會檢查自己有沒有偏差。**

**Author:** Han Yu (Heidi) Wang · **Date:** 2026-12-07 · **License:** All rights reserved (see `LICENSE`)
Built by Heidi in partnership with Claude. This page is a summary; the code is private.
本頁是摘要，程式碼不公開。

## What it is / 這是什麼

An applicant tracking system (ATS), the software companies use to collect and screen resumes, built layer by layer by hand. It reads PDF, Word and **scanned** resumes (English and Chinese), stores them safely, searches them, ranks candidates with a reason for each rank, requires sign-in, keeps an audit trail of who saw what, and checks its own results for bias.

一個 ATS（公司收履歷、篩履歷用的系統），一層一層自己蓋：讀 PDF、Word 和**掃描**履歷（中英文）、安全保存、搜尋、排序並說明理由，要登入才能用、記錄誰看了什麼，還會檢查自己的結果有沒有偏差。

| Sign in · 登入 | Signed in as admin · 管理員畫面 |
|---|---|
| ![Sign-in page](signin.png) | ![Search, ranking with reasons, accounts and audit log](screenshot.png) |

## Watch it run / 看它實際運作

[![Triage ranking sample resumes with a reason for each rank, then searching them](images/demo.gif)](https://drive.google.com/file/d/1E5gd8b4Cdxld3B4WyxfjV3K5flN3EzHS/view)

**[▶ Watch the demo (0:31)](https://drive.google.com/file/d/1E5gd8b4Cdxld3B4WyxfjV3K5flN3EzHS/view)**: Triage ranks 9 sample resumes for a job, shows why each person got their score, and searches every resume in English and Chinese. All candidates in the demo are fictional. Recorded December 10, 2026.

**[▶ 觀看示範影片（0:31）](https://drive.google.com/file/d/1E5gd8b4Cdxld3B4WyxfjV3K5flN3EzHS/view)**：Triage 為一個職缺排序 9 份範例履歷、說明每個人的分數理由，並用中英文搜尋所有履歷。影片中的應徵者都是虛構的。2026 年 12 月 10 日錄製。

## The six layers, as a hospital / 六層，用醫院來比喻

| Layer / 層 | Picture / 畫面 |
|---|---|
| 1. Server · 伺服器 | The front desk checks your badge, sends you to a free nurse, and asks you to wait when the room is full. / 櫃台檢查識別證、帶你找有空的護理師，人太多就請你稍等。 |
| 2. Memory + concurrency · 記憶體與併發 | A sushi conveyor belt: many hands at once, and nobody waits in line. / 迴轉壽司：很多人同時拿放，不用排隊。 |
| 3. Storage · 儲存 | A chart written in pen with a checksum on every line. "Erase" really removes the line. / 用原子筆寫、每行有檢查碼的紀錄；「刪除」是真的刪掉。 |
| 4. Search · 搜尋 | The index at the back of a textbook. / 課本最後面的索引。 |
| 5. Reading files · 讀檔 | Expanding shorthand, and for scans, reading a photocopy (OCR). / 把縮寫還原；掃描檔則是「看影印本認字」（OCR）。 |
| 6. Ranking · 排序 | A triage score card that learns, plus a fairness check. / 會學習的檢傷評分表，加上公平性檢查。 |

## Results / 結果

- **Reads scans:** 5 test scans and photos (3 kinds of scanned PDF plus JPG/PNG, English and Chinese) read correctly, about 0.4 s each. / 5 份掃描檔與照片都讀對，每份約 0.4 秒。
- **Reads normal files:** word-for-word the same as a mature reference tool on every text PDF tested. / 一般 PDF 跟成熟的參考工具逐字一致。
- **Fast:** 32 people uploading at once, about 3,500 resumes per second, each saved to disk first. A search takes about 0.3 ms. / 32 人同時上傳，每秒約 3,500 份；搜尋約 0.3 毫秒。
- **Hard to break into:** tested against no sign-in, fake badges (forged cookies), password guessing (lockout), other websites acting on your behalf (CSRF), and recruiters trying admin pages. All blocked. / 沒登入、假識別證、猜密碼、別的網站冒用身分、越權操作，全部擋下。
- **Bias check:** it flagged a simulated recruiter who advanced 80% of one group but only 50% of another for identical resumes. / 抓出了對相同履歷卻差別對待的模擬招募者。
- **98 automated tests**, including thousands of deliberately damaged files and a simulated power cut at every point of a save. / 98 個自動測試。

## Safety by design / 安全設計

- Passwords are stored only as one-way fingerprints, and every action is logged without storing resume text. / 密碼只存不可逆的指紋；每個動作都有紀錄，但紀錄裡沒有履歷內容。
- Missing a requirement lowers someone's rank but never silently removes them, and every rank shows why. / 缺條件只會排後面，不會被默默刷掉；每個排名都有理由。
- No name, gender, age or photo is used for ranking, and group labels for the bias check are kept outside the system. / 排序不看姓名、性別、年齡、照片；公平性檢查用的分組資料放在系統外。
- It won't open to the internet without HTTPS. / 沒有 HTTPS 就不會對外開放。

## Limits / 限制

- OCR can misread letters, so its text is flagged for a human to check. / OCR 可能認錯字，會標示提醒。
- No two-factor sign-in or company single sign-on yet, and no independent security review yet. / 還沒有雙重驗證、公司單一登入，也還沒做外部資安審查。
- Using it with real candidates also needs legal steps it can't do itself: for example California's 2025 hiring-AI rules (bias testing, 4-year records) and New York City's yearly independent bias audit. / 真正上線還需要法律程序，例如加州 2025 年的 AI 招聘規定、紐約市的年度獨立偏差稽核。
- Speed was measured on a 2-core cloud machine; results elsewhere will differ. / 速度在 2 核心雲端機器上測量。
