# restaurants.json 資料結構

## 頂層結構

```json
{
  "meta": { ... },
  "restaurants": [ ... ]
}
```

## meta 欄位

| 欄位 | 型別 | 說明 |
|---|---|---|
| `version` | string | 語意化版本號，例如 "1.0.0" |
| `last_updated` | string | ISO 日期，例如 "2026-05-11" |
| `edition` | string | 顯示在頁首的版本標籤，例如 "2026 年 5 月版" |
| `title` | string | 主標題（目前未直接套用，預留） |
| `subtitle` | string | 副標題，顯示於 masthead |
| `intro` | string | 介紹段落，**支援 HTML 標籤**（如 `<strong>`） |
| `footer_note` | string | 頁尾備註文字 |

## restaurants[] 物件

### 必填欄位（v1.0 已使用）

| 欄位 | 型別 | 說明 |
|---|---|---|
| `num` | string | 序號，2 位數零填充，例如 "01" |
| `name` | string | 店名 |
| `cuisine` | string | 料理類型描述（卡片副標） |
| `scenario` | enum | `formal` / `light` / `dinner` / `cafe`，用於情境篩選與卡片標籤配色 |
| `cuisineTag` | enum | `chinese` / `western` / `asian` / `veg` / `cafe`，用於料理篩選 |
| `scenarioLabel` | string | 卡片上顯示的情境標籤文字 |
| `blurb` | string | 簡介段落 |
| `rating` | string | Google Maps 評分，例如 "4.6" |
| `ratingCount` | string | 評論數，可含逗號，例如 "1,027" |
| `hours` | string | 營業時間摘要，用 `｜` 區隔不同日 |
| `reservation` | string | 訂位資訊；若無填 `"—"`（破折號會自動隱藏該欄位） |
| `address` | string | 完整地址 |
| `mapUrl` | string | Google Maps 連結 |
| `alert` | string | 警示／提醒（會以斜體紅字顯示，可選） |

### 擴充欄位（WP-1 ~ WP-4 將填入）

```json
{
  "food_blogs": [
    {
      "url": "https://...",
      "title": "食記標題",
      "source": "痞客邦 / IG / 部落格名稱",
      "date": "2025-12-03",
      "why_picked": "為什麼選這篇的理由"
    }
  ],
  "menu": {
    "signatures": ["招牌菜 1", "招牌菜 2"],
    "price_range": "180-280 元 / 人",
    "menu_links": [
      { "url": "https://...", "type": "Facebook 粉專" }
    ]
  },
  "images": [
    {
      "url": "assets/images/01-香知有素-env.jpg",
      "type": "environment" or "food",
      "source": "Google Maps / 食記 URL",
      "caption": "可選",
      "license_status": "ok" or "google_maps" or "unknown"
    }
  ]
}
```

## 驗證

修改後可用 `python3 -c "import json; json.load(open('data/restaurants.json'))"` 確認格式正確。

也可線上用 https://jsonlint.com/ 貼上檢查。

## 版本紀錄

- **v1.0.0**（2026-05-11）：初始版本，14 家店基本資訊（無圖、無食記、無菜單），擴充欄位先以空值佔位
