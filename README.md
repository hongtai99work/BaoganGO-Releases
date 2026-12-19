# 爆肝GO V13.7 ｜ 智慧背包整理

**更新日期 2026-12-20（台灣） ｜ 對應台服 POE2 1.0.0c**

[下載最新正式版](https://github.com/hongtai99work/BaoganGO-Releases/releases/latest) · [台服版本公告](https://poe2db.tw/tw/Version_1.0.0C)

Windows 64 位元非官方桌面攻略。更新免登入 GitHub，免安裝 GitHub CLI。首次安裝選 Setup.exe，免安裝版請完整解壓 Local.zip 後執行 BaoganGO.exe。需要 .NET Framework 4.8 和 [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。

## 簡明首頁

首頁「背包整理」列出本機複製或貼上分析的裝備。依具名角色和武器組保存，不讀取實際背包。回城自動分類，門徒雙召喚以 PoB 比較最多三件稀有防具及飾品。先核對實物及行情，操作均由本人完成。驗收報告只附統計。

開啟首頁連動檢查，可匯出本次或上次驗收報告。僅在本機保存，不會自動上傳。遊戲音效及重載需自行確認。Ctrl+C 可依目前角色判斷換裝、保留、查價、回收或商店候選，不會自動出售。

展開連動檢查，重新核對路徑、紀錄、本人同步、掉落檔、音效、懸浮視窗與單鍵分析。支援台服區域生成、目前等級與死亡格式。Ctrl+C 僅比較候選，遊戲內穿戴後再同步。指定資料夾後可自動安裝雅婷、涵涵或智威語音，請到遊戲選項重載。

門徒蟲群同步後從「配點方案」選擇並記住路線。已點分支會佔用總點數。桌面版改用 Windows 選擇遊戲 logs 下的 Client.txt，選擇一次即可記住。首頁進入遊戲紀錄及篩選器確認自動找到的路徑。遊玩中依升級、換區及定期核對角色，換裝無法從紀錄直接判定。

首頁直接選取遊戲紀錄、指定篩選器資料夾。工具中心按進度分組。門徒蟲群可比較保留與重新配點，金幣為 [一般天賦重置表](https://poe2db.tw/tw/Passive_skill) 試算，未扣免費重置。

天賦圖上方顯示已點總數，展開可看路線重合與分支。門徒蟲群升級、換裝後重新同步即以 PoB 比較下一點、寶石與抗性裝。最低掛價限已匯入且通過檢查的候選，不會自動購買。

先確認章節，火冰電抗性由第一章 0% 到終局 −60%，混沌不扣。同步門徒蟲群角色後，PoB 比較狙擊手保留與可召喚數量。遊戲內需自行設定，納維拉號令不計入自動輸出。

同步角色後先看技能缺口、天賦路線與全身比對。章節未確認時可自行指定所在步驟。先選流派與等級，再按順序看任務、技能串法、天賦和換裝。第一章從獵場進弗雷索恩，清三座小祭壇，啟動大祭壇擊敗迷霧之王，右鍵使用寶石花顱骨才會取得等級 4 精魂寶石。裝備中心先比較單件，採購與製作另行展開。進階操作請按「工具中心」。白裝模型僅供比較，觸發與續航須實測。

## 首次連線

按「連接 PoE2DB」並選擇台服 Steam 授權。請保持自動匯入開啟，程式會嘗試前往流亡2角色、更新清單及同步。只有一名角色時自動使用，多名請在首頁選擇。請核對原站時間。程式不代按 Share。原站失效時可改手動讀取。

女術者請開啟完整天賦樹，用青色核對已點、紫色查看規劃、金圈定位下一點。貪婪蟲群位於[精魂寶石切割的秘巫分類](https://poe2db.tw/tw/Uncut_Spirit_Gem)，階級 4。

## 升級與儲存

從 13.6 保持自動更新並重開即可，沿用原本的桌面資料。安裝版資料位於 %LOCALAPPDATA%\BaoganGO\profile115。操作順序見隨附手冊。

桌面程式與安裝檔使用 Authenticode 自簽憑證，Windows 不預設信任。請核對發行憑證指紋 843376E22467DF176F9599450A7AE456E3320C0A 及檔案 SHA-256，勿停用防毒或安裝信任根。更新清單與校驗碼使用 RSA-3072、SHA-256 簽章。

## 來源與限制

遊戲由 Grinding Gear Games 開發。資料來源包括 [PoE2DB](https://poe2db.tw/tw/account)、[台服天梯](https://pathofexile2.tw/ladder/)、[台服市集](https://pathofexile.tw/trade2)、[poe.ninja 國際榜](https://poe.ninja/poe2/builds/conquerorsofwraeclast) 與玩家公開配置。傷害與生存使用 [Path of Building Community PoE2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2/releases/tag/v0.26.0) 試算。內建資料基準為 1.0.0，未逐項重算 1.0.0c 修補。作者與出處見首頁及手冊。WebView2 元件與授權由 Microsoft 提供。

此公開庫僅提供發行成品與說明，開發庫保持私人。
