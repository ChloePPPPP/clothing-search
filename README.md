
# 服飾商品資料庫系統 ClothingDB

## 一、學生基本資料
- 姓名：彭千珈
- 學號：13460421
- 系級：金科學程三
- 專案：資料庫應用期末報告

## 二、專案簡介
本專案建立服飾商品資料庫系統，整合商品、
品牌及訂單等資料，並透過 SQL 進行資料查詢與分析。

## 三、使用工具
- TiDB Cloud
- SQL
- Python
- Google Colab
- GitHub

## 四、專案檔案
- 13460421_ClothingDB_Colab.ipynb：Python 程式
- README.md：專案說明文件

## 五、資料庫資訊
- 資料庫名稱：clothing_store
- 資料表數量：6 張
- SQL 作業：共 10 題

## 六、SQL 相容性說明
由於 TiDB Cloud 不支援 CREATE FUNCTION，
因此 C2 題目採用 CREATE VIEW 替代方案，
建立 v_total_sales 檢視表，實現品牌銷售金額查詢。

## 七、資訊安全
資料庫連線資訊透過 Google Colab Secrets 管理，
不將帳號及密碼公開於 GitHub。
