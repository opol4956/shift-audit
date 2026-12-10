排班驗算大師 V3.0｜部署教學
1. 解壓縮 ZIP，保留 index.html、manifest.webmanifest、sw.js、兩張 PNG 在同一資料夾。
2. 使用自己的 GitHub 帳號，建立公開 repository（例如 shift-audit），不要上傳任何員工資料或備份 JSON。
3. Add file → Upload files，將上述五個檔案放在 repository 根目錄，Commit changes。
4. Settings → Pages → Deploy from a branch → main / (root) → Save。等待部署完成，使用 Pages 顯示的 HTTPS 網址。
5. iPhone/iPad 用 Safari 開啟網址，分享 → 加入主畫面 → 若有「打開為網頁 App」則開啟 → 加入。
6. 從主畫面開啟，等離線快取就緒，再開飛航模式並關閉 Wi-Fi，重新開啟測試。首次安裝需網路。
7. 裝置端自動儲存，另可按完整備份下載 JSON；還原備份可移轉裝置。V2.2 的出勤 JSON 可用進階匯入；舊員工設定需另行輸入或匯入 CSV。
8. 本機資料不是加密保險箱，清除網站資料、移除 App 或系統回收儲存可能遺失資料；定期備份。不同裝置不自動同步。
9. 更新時先備份，替換網站檔案並更新 sw.js 的 CACHE 版本，關閉所有 App 視窗再開啟。
限制：保留 V2.2 初篩邏輯，不是合法證明；原生 XLSX 未支援；未實機驗證 iOS、列印及完整瀏覽器流程。候選還原後需重新產生月曆。公開網站只放程式，不放真實資料。
V4.0 更新：國假營業、三組候選、點格修改、鎖定、另存與重排。先在舊版完整備份，再覆蓋同一 repository 的六個檔案。保留原 localStorage key，支援 V3 備份；舊候選可匯出但須重新生成才能編輯。候選為啟發式，非最佳解或合法證明。國假出勤工資僅估算，須核對資格、調移與原約定工時。手機及離線更新仍須實測。
