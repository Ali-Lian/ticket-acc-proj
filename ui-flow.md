# 發票記帳 App：頁面流程與介面規格

## 1. 全域規範
- **平台**：行動 App（iOS／Android）
- **文件用途**：整理頁面流程與介面需求，供後續繪製線框圖使用。

## 2. 頁面規劃與流程

### Page 1：登入介面
- **頁面目標**：讓使用者登入 App。
- **介面元件與互動**：
  - 帳號（`input`）
  - 密碼（`input`）
  - 記住帳號（`checkbox`）
  - 登入（`button`）：送出後前往 Page 2。
  - 登入／註冊（`link`）
  - 忘記密碼（`link`）
- **資料欄位**：
  - `acc`：帳號
  - `pw`：密碼
  - `remember_acc`：是否記住帳號
- **異常與邊界狀態**：尚未定義，待補充。

### Page 2：功能選單
- **頁面目標**：提供新增發票與查看帳目列表的入口。
- **介面元件與互動**：
  - 掃描輸入發票（`button`）：前往 Page 3。
  - 手動輸入發票（`button`）：前往 Page 4。
  - 帳目列表（`button`）：前往 Page 5。
- **資料欄位**：無；本頁提供功能入口。
- **異常與邊界狀態**：尚未定義，待補充。

### Page 3：相機拍照
- **頁面目標**：拍攝發票，供新增帳目時使用。
- **介面元件與互動**：
  - 開啟手機相機 App 拍照；拍攝後前往 Page 4，並將照片帶入「發票圖片」欄位。
- **資料欄位**：
  - `invoice_images`：拍攝的發票圖片。
- **異常與邊界狀態**：尚未定義，待補充。

### Page 4：新增帳目
- **頁面目標**：建立帳目資料，可手動輸入或確認拍攝的發票圖片。
- **介面元件與互動**：
  - 帳目登錄日期（`input`）
  - 消費日期時間（`input`）
  - 發票圖片（`img`，可多張）
  - 發票編號（`input`）
  - 品項（可新增項目的 `input`）
  - 類別（可多選或新增項目的 `input`）
  - 金額（`input`）
  - 商店（`input`）
  - 付款人（`input`）
  - 付款方式（`input`，現金／轉帳／信用卡）
  - 支付資訊（銀行、帳號）
  - 說明（`input`）
  - 取消（`button`）：返回 Page 2。
  - 重新拍照（`button`）：前往 Page 3。
  - 新增發票資料（`button`）：新增後前往 Page 6。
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
  - `bank`：銀行
  - `account_number`：帳號
  - `description`：說明
- **異常與邊界狀態**：尚未定義，待補充。

### Page 5：帳目列表
- **頁面目標**：查看帳目列表，並進入單筆帳目的詳細資料。
- **介面元件與互動**：
  - 發票編號（`text`）
  - 說明（`text`）
  - 查看詳細資訊（`button`）：前往 Page 6。
  - 功能列表（`button`）：前往 Page 2。
- **資料欄位**：
  - `invoice_no`：發票編號
  - `description`：說明
- **異常與邊界狀態**：尚未定義，待補充。

### Page 6：帳目詳細資料
- **頁面目標**：查看單筆帳目資料，並可切換至編輯狀態。
- **介面元件與互動**：
  - 標題（`text`）
  - 發票圖片（`img`）
  - 帳目登錄日期（`text`）
  - 消費日期時間（`text`）
  - 發票編號（`text`）
  - 品項（`text`）
  - 類別（`text`）
  - 金額（`text`）
  - 商店（`text`）
  - 付款人（`text`）
  - 付款方式（`text`）
  - 支付資訊（銀行、帳號）
  - 說明（`text`）
  - 編輯（`button`）：將資料顯示元件切換為 `input`。
  - 返回列表（`button`）：前往 Page 5。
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
- **異常與邊界狀態**：尚未定義，待補充。
