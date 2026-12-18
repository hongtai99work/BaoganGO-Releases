# 爆肝GO V12.4 ｜ 一鍵健檢

**更新日期 2026-12-19（台灣） ｜ 對應台服 POE2 1.0.0c**

[下載最新正式版](https://github.com/hongtai99work/BaoganGO-Releases/releases/latest) · [台服版本公告](https://poe2db.tw/tw/Version_1.0.0C)

Windows 64 位元非官方桌面攻略。更新免登入 GitHub，免安裝 GitHub CLI。首次安裝選 Setup.exe，免安裝版請完整解壓 Local.zip 後執行 BaoganGO.exe。需要 .NET Framework 4.8 和 [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。

## Steam 登入

網站連動視窗可按「台服 Steam 登入」，請核對官方網域，親自完成 Steam 驗證。回到台服後開啟市集。PoE2DB 與 poe.ninja 如需授權，請分別從各站登入，依原站提示選擇 Steam。台服與國際服的角色及登入狀態可能不同。程式不代填密碼，不讀取登入欄位。

## 一鍵市集搜尋與自動比價

按「一鍵健檢」後選擇「帶入市集搜尋」。在原站自行登入並核對聯盟及篩選條件。網址帶入仍待台服登入驗收，未套用可複製條件。只讀取畫面可辨識的掛單。每混沌石的秒傷與生存相對改善率相加，列出最多三個合格單件替代選項，整套另依低預算採購順序。換裝後重新同步再看下一件。

## 自動選技與智慧找裝

首頁按一鍵健檢，自動比較已啟用連線的 PoB 單技能傷害，搭配一組有正觸發率的額外輸出。召喚物以單位數值比較。展開找裝查看逐件卸下的缺口及預算，依條件自行在市集搜尋。取得有效掛單後才會依試穿結果出價。詳見手冊第 15 頁。

## 首頁一鍵健檢

選擇流派後按「一鍵健檢」。沒有角色時請先在 PoE2DB 選角。同步後沿用目前快照，開啟天梯玩家及市集搜尋結果可自動重算。天賦與技能依攻略推薦，天梯比對已保存的同職共同技能樣本。請在終局採購設定預算並確認聯盟。PoB 最多比較 1,200 組，限已載入的有效掛單，未涵蓋全市場。面板結果仍須實戰驗收。詳見手冊第 15 頁。

## 首頁三個連動入口

- **PoE2DB 角色**　請自行在原站登入、選擇角色並打開有 PoB 匯出碼的頁面。確認裝備後，按「記住目前角色與檔案連動」保存快照。
- **天梯流派**　讀取目前已載入的前 40 筆玩家連結，點進單一角色後讀取可見的 PoB 匯出碼。最近 12 份樣本可在連動紀錄查看。女術者 1.0 支援既有的流派試算。
- **台服市集**　登入並搜尋裝備後，從已顯示的結果辨識基底、詞綴和價格，依聯盟保存 24 小時。價格為掛單參考，非成交價。無法確認的項目會略過。實際帳號、驗證流程與網站改版可能影響匯入，必要時可貼上搜尋結果。

WebView2 站點使用獨立設定檔。請確認網址並自行完成登入或真人驗證。可取消「自動匯入」。不要提供密碼、驗證碼或 Cookie。程式不下單、不密語、不代為操作帳號。共用電腦請從原站登出。

## 升級與儲存

從 12.3 保持自動更新並重開即可，沿用原本的桌面資料。安裝版資料位於 %LOCALAPPDATA%\BaoganGO\profile115。11.9 舊瀏覽器資料需要原瀏覽器一次性交接。詳見手冊第 11 至 15 頁。

桌面程式與安裝檔使用 Authenticode 自簽憑證，Windows 不預設信任。請核對發行憑證指紋 843376E22467DF176F9599450A7AE456E3320C0A 及檔案 SHA-256，勿停用防毒或安裝信任根。更新清單與校驗碼使用 RSA-3072、SHA-256 簽章。

## 來源與限制

遊戲由 Grinding Gear Games 開發。資料來源包括 [PoE2DB](https://poe2db.tw/tw/account)、[台服天梯](https://pathofexile2.tw/ladder/)、[台服市集](https://pathofexile.tw/trade2)、[poe.ninja 國際榜](https://poe.ninja/poe2/builds/conquerorsofwraeclast) 與玩家公開配置。傷害與生存使用 [Path of Building Community PoE2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2/releases/tag/v0.26.0) 試算。內建資料基準為 1.0.0，未逐項重算 1.0.0c 修補。作者與出處見首頁及手冊。WebView2 元件與授權由 Microsoft 提供。

此公開庫僅提供發行成品與說明，開發庫保持私人。
