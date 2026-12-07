# Clothing Search｜服飾商品資料庫查詢與管理系統

## 專案簡介

本專案為資料庫應用課程期末作業，透過 TiDB Cloud、Python、Google Colab、API 與 GitHub Pages，建置服飾商品資料庫查詢與管理系統。

## 專案功能

- 服飾商品查詢
- 商品名稱關鍵字搜尋
- 商品分類與品牌篩選
- 商品價格及庫存資訊查詢
- 商品圖片展示
- 品牌銷售額統計

## 資料庫架構

| 資料表 | 資料筆數 |
|---|---:|
| categories | 6 |
| brands | 5 |
| clothing | 60 |
| customers | 25 |
| orders | 45 |
| order_items | 90 |
| 合計 | 231 |

另建立 stock_reservation 庫存預留資料表及品牌銷售額檢視表。

## 使用技術

- TiDB Cloud
- MySQL / SQL
- Python
- Google Colab
- PyMySQL
- Pandas
- HTML / CSS / JavaScript
- API
- GitHub Pages

## 目前開發進度

- [x] 資料庫建置
- [x] SQL 資料表與關聯設計
- [x] Excel 資料匯入
- [x] SQL 作業查詢測試（C2 採 VIEW 替代方案）
- [x] Google Colab 資料庫連線
- [ ] 商品圖片管理
- [ ] API 串接
- [ ] Dashboard 網站製作
- [ ] 網站發布

## 資料來源

授課教師提供之服飾商品資料庫教學資料與商品照片。

## 備註

本專案僅供課程學習與成果展示使用。資料庫連線憑證及密碼不公開。
