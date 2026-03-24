# 貪食蛇（macOS）

這是一個免安裝套件的貪食蛇遊戲，使用 `HTML + JavaScript` 撰寫。

## 遊戲截圖

![貪食蛇遊戲畫面](assets/snake-screenshot.png)

## 執行方式（mac）

1. 直接雙擊 `index.html`（會用預設瀏覽器開啟）
2. 或在 Terminal 內執行：

```bash
cd "/Users/phil/Documents/New project"
python3 -m http.server 8080
```

然後打開瀏覽器進入：

- `http://localhost:8080`

## 操作方式

- `方向鍵` 或 `WASD`：移動
- `空白鍵`：暫停 / 繼續
- 右下按鈕可重新開始

## 特色

- 即時分數
- 最高分（儲存在瀏覽器 `localStorage`）
- 分數越高速度越快
