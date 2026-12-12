# Vue 2 圖示元件範例

這個範例以 [App.vue](src/App.vue) 的搜尋介面串起不同來源的圖示。可以從圖示清單往下讀，對照每個元件如何顯示單一圖示。

| 圖示來源 | 清單 | 單一圖示 |
| --- | --- | --- |
| Font Awesome | [AppFontAwesomeIcons.vue](src/AppFontAwesomeIcons.vue) | [AppFontAwesomeIcon.vue](src/AppFontAwesomeIcon.vue) |
| Material Design Icons | [AppMaterialIcons.vue](src/AppMaterialIcons.vue) | [AppMaterialIcon.vue](src/AppMaterialIcon.vue) |
| 應用程式圖示 | [AppIcons.vue](src/AppIcons.vue) | [AppIcon.vue](src/AppIcon.vue) |

[app-icons.js](src/app-icons.js) 收錄圖示定義。[package.json](package.json) 列出 Vue 2 與圖示套件，這份快照未定義開發伺服器或建置指令。

本倉庫是 [FrontendMatter/vue-icons-demo-app](https://github.com/FrontendMatter/vue-icons-demo-app) 的 fork。
