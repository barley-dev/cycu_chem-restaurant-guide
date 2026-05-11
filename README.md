# 中原大學講者接待餐廳指南

化學系周邊步行 5 分鐘圈內，14 家適合接待講者的餐廳。互動式 HTML 指南，可依情境（正式午餐／輕食午餐／晚餐／餐酒／咖啡）與料理類型篩選，附 Google Maps 連結與營業時間。

🔗 **線上版**：https://barley-dev.github.io/cycu_chem-restaurant-guide/

## 結構

```
.
├── index.html              # 視覺與互動邏輯
├── data/
│   ├── restaurants.json    # 14 家店的資料
│   └── SCHEMA.md           # 資料結構說明
├── assets/
│   └── images/             # （預留）餐廳照片
└── README.md
```

## 更新資料

要新增或修改餐廳，只需編輯 `data/restaurants.json`，不用碰 HTML。

- **小修改**（改營業時間、補警示語等）：直接在 GitHub 網頁點 `data/restaurants.json` → 鉛筆圖示編輯 → commit
- **本機修改**：clone 下來改完 `git push`，GitHub Pages 會在 1-2 分鐘內自動更新

資料結構規範請見 `data/SCHEMA.md`。

## 後續擴充規劃

當前是最小可用版本，未來會逐步補上：

| 工作包 | 內容 | 對應 JSON 欄位 |
|---|---|---|
| WP-1 | 食記蒐集（每家 2-3 篇） | `food_blogs[]` |
| WP-2 | 招牌菜與菜單連結 | `menu.signatures[]`、`menu.price_range`、`menu.menu_links[]` |
| WP-3 | 公開可用圖片蒐集 | `images[]` |
| WP-4 | Playwright 補抓圖片 | `images[]`（補不足部分） |

擴充任務由不同 Claude 對話分工執行（Sonnet/Haiku/Claude Code），所有任務寫回同一份 `restaurants.json`。當前 14 家店的 `food_blogs`、`menu`、`images` 欄位先留空陣列，待 WP-1~WP-4 完成後填入；屆時 `index.html` 的卡片版型也會升級以呈現這些資料。

詳細交接文件位於本機 `~/資料/About Communication/接待講者/_handoffs/`，未進 repo。

## 技術說明

- 純 HTML + CSS + 原生 JavaScript，零外部 JS 依賴
- 僅引用 Google Fonts CDN（Cormorant Garamond / Noto Serif TC / Inter）
- 資料層分離：`fetch('data/restaurants.json')` 載入，HTML 與資料完全解耦
- 託管於 GitHub Pages，免費、無流量限制（合理使用範圍內）

## 維護者

陳奕儒（Yi-Ru CHEN）— 中原大學化學系 / yiruchen.orgchem@gmail.com
