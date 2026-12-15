# 發票記帳 App：頁面流程與介面規格

## 1. 全域規範
- **平台**：行動 App（iOS／Android）
- **文件用途**：整理頁面流程與介面需求，供後續繪製線框圖使用。
- **互動事件標記**：`onClick` 表示點擊／輕觸，`onChange` 表示欄位值或選項改變，`onSubmit` 表示表單送出，`onCapture` 表示相機完成拍攝，`onSelect` 表示完成選取，`onSwipe` 表示滑動切換，`onBack` 表示返回操作；未標示事件的元件為唯讀或不需額外互動。

## 2. 頁面規劃與流程

### Page 1：登入介面
- **頁面目標**：讓使用者登入 App。
- **介面元件與互動**：
  - 帳號（`input`）：輸入時觸發 `onChange`。
  - 密碼（`input`）：輸入時觸發 `onChange`。
  - 記住帳號（`checkbox`）：勾選狀態改變時觸發 `onChange`。
  - 登入（`button`，`type=submit`）：送出登入表單；表單觸發 `onSubmit`，成功後前往 Page 2。
  - 註冊（`button`）：點擊時觸發 `onClick`，前往 Page 7。
  - 忘記密碼（`link`）：點擊時觸發 `onClick`，前往 Page 8。
- **資料欄位**：
  - `acc`：帳號
  - `pw`：密碼
  - `remember_acc`：是否記住帳號
- **異常與邊界狀態**：
  - 按下登入時，若帳號或密碼未填，顯示必填提示並停留在登入頁。
  - 若帳號與密碼不正確，顯示登入錯誤訊息並停留在登入頁。

### Page 2：功能選單
- **頁面目標**：提供新增發票與查看帳目列表的入口。
- **介面元件與互動**：
  - 掃描輸入發票（`button`）：點擊時觸發 `onClick`，前往 Page 3。
  - 手動輸入發票（`button`）：點擊時觸發 `onClick`，前往 Page 4。
  - 帳目列表（`button`）：點擊時觸發 `onClick`，前往 Page 5。
  - 登出（`button`）：點擊時觸發 `onClick`，返回 Page 1。
- **資料欄位**：無；本頁提供功能入口。
- **異常與邊界狀態**：
  - 使用者拒絕相機權限時，顯示提示請使用者開啟相機權限，並停留在 Page 2。

### Page 3：相機拍照
- **頁面目標**：拍攝發票，供新增帳目時使用。
- **介面元件與互動**：
  - 開啟手機相機 App 拍照：啟動相機時觸發 `onClick`；完成拍攝時觸發 `onCapture`。若可偵測發票，依進入來源處理：從 Page 2 掃描或 Page 4「重新拍照」進入時，前往 Page 4 並以新照片開始表單；從 Page 4「透過拍照新增照片」進入時，返回 Page 4、保留既有表單資料並追加照片。若無法偵測發票，前往 Page 9。
- **資料欄位**：
  - `invoice_images`：拍攝的發票圖片。
- **異常與邊界狀態**：
  - 拍攝後無法偵測發票時，前往 Page 9。

### Page 4：新增帳目
- **頁面目標**：建立帳目資料，可手動輸入、拍攝或上傳發票圖片。
- **介面元件與互動**：
  - 帳目登錄日期（`input`）：值改變時觸發 `onChange`。
  - 消費日期時間（`input`）：值改變時觸發 `onChange`。
  - 發票圖片（`img`，可多張）：點擊圖片時觸發 `onClick` 開啟放大檢視；在檢視畫面左右滑動時觸發 `onSwipe` 切換圖片，並可點擊關閉按鈕（`onClick`）或使用返回操作（`onBack`）離開檢視。
  - 上傳照片（`button`）：點擊時觸發 `onClick` 開啟手機相簿；選取一張或多張照片時觸發 `onSelect`，將照片加入發票圖片。
  - 透過拍照新增照片（`button`）：點擊時觸發 `onClick` 前往 Page 3；拍攝後返回 Page 4，保留既有表單資料並將新照片追加至發票圖片。
  - 勾選刪除照片（每張圖片的 `checkbox`）：勾選狀態改變時觸發 `onChange`，選取要刪除的照片。
  - 刪除照片（`button`）：點擊時觸發 `onClick`，移除已勾選的照片。
  - 發票編號（`input`）：值改變時觸發 `onChange`。
  - 品項（可新增項目的 `input`）：輸入或值改變時觸發 `onChange`。
  - 類別（可多選或新增項目的 `input`）：輸入或選取項目時觸發 `onChange`。
  - 金額（`input`）：值改變時觸發 `onChange`。
  - 商店（`input`）：值改變時觸發 `onChange`。
  - 付款人（`input`）：值改變時觸發 `onChange`。
  - 付款方式（`input`，現金／轉帳／信用卡）：選項改變時觸發 `onChange`；選擇「轉帳」或「信用卡」時顯示支付資訊欄位，選擇「現金」時隱藏並清除銀行與帳號。
  - 支付資訊（僅付款方式為「轉帳」或「信用卡」時顯示）：銀行（`input`）與帳號（`input`）欄位值改變時各自觸發 `onChange`。
  - 說明（`input`）：值改變時觸發 `onChange`。
  - 取消（`button`）：點擊時觸發 `onClick`，返回 Page 2。
  - 重新拍照（`button`）：點擊時觸發 `onClick`，放棄 Page 4 尚未儲存的表單資料並前往 Page 3；拍攝後以新照片重新開始新增帳目。
  - 新增發票資料（`button`，`type=submit`）：送出表單時觸發 `onSubmit`；新增成功後前往 Page 6。
- **資料欄位**：
  - `record_date`：帳目登錄日期
  - `transaction_datetime`：消費日期時間
  - `invoice_images`：發票圖片，可多張
  - `invoice_no`：發票編號
  - `items`：品項
  - `categories`：類別，可多選
  - `amount`：金額
  - `merchant`：商店
  - `payer`：付款人
  - `payment_method`：付款方式，包含現金、轉帳、信用卡
  - `bank`：銀行，僅付款方式為轉帳或信用卡時適用
  - `account_number`：帳號，僅付款方式為轉帳或信用卡時適用
  - `description`：說明
- **異常與邊界狀態**：
  - 從手機相簿上傳照片失敗時，停留在 Page 4，保留已輸入的表單資料與既有照片，並提示使用者重新上傳。

### Page 5：帳目列表
- **頁面目標**：查看帳目列表，並進入單筆帳目的詳細資料。
- **介面元件與互動**：
  - 發票編號（`text`）：唯讀。
  - 說明（`text`）：唯讀。
  - 查看詳細資訊（`button`）：點擊時觸發 `onClick`，前往 Page 6。
  - 功能列表（`button`）：點擊時觸發 `onClick`，前往 Page 2。
- **資料欄位**：
  - `invoice_no`：發票編號
  - `description`：說明
- **異常與邊界狀態**：
  - 尚無帳目資料時，只顯示文字提示「目前尚無帳目資料」。

### Page 6：帳目詳細資料
- **頁面目標**：查看單筆帳目資料，並可切換至編輯狀態。
- **介面元件與互動**：
  - 標題（`text`）：唯讀。
  - 發票圖片（`img`）：點擊圖片時觸發 `onClick` 開啟放大檢視；在檢視畫面左右滑動時觸發 `onSwipe` 切換圖片，並可點擊關閉按鈕（`onClick`）或使用返回操作（`onBack`）離開檢視。
  - 帳目登錄日期（`text`）：唯讀；編輯狀態切換為 `input`，值改變時觸發 `onChange`。
  - 消費日期時間（`text`）：唯讀；編輯狀態切換為 `input`，值改變時觸發 `onChange`。
  - 發票編號（`text`）：唯讀；編輯狀態切換為 `input`，值改變時觸發 `onChange`。
  - 品項（`text`）：唯讀；編輯狀態切換為 `input`，值改變時觸發 `onChange`。
  - 類別（`text`）：唯讀；編輯狀態切換為 `input`，值或選項改變時觸發 `onChange`。
  - 金額（`text`）：唯讀；編輯狀態切換為 `input`，值改變時觸發 `onChange`。
  - 商店（`text`）：唯讀；編輯狀態切換為 `input`，值改變時觸發 `onChange`。
  - 付款人（`text`）：唯讀；編輯狀態切換為 `input`，值改變時觸發 `onChange`。
  - 付款方式（`text`）：唯讀；編輯狀態切換為 `input`，選項改變時觸發 `onChange`。
  - 支付資訊：銀行與帳號唯讀；編輯狀態各自切換為 `input`，值改變時觸發 `onChange`。
  - 說明（`text`）：唯讀；編輯狀態切換為 `input`，值改變時觸發 `onChange`。
  - 編輯（`button`）：點擊時觸發 `onClick`，在目前 Page 6 內切換至編輯狀態，不另行跳轉頁面；資料顯示元件切換為 `input`，並顯示「儲存編輯」與「取消」按鈕。
  - 儲存編輯（`button`，`type=submit`）：送出編輯表單時觸發 `onSubmit`，儲存變更並回到唯讀檢視狀態。
  - 取消（`button`）：點擊時觸發 `onClick`，捨棄未儲存的修改、還原原資料並回到唯讀檢視狀態。
  - 返回列表（`button`）：點擊時觸發 `onClick`，前往 Page 5。
- **資料欄位**：
  - `record_date`：帳目登錄日期
  - `transaction_datetime`：消費日期時間
  - `invoice_images`：發票圖片
  - `invoice_no`：發票編號
  - `items`：品項
  - `categories`：類別
  - `amount`：金額
  - `merchant`：商店
  - `payer`：付款人
  - `payment_method`：付款方式
  - `bank`：銀行
  - `account_number`：帳號
  - `description`：說明
- **異常與邊界狀態**：目前無。

### Page 7：註冊介面
- **頁面目標**：建立新帳號並寄送 Gmail 驗證信。
- **介面元件與互動**：
  - 帳號（Gmail，`input`）：輸入時觸發 `onChange`。
  - 密碼（`input`）：輸入時觸發 `onChange`。
  - 使用者名稱（`input`）：輸入時觸發 `onChange`。
  - 註冊（`button`，`type=submit`）：送出註冊表單時觸發 `onSubmit`，並寄送驗證信至填寫的 Gmail。
- **資料欄位**：
  - `gmail`：帳號電子郵件
  - `pw`：密碼
  - `username`：使用者名稱
- **異常與邊界狀態**：
  - 必填欄位未填時，標示未填欄位並提示必填；不送出註冊資料，停留在 Page 7。
  - Gmail 格式不正確時，顯示格式錯誤提示；不送出註冊資料，停留在 Page 7。
  - Gmail 帳號已存在時，顯示「此 Gmail 已註冊」；不送出註冊資料，停留在 Page 7。
  - 欄位驗證通過且 Gmail 帳號尚未存在後，才送出註冊資料並寄送驗證信。

### Page 8：更改密碼信件提示
- **頁面目標**：告知使用者更改密碼信件已寄出。
- **介面元件與互動**：
  - 系統提示文字（`text`）：顯示「已寄送更改密碼信件」。
  - 返回（`button`）：點擊時觸發 `onClick`，返回 Page 1。
- **資料欄位**：無；本頁顯示系統提示。
- **異常與邊界狀態**：目前無。

### Page 9：發票文字無法偵測提示
- **頁面目標**：告知使用者照片中的文字無法偵測，並引導返回功能選單重新選擇操作。
- **介面元件與互動**：
  - 系統提示文字（`text`）：顯示「照片文字無法偵測，請重新拍攝或手動輸入」。
  - 確認（`button`）：點擊時觸發 `onClick`，前往 Page 2。
- **資料欄位**：無；本頁顯示偵測失敗提示。
