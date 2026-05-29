# 🌌 David's GitHub Space | 個人開源展示牆

這是一個極致現代感、視覺震撼的 **GitHub 個人展示網頁 (Portfolio)**，專為呈現 **[lyedavid24-jpg](https://github.com/lyedavid24-jpg)** 的所有開源成就而設計。

本網頁以輕量、流暢、高效為核心，全面整合了 GitHub REST API，確保展示的數據永遠與您的 GitHub 帳戶同步。

👉 **線上展示網址**：[https://lyedavid24-jpg.github.io/AgentCoding/](https://lyedavid24-jpg.github.io/AgentCoding/)

---

## ✨ 專案亮點與特色

### 🎨 頂級視覺美學 (Premium Aesthetics)
- **極光暗黑玻璃擬物風 (Dark Glassmorphism)**：使用深色背景搭配細緻的半透明毛玻璃質感卡片，輔以霓虹漸層發光邊框與微陰影。
- **純 CSS 動態極光背景**：內建三組平滑移動、變色的網頁極光氣泡，讓整個頁面呈現充滿科技感的呼吸流動感。
- **精緻微動畫 (Micro-interactions)**：所有的儲存庫卡片、跳轉按鈕、語言篩選器都包含細膩的懸停（Hover）平移與漸層變色特效。

### ⚙️ 強大動態功能
- **GitHub REST API 即時連線**：使用非同步 JavaScript Fetch 技術，開網頁時會即時載入您的頭像、Bio、Followers 數據與公開儲存庫（已自動過濾 Fork 專案）。
- **即時搜尋過濾**：提供輸入框，能立刻在本地對專案名稱與描述進行關鍵字模糊搜尋，無需重新加載頁面。
- **程式語言自動分類 (Language Filter)**：自動解析您所有的儲存庫主要語言，生成動態篩選按鈕。點擊特定語言按鈕（如 JavaScript、HTML）即可一鍵篩選。
- **GitHub 數據面板整合**：嵌入精美的 TokyoNight 主題統計面板，圖表化呈現您的開發綜合能力與語言佔比。

### 📱 響應式排版 (RWD)
- 完全支援行動裝置、平板與桌上型電腦的排版。無論在什麼尺寸的螢幕下，都能呈現最完美的極光毛玻璃美感。

---

## 📂 專案檔案結構

本專案採用高度內聚、零依賴、自包含的設計，極易維護且加載速度飛快：

```
github_web/
├── index.html       # 核心網頁（包含 HTML5 結構、Tailwind CSS 與 JavaScript API 邏輯）
└── README.md        # 專案說明文件（本檔案）
```

---

## 🚀 本地開發與預覽

由於本專案完全由 Vanilla HTML/CSS/JS 構成，您不需要安裝 node_modules 或進行任何建置打包！

1. **直接開啟**：在您的電腦上，直接用瀏覽器按兩下開啟 `index.html` 即可。
2. **使用本地伺服器（推薦）**：
   如果您安裝了 VS Code，可以使用 Live Server 插件開啟，或者在終端機中執行：
   ```bash
   # 使用 Python 啟動本機伺服器
   python -m http.server 8000
   ```
   接著在瀏覽器中輸入 `http://localhost:8000` 即可預覽。

---

## 🛠️ 技術棧說明
- **核心結構**：HTML5 Semantic elements
- **樣式引擎**：Tailwind CSS (透過 CDN)
- **圖標支援**：FontAwesome 6.4.0
- **數據載入**：GitHub REST API (Vanilla JS async/await)
- **字體**：Google Fonts - Outfit

---

## 📝 授權協議
本專案採用 [MIT License](LICENSE) 授權。歡迎隨時 Fork 並修改成您個人的專屬展示頁面！

---
*Created with ❤️ by Antigravity Agent.*
