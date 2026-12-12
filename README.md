# Vue 2 圖示元件範例

這個範例以 [App.vue](src/App.vue) 的搜尋介面串起不同來源的圖示。可以從圖示清單往下讀，對照每個元件如何顯示單一圖示。

| 元件用途 | 清單 | 單一圖示 |
| --- | --- | --- |
| Font Awesome | [AppFontAwesomeIcons.vue](src/AppFontAwesomeIcons.vue) | [AppFontAwesomeIcon.vue](src/AppFontAwesomeIcon.vue) |
| Material Design Icons | [AppMaterialIcons.vue](src/AppMaterialIcons.vue) | [AppMaterialIcon.vue](src/AppMaterialIcon.vue) |
| 兩套清單共用的基底元件 | [AppIcons.vue](src/AppIcons.vue) | [AppIcon.vue](src/AppIcon.vue) |

[app-icons.js](src/app-icons.js)建立 Vue 實例並掛載到 `#app-icons`，同時註冊 `AppIconsApp` 元件。[package.json](package.json) 列出 Vue 2 與圖示套件，這份快照未定義開發伺服器或建置指令。

## 同一個圖示名稱，兩種搜尋寫法

用兩個示意輸入 `faCoffeeCup` 和 `Coffee Cup` 追蹤名稱轉換。兩套清單都繼承 [AppIcons.vue](src/AppIcons.vue)，但產生 `icon.name` 的方式不同。

| 來源 | 名稱轉換 | 完整匹配的搜尋字串 |
| --- | --- | --- |
| Font Awesome | `faCoffeeCup` → `fa-coffee-cup` → `coffee-cup` | `^coffee-cup$` |
| Material Icons | `Coffee Cup` → `coffee_cup` | `^coffee_cup$` |

`filteredIcons` 把搜尋字串傳給 [`new RegExp(search, 'i')`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/RegExp)，因此不區分大小寫。要同時匹配上面兩個示意名稱，可以試 `^coffee[-_]cup$`。這個例子用來驗證命名規則，不要求圖示套件真的收錄這兩個名稱。

本倉庫是 [FrontendMatter/vue-icons-demo-app](https://github.com/FrontendMatter/vue-icons-demo-app) 的 fork。
