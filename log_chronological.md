
## 2026-10-24

### 12:56 [DESKTOP] 網站內容與標籤流程入庫
- 保存已確認的中英文內容與主題瀏覽分工，避免規則只留在對話。公開標籤與私人審閱分離，保留手動同步限制；不更動廣告與權限。

## 2026-12-04（週五）

### 07:48 [Mac mini] 論本多終勝中英文網站、LinkedIn 與 Facebook 文字存檔
- 為什麼：Ian 確認把已發布的「論本多終勝」存進 Ian’s Notes 公開成品庫並 push，比照太空散熱的存檔格式。
- 內容：articles/benduo-zhongsheng/ 保存中英文正文 HTML 與純文字（取自 2026-12-04 公開網站）、結構化文件（中文 DRS P030 快照、英文 P033）、Facebook P026 存檔文字、LinkedIn 線上雙語導讀、中英文圖卡、sources、publication.json 與 checksums。catalog.json、README（中文列表與 English website editions）、index.html 新增入口。
- 核對：中英文網站公開頁 curl 200，正文與 P030／P033 存檔逐段一致（只有開頭多了 Long-Term View 標籤）；LinkedIn 公開頁為雙語。Facebook 貼文永久連結沒有保存，未核對，facebook_url 記為 null。
- 沒做：沒有改 website/data 標籤資料與主題頁快照（線上主題頁目前沒有收錄本篇）；本機原有未提交的 DSX／標籤修改以 stash 暫存，commit 後還原。
