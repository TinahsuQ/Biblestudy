# LKIC 查經小組：Firebase 設定與部署說明

這個網站使用 **Firebase Authentication（Google 登入）** 和 **Cloud Firestore**，並部署在 GitHub Pages：
https://tinahsuq.github.io/Biblestuday-/

## 檔案清單

| 檔案 | 用途 |
|---|---|
| `index.html` | 網站本體，已整合 Firebase（Modular SDK 11.0.2，從 gstatic CDN 載入，不需要另外打包） |
| `firestore.rules` | Firestore 安全規則：預設拒絕，所有權限都由後端驗證 |
| `firestore.indexes.json` | 索引設定。目前的查詢只用到單一欄位，Firestore 會自動建立索引，所以這個檔案是空的 |
| `firebase.json` | 只有在使用 Firebase CLI 部署規則時才需要 |

> 關於 `apiKey`：Firebase 網頁設定裡的 apiKey 是公開的識別碼，不是密碼，放在公開的 GitHub 專案裡沒有問題。資料是由 Firestore 安全規則保護的。
> **不要**把 Service Account 私鑰（JSON 金鑰檔）放進這個專案。

---

## 一、Firebase Console 設定（只需做一次）

1. **啟用 Google 登入**
   Firebase Console → 專案 `lkic-bible-study-group` → **Authentication** → **Sign-in method**（登入方式）→ **Google** → 啟用，並選擇「專案支援電子郵件」→ 儲存。
1-1. **啟用匿名登入（讓訪客不用登入也能報名出席）**
   同一頁 **Sign-in method** → **新增供應商** → **匿名**（Anonymous）→ 啟用 → 儲存。
   網站只在訪客按「確認參加」或「送出報名」（兒童報名）時，才在背景使用匿名身分記住這台裝置，讓訪客之後能在同一支手機上修改或取消。
2. **確認授權網域**
   **Authentication** → **Settings**（設定）→ **Authorized domains**（授權網域），清單中必須有：
   - `tinahsuq.github.io`（你已加入）
   - `lkic-bible-study-group.firebaseapp.com`（系統預設）
   - 如果要在自己的電腦上測試，再加入 `localhost`
3. **建立 Firestore 資料庫**
   **Firestore Database** → **建立資料庫** → 選「**以正式版模式啟動**」（production mode）→ 地區建議選 `asia-east1（台灣）`。地區建立後就不能更改。
4. **發布安全規則**
   **Firestore Database** → **規則**（Rules）→ 刪除原本的內容，貼上 `firestore.rules` 的全部內容 → **發布**。
   *規則不會因為檔案放在 GitHub 上就自動生效，一定要在這裡發布。*
5. **索引**：目前不需要另外建立。如果之後瀏覽器主控台出現「The query requires an index」，點錯誤訊息裡的連結，就會自動建立需要的索引。
6. **（選用）限制 API key 的使用來源**
   Google Cloud Console → APIs & Services → Credentials → 選擇 Browser key → Application restrictions 選 **Websites**，加入：
   - `https://tinahsuq.github.io/*`
   - `https://lkic-bible-study-group.firebaseapp.com/*`

---

## 二、設定第一位管理員

網站上**沒有**任何方法可以把自己升級成管理員，安全規則也禁止使用者修改自己的權限。第一位管理員必須在 Firebase Console 手動設定：

1. 網站部署完成後，用你自己的 Google 帳號登入。這時系統會自動建立你的成員資料，身分是一般成員。
2. 到 Firebase Console → **Authentication** → **Users**，找到你的 Email，複製 **User UID**。
3. 到 **Firestore Database** → **資料** → `users` 集合 → 打開 ID 等於你 UID 的文件。
4. 點 `role` 欄位，把值從 `member` 改成 `admin`（字串，不要加引號）→ 更新。
5. 確認 `active` 是 `true`。
6. 回到網站，畫面會自動切換（沒有切換的話就重新整理）。現在你會看到「成員管理」分頁。

之後其他人用 Google 登入後會**自動成為一般成員，不需要審核**。要增加管理員或兒童服事者，在網站的「成員管理」分頁設定即可，不需要再進 Console。

---

## 三、權限說明

| 角色 | 可以做的事 |
|---|---|
| 未登入（任何人） | 可以看到首頁全部內容：聚會日期、經文、主題、帶領、餐點及兒童服事、每場聚會的報名兒童**人數**、當日兒童活動主題與需要家長協助的地方。按「新增聚會」或「報名」時，會跳出 Google 登入 |
| **停用**（`active: false`） | 跟未登入一樣只能瀏覽，畫面上方會提示帳號已停用 |
| **一般成員**（`member`，用 Google 登入後自動成為，不需審核） | 查看聚會安排；為自己的孩子報名，並修改或取消**自己的**報名；填寫或修改「當日兒童活動」（活動主題、需要家長協助的地方），頁面會顯示最後由誰更新 |
| 一般成員 ＋ **兒童服事者** | （兒童報名已公開，此旗標目前不影響權限，可保留不用） |
| **管理員**（`admin`） | 新增、編輯、刪除聚會；安排查經帶領、餐點及兒童服事；管理所有報名；停用成員；設定成員權限；匯入舊資料 |

「兒童服事者」不是第四種角色，而是管理員可以在成員管理中幫一般成員勾選的額外權限。成員管理頁已隱藏，管理員請捲到網頁最下方，點灰色小字「成員管理」進入。

兒童報名名單（姓名、年齡、家長、備註）**公開**，任何人不用登入都看得到、修改，也都可以刪除（刪除前會跳出確認視窗）。人數存在聚會資料的 `kidsCount` 欄位，報名或取消時會跟報名資料一起寫入，安全規則會檢查人數只能 +1 或 -1，而且必須同時新增或刪除一筆報名。

所有限制都寫在 `firestore.rules` 裡，由 Firebase 後端驗證，不是只靠隱藏按鈕。例如：一般成員就算用瀏覽器主控台讀取其他家庭的報名資料，也會被拒絕。

每一筆資料都會記錄 `createdBy`、`createdAt`、`updatedBy`、`updatedAt`。時間使用 `serverTimestamp()`，安全規則會檢查這些欄位不能被偽造。

### 資料結構

- `users/{uid}`：`uid`、`email`、`displayName`、`photoURL`、`role`、`active`、`kidsServant`、`lang` ＋ 建立與更新紀錄
- `meetings/{id}`：`date`（YYYY-MM-DD）、`time`、`book`、`topic`、`leader`、`tag`、`meal[]`、`kid[]`、`kidsCount`（報名人數）、`kidsLastReg` ＋ 建立與更新紀錄
- `childrenRegistrations/{id}`：`meetingId`、`childName`、`age`、`parentName`、`note`、`ownerUid` ＋ 建立與更新紀錄
- `meetings` 另有 `worship`（詩歌帶領者）、`songs`（詩歌清單，每首有 `title` 名稱、`url` YouTube 連結、`lyrics` 歌詞連結，最多 10 首），任何人不用登入都可以在聚會卡片上按「填寫詩歌／編輯詩歌」修改
- `meetings` 另有 `kidsActivity`（活動主題）、`parentHelp`（需要家長協助的地方），由兒童服事者或管理員填寫
- `attendance/{聚會ID_UID}`：聚會出席報名，`meetingId`、`uid`、`name`、`count`（人數 1–20）＋ 建立與更新紀錄。任何人不用 Google 登入就能報名（填名字與人數，背景使用匿名登入）；名單公開，任何人都看得到；人數只有報名者本人能改，任何人都可以刪除（會先跳出確認視窗）
- `serviceTasks`：舊版的預備事項清單，已停用，規則一律拒絕讀寫。如果資料庫裡有這個集合，可以在 Console 直接刪除

---

## 四、舊資料遷移

舊版 GitHub 頁面上的資料是寫在頁面裡的**範例資料**。舊版頁面在 GitHub 上無法儲存任何修改，所以沒有其他真實紀錄會遺失。

管理員可以到 **成員管理 → 資料匯入**：

- 「匯入舊版網頁內建資料（範例）」：把舊頁面的 4 場範例聚會和 3 筆範例兒童報名匯入雲端。
- 也可以把舊版資料的 JSON 貼進文字框再匯入。

匯入使用固定的文件 ID（`legacy_…`），並先向伺服器確認文件是否已存在：

- 重複按也**不會重複建立**，已存在的紀錄會略過。
- 匯入過程**不會刪除或覆蓋**任何既有資料。
- 匯入的兒童報名會算在執行匯入的管理員名下。

如果不需要範例資料，直接不要匯入，在網站上新增真實的聚會即可。

---

## 五、更新 GitHub Pages

1. 打開 https://github.com/tinahsuq/Biblestuday-
2. 點 **Add file → Upload files**，把 `index.html`、`firestore.rules`、`firestore.indexes.json`、`firebase.json`、`README.md` 拖進去。同名的 `index.html` 會被取代。
3. 在下方填寫說明（例如「整合 Firebase Google 登入與 Firestore」）→ **Commit changes**，提交到 `main`。
4. 確認 **Settings → Pages** 的 Source 是「Deploy from a branch」，Branch 是 `main`、資料夾是 `/ (root)`。
5. 等 1 到 2 分鐘後打開網站。如果還是看到舊版，手機請關掉分頁重開，電腦請按 Ctrl+Shift+R（Mac 按 Cmd+Shift+R）強制重新整理。

**（進階）用 Firebase CLI 發布規則**：`npm i -g firebase-tools` → `firebase login` → 在專案資料夾執行 `firebase use lkic-bible-study-group` → `firebase deploy --only firestore`。

---

## 六、測試清單

先準備 3 個 Google 帳號：A（管理員）、B（一般成員）、C（新帳號）。

**登入流程**
- [ ] 未登入時打開網站：直接看到聚會時間表和兒童服事頁（只有人數，沒有孩子名字），不會一直停在「正在確認登入身分…」
- [ ] 未登入時按「新增聚會」或「用 Google 登入後報名」：會跳出 Google 登入
- [ ] 分別用 iPhone Safari、Android Chrome、電腦 Chrome 按右上角「Google 登入」：會跳出 Google 帳號選擇視窗，登入後右上角顯示名稱、大頭貼和 Email
- [ ] 重新整理網站：仍然是登入狀態
- [ ] 按「登出」：仍然可以瀏覽，右上角變回「Google 登入」
- [ ] 從 LINE 打開網址：會顯示請改用 Safari 或 Chrome 開啟的提示（Google 不允許在 App 內建瀏覽器登入）
- [ ] 錯誤提示：在 Authorized domains 暫時移除網域後登入，會顯示具體的錯誤訊息和「重試」按鈕（測完記得加回來）

**角色權限**
- [ ] C 第一次登入：不需要審核，馬上可以報名孩子；A 的「成員管理」會自動出現 C
- [ ] B（一般成員）：沒有「新增聚會」、「編輯」、「成員管理」；可以報名孩子，也可以編輯、取消自己的報名；**看不到**別人的孩子資料
- [ ] A 幫 B 勾選「兒童服事者」：B 可以看到全部報名名單，也可以填寫並儲存「當日兒童活動」；一般成員看得到但不能編輯
- [ ] A 取消勾選 B 的「啟用」：B 的畫面上方立即顯示「帳號已停用」，無法再編輯
- [ ] A 無法修改自己那一列的權限

**後端規則驗證（不只是隱藏按鈕）**
在 Firebase Console → Firestore → 規則 → **規則遊樂場**（Rules Playground）模擬以下情況，都應該被**拒絕**：
- [ ] 未登入讀取 `childrenRegistrations/任一ID`
- [ ] 未登入對 `meetings/任一ID` 執行 update
- [ ] 以 B 的 UID 對 `users/B的UID` 執行 update，把 `role` 改成 `admin`
- [ ] 以 B 的 UID 讀取 `childrenRegistrations/別人的報名ID`
- [ ] 以 B 的 UID 新增 `meetings` 文件

**同步與離線**
- [ ] 在 A 的手機上新增聚會，B 的電腦上不用重新整理就會出現
- [ ] 開啟飛航模式後報名一位孩子：上方顯示「離線中」；恢復網路後變成「已同步」
- [ ] 按右上角的「EN／中文」：整個介面會切換語言，重新打開網站時仍保留選擇的語言
