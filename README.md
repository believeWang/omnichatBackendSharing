# 📝 Slidev 簡報集合

這是一個使用 [Slidev](https://github.com/slidevjs/slidev) 構建的技術簡報集合，主要專注於 Java 生態系和現代開發技術。

## 🎯 簡報列表

### [JCConf 2025 議程簡介](./slides.md)
**主要簡報** - JCConf 2025 完整技術分享
- ☕ Java 25 新特性深度解析 (Vector API, Compact Object Headers, Primitive Pattern Matching)
- 🏗️ Kotlin 漸進式導入策略 (三階段遷移)
- 🤖 AI 輔助老舊專案現代化重構
- ⚡ k6 效能測試與 JMeter 比較分析
- 🚀 JVM AI 工作負載優化與 GC 調校
- 💡 Claude Code 開發心得與最佳實務

### [Slidev 匯入範例](./pages/imported-slides.md)
**技術參考** - Slidev 多檔案組織示範
- 📁 多檔案簡報結構設計
- 🔗 src 屬性使用方法
- 📖 官方文件範例

## 🚀 快速開始

### 安裝與運行
```bash
# 安裝依賴
npm install

# 開發模式 (主簡報)
npm run dev

# 直接運行 JCConf 2025 簡報
npx slidev slides.md --open

# 構建靜態檔案
npm run build

# 匯出 PDF
npm run export
```

### 本地預覽
啟動後訪問 <http://localhost:3030> 即可預覽簡報

## 🛠️ 技術架構

- **框架**: [Slidev](https://sli.dev/) - 為開發者打造的簡報工具
- **UI**: Vue 3 + TypeScript
- **樣式**: UnoCSS + TailwindCSS
- **主題**: Seriph (可客製化)

## 📚 學習資源

- [Slidev 官方文件](https://sli.dev/)
- [語法指南](https://sli.dev/guide/syntax.html)
- [主題系統](https://sli.dev/themes/gallery.html)

## ✨ 特色功能

- 🎨 精美的漸層背景與動畫效果
- 📱 響應式設計，支援多種裝置
- ⌨️ 鍵盤快捷鍵導覽
- 🎯 演講者備註模式
- 📤 多格式匯出 (PDF, PNG, PPTX)
- 🔧 完全可客製化的主題

---

**🚀 Claude Code + Slidev = Vibe Sliding!!** 完美的開發體驗組合
