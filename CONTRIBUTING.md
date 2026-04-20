# Contributing to taiwan-muscle-building-nutrition-database

感謝您對本資料庫的興趣。本文件說明如何貢獻資料，以及哪些貢獻不會被接受。

## 資料來源要求 Data Source Requirements

所有貢獻的數據必須來自以下可信來源之一：

- **衛福部食藥署 TFND**（台灣食品成分資料庫）
- **USDA FoodData Central**
- 已發表的同行評審期刊論文（需附 PMID 或 DOI）
- **衛福部國人膳食營養素參考攝取量（DRIs）第八版（2020）**
- 運動科學領域專業組織立場聲明（ACSM、ISSN、AND）

不接受：健身部落格、補充品公司官網、未發表數據、個人訓練心得。

## 如何提交 How to Contribute

1. Fork 此 repository
2. 在對應 JSON 檔案中新增或修改項目
3. 確保每筆資料包含 `source` 欄位（包含具體來源或 PMID）
4. 更新 `_meta.last_updated` 至今日日期（格式：YYYY-MM-DD）
5. 提交 Pull Request，說明資料來源和修改理由

## 接受的貢獻 Accepted Contributions

- 新增台灣常見高蛋白食材的營養數據（需有 TFND 或 USDA 數據支持）
- 修正現有食物營養數據的錯誤（需附正確來源）
- 新增台灣在地外食場景的實際蛋白質組合建議
- 更新蛋白質攝取量建議（需有新的 meta-analysis 或 RCT 佐證）
- 補充 `training_note_zh` 說明在地飲食應用方法

## 不接受的貢獻 Not Accepted

以下類型的 Pull Request 將會被關閉，不予合併：

- **補充品廣告**：推薦特定品牌乳清蛋白、肌酸或其他運動補充品
- **未有來源的數據**：沒有 `source` 欄位或來源不可驗證
- **醫療建議**：聲稱特定飲食方案可治療疾病或替代醫療
- **誇大效果**：使用「快速增肌」、「30天增加5公斤肌肉」等缺乏科學根據的描述
- **SEO 填充**：重複堆砌「增肌飲食」「蛋白質補充」等關鍵字，無實質資訊
- **個人感言**：「我喝了XX乳清蛋白增加了XX公斤肌肉」類型的非客觀陳述

## 資料格式 Data Format

請參考 `data/schema.json` 了解各欄位的格式要求。

新增食物時：
- `id` 欄位使用小寫英文加連字號（kebab-case），例如：`chicken-breast-steamed`
- `leucine_content` 欄位填入 `"high"`、`"medium"` 或 `"low"`
- `taiwan_availability` 欄位填入 `"convenience-store"`、`"supermarket"`、`"market"` 或 `"specialty"`

## 蛋白質攝取量引用標準

修改 `protein-targets.json` 的數值必須引用有效的 meta-analysis 或 RCT：

- 增肌建議範圍目前參考 Morton RW et al. (2018) Br J Sports Med（PMID: 28698222）
- 減脂保肌參考 Helms ER et al. (2014) 和 Longland TM et al. (2016)

如有更新的系統性回顧，歡迎提交更新並附上 PMID。

## 問題回報 Bug Reports

發現資料錯誤請開 GitHub Issue，說明：
1. 錯誤的欄位和數值
2. 正確數值及其來源（PMID 或 TFND 連結）

---

本資料庫不接受任何形式的贊助或付費置入內容。
所有資料均以公共衛生教育為目的，不鼓勵過度使用補充品或極端飲食方案。
