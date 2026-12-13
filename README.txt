文服出遊FUN樂園 V1.0｜GitHub Pages 部署版
======================================
歷史網站初版 · 1998–2026 · 2026-12-13

【快速試用】
1. 完整解壓縮本 ZIP，保留原本的資料夾與檔名結構。
2. 使用 Chrome / Edge 開啟 index.html。若本機瀏覽器限制跨頁儲存，請以 GitHub Pages 上線後的網址為準。
3. 初版暫用瀏覽密碼：CSC83（大寫）。
4. 點擊年份膠囊、出遊卡片、夥伴姓名及統計區塊即可瀏覽。
   原始遊記及照片會在出遊頁面中彈出大型視窗。

【上傳 GitHub Pages】
1. 建立或選擇一個適合的 GitHub repository，例如 CSC83_TRAVEL（名稱自行決定）。
2. 把本 ZIP 解壓縮後的所有內容放在 repository 根目錄，不要再多包一層資料夾。
   必須保留 index.html、trip.html、member.html、admin.html、style.css、script.js、config.js、
   travelData.js、memberData.js、assets/、articles/、photos/ 和 .nojekyll。
3. 在 GitHub repository 的 Settings > Pages 選擇 Deploy from a branch，main，/(root)，儲存。
4. 從 Pages 設定顯示的網站網址進入，確認首頁、圖片、文章、獨立出遊與個人頁面。
   由於照片檔案數較多，若以 GitHub 網頁上傳，需分批且保留資料夾層級；也可用 GitHub Desktop 上傳整個資料夾。
   ZIP 本身不是可直接上傳後即自動解壓的 GitHub Pages 網站，務必先解壓縮。

【暫用密碼與隱私】
config.js 中的 viewPassword: 'CSC83' 是本次自行設定的試用密碼。
可用文字編輯器修改，不要使用真正的個人帳號密碼。登入狀態預設保留12小時，支援登出；
實際跨頁登入以正式 HTTP(S) 網址為準。
重要：GitHub Pages 是靜態公開網站。前端密碼只是簡易遮蔽，任何人仍可能直接讀取圖片、JS、文章等檔案。
請在公開上傳前確認所有照片（尤其未成年人）及原文內容適合公開，若需真正私人瀏覽，必須另行實作後端存取控制。
不包含真正的站長密碼、Supabase 金鑰、服務角色金鑰或私密資料庫。

【V1.0 已啟用】
* 首頁核心統計、距離上次出遊、時光迴廊（可得合照由舊至新，每3秒）、年份膠囊（僅年份）、左右雙欄編年史。
* 七項統計區塊預設收合：年度、夥伴排行、22縣市互動地圖、月份與季節、類型、家庭人數變化、五大TOP 10殿堂。
* 35次正式出遊獨立網址：trip.html?id=1 至 trip.html?id=35。
* 名冊及46個個人資料頁：member.html?id=m01 至 member.html?id=m46；32位原表社團夥伴納入正式排行。
* 41份原始歷史文字／資料頁（含簡要頁與不同來源版本），764張已篩選相片（附縮圖），17場代表合照。
* 大型遊記閱讀視窗、相片放大、左右鍵與手機滑動、來源篩選、分批載入照片。
* 小型揪團與未來預定主辦獨立保留，不計入正式年度出遊與出席排行。
* 不顯示首頁交流園地；各次出遊頁提供共同投稿預覽。

【V1.1 尚未啟用】
留言、回覆、立即發布、上傳相片、遊記投稿、投稿貢獻統計、共用投稿密碼後端驗證、
獨立站長驗證、站長修改／刪除、30天資源回收桶、備份及實際 Supabase Storage / Database。
V1.0 的按鈕開啟介面預覽，不能送出或儲存資料；admin.html 僅為唯讀匯入概況與功能預覽。

【日後更新】
travelData.js 的 window.TRAVEL_DATA 是正式出遊主資料，每筆 id 唯一。
  year/date/end/days：年份、出發日期、結束日期、天數；不明填 null。
  county：主要目的地縣市（與 assets/countyData.js 名稱相同），不明填「待確認」。
  adults/kids/total：來源人數；未知填 null。tags：多重活動標籤。
  photos：相片列表（src、thumb、width、height、source、original）；cover：代表照路徑。
  articles：文章索引（id、title、path、source、kind），文章文件放在 articles/，格式參考既有 JS。
  notes/source/families：考證註記、來源、家庭名單。
memberData.js 的 window.MEMBER_DATA 為名冊，每筆 id 唯一。
  eligible: true 為原社團排行榜資格，false 不計入排行。
  status 的鍵為出遊 id 字串；yes = 確認出席、no = 確認未出席、不填 = 待確認。
  avatar: boy / girl / neutral（性別缺乏明確依據時使用中性圖示）。
新增第36次及未來場次時，更新上述兩個資料檔、照片與文章，首頁統計與頁面會自動產生，無須新建 HTML。
確認出席及出席排行依 memberData.js 即時計算；完整家庭人數或其他成人分類有修正時請同步更新該場 travelData.js。

【資料考證與授權】
另見 SOURCE_NOTES.txt。歷史資料缺漏不代表未發生；尚無足夠證據的項目標示待確認。
