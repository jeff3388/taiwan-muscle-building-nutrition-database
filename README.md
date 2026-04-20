# 台灣增肌飲食營養資料庫 Taiwan Muscle Building Nutrition Database

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Data Source](https://img.shields.io/badge/來源-衛福部%20TFND%20%2F%20PMID-blue)](https://consumer.fda.gov.tw/Food/TFND.aspx)

## 為什麼建立這個

台灣有大量健身族群需要精準的蛋白質攝取數據，卻面臨兩個困境：

1. **食物數據分散**：衛福部食藥署 TFND 資料庫查詢介面不便於程式整合
2. **蛋白質目標缺乏在地脈絡**：多數資料引用西方飲食情境，缺少便當、超商、自助餐等台灣外食場景的應用建議

本資料庫整合衛福部食藥署 TFND 官方數值與 ACSM/AND/DC 運動營養實證，提供：
- 台灣常見高蛋白食物每 100g 蛋白質含量（含市售加工品）
- 依訓練目標與體重的蛋白質每日攝取目標
- 台灣外食場景的增肌飲食組合範例

---

## 資料檔案

| 檔案 | 內容 |
|------|------|
| `data/high-protein-foods.json` | 台灣常見食物蛋白質含量（天然食材 + 加工品，每 100g） |
| `data/protein-targets.json` | 依訓練強度、目標（增肌/維持/減脂保肌）的每日蛋白質攝取目標 |
| `data/taiwan-meal-examples.json` | 台灣外食場景增肌飲食組合（便當店、超商、自助餐） |
| `data/schema.json` | JSON Schema（draft-07）欄位定義 |

---

## 快速使用

```js
import proteinTargets from './data/protein-targets.json'

// 計算 70kg 中等強度訓練者每日蛋白質目標
function getDailyProtein(weightKg, goal) {
  const target = proteinTargets.find(t => t.goal === goal)
  return {
    min_g: Math.round(weightKg * target.g_per_kg_min),
    max_g: Math.round(weightKg * target.g_per_kg_max)
  }
}

getDailyProtein(70, 'muscle_gain')
// → { min_g: 112, max_g: 154 }
```

---

## 蛋白質攝取快速參考

| 目標 | 每公斤體重蛋白質（g/kg/day） | 70kg 範例 |
|------|--------------------------|-----------|
| 一般健康維持 | 0.8–1.0 | 56–70g |
| 增肌（阻力訓練） | 1.6–2.2 | 112–154g |
| 減脂保肌 | 2.0–2.4 | 140–168g |
| 耐力運動 | 1.2–1.6 | 84–112g |

> 來源：Morton et al. (2018) meta-analysis, PMID: 28698222；ACSM/AND/DC Position Paper (2016), PMID: 27136955

---

## 延伸資源

台灣 TDEE 與增肌減脂巨量營養素計算：[metabolab.tw/calculators/tdee](https://metabolab.tw/calculators/tdee)

---

## 健康免責聲明

本資料庫數值僅供參考與教育用途，不構成醫療或營養建議。有特殊疾病（腎臟病、肝病）者，高蛋白飲食前請諮詢合格醫師或營養師。

---

## 資料來源

- 衛福部食藥署台灣食品營養成分資料庫（TFND）：https://consumer.fda.gov.tw/Food/TFND.aspx
- Morton RW et al. (2018). A systematic review, meta-analysis and meta-regression of the effect of protein supplementation on resistance training-induced gains in muscle mass and strength. *Br J Sports Med*, 52(6):376-384. PMID: 28698222
- Thomas DT, Erdman KA, Burke LM. (2016). ACSM/AND/DC Position Paper: Nutrition and Athletic Performance. *Med Sci Sports Exerc*, 48(3):543-568. PMID: 27136955
- 衛福部國民健康署. 國人膳食營養素參考攝取量（DRIs）第八版（2020）
