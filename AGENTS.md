# AGENTS.md - PintreeNewTab 项目指南

## 项目概述

PintreeNewTab 是一个基于 WXT 框架的浏览器扩展项目，将浏览器书签转换为美观的导航页面。支持多语言（中/英/日/韩/俄/德），具有深色模式、书签管理、搜索等功能。

## 构建命令

```bash
# 开发模式
npm run dev              # Chrome 开发模式
npm run dev:firefox      # Firefox 开发模式

# 构建生产版本
npm run build            # 构建 Chrome 版本
npm run build:firefox    # 构建 Firefox 版本

# 打包扩展
npm run zip              # 打包 Chrome 扩展为 zip
npm run zip:firefox      # 打包 Firefox 扩展为 zip

# TypeScript 类型检查
npm run compile          # 运行 tsc --noEmit 进行类型检查

# 安装依赖
npm install              # 安装项目依赖
```

**注意**：项目没有配置测试框架，无测试命令。

## 项目结构

```
src/
├── assets/svg/          # SVG 静态资源
├── components/          # 可复用组件
├── entrypoints/
│   ├── background/      # 后台脚本（Service Worker）
│   ├── content/         # 内容脚本
│   └── page/            # 主页面（新标签页）
│       ├── config/      # 配置文件
│       ├── css/         # 样式文件
│       ├── js/          # 主逻辑
│       └── utils/       # 工具函数
```

## 技术栈

- **框架**: WXT v0.20+ (浏览器扩展开发框架)
- **样式**: Tailwind CSS + DaisyUI
- **语言**: JavaScript (ES6+) + TypeScript
- **存储**: IndexedDB + chrome.storage API
- **拖拽**: SortableJS

## 代码风格指南

### 文件命名

- JavaScript/TypeScript 文件: 小驼峰命名 (`index.js`, `utils.js`)
- CSS 文件: 小写加连字符 (`styles.css`, `index.css`)
- 常量导出使用 PascalCase: `IconsStr`, `SetUpStr`

### 导入规范

```javascript
// 1. 第三方库导入
import Sortable from 'sortablejs';

// 2. 项目内部模块导入（使用路径别名）
import { debounce, findInTree } from "@/entrypoints/page/utils/utils.js";
import db from "@/entrypoints/page/utils/IndexedDB.js";

// 3. 静态资源导入
import empty_svg from '/images/empty.svg';
import google_svg from '~/assets/svg/google.svg';
```

**路径别名说明**:
- `@/` - 指向 src 目录
- `~/` - 指向项目根目录
- `/` - 指向 public 目录

### 变量命名

```javascript
// 常量: 全大写下划线分隔
const BOOKMARK_LINK = "bookmark-link";

// 全局变量: 小驼峰，语义化命名
let firstLayer = null;
let BookmarkFolderActiveId = null;

// DOM 元素引用: 下划线后缀或描述性命名
const cardIcon = document.createElement('img');
const contextMenu = document.getElementById('context-menu');

// 私有/内部变量: 下划线前缀
let _defaultImageData;
const _browserRelatedHeaders = { ... };
```

### 函数定义

```javascript
// 使用函数声明定义主要功能函数
function renderBookmarks(data, path) { ... }

// 异步函数
async function fetchBookmarks() { ... }

// 工具函数使用箭头函数导出
export const debounce = (func, wait) => { ... };

// DOM 事件处理使用箭头函数
element.onclick = (e) => { ... };

// Promise 构造函数内部使用传统函数
return new Promise((resolve, reject) => { ... });
```

### 类定义

```javascript
// 类名使用 PascalCase
class IndexedDBHelper {
  constructor(dbName, version = 1) {
    this.dbName = dbName;
    this.version = version;
    this.db = null;
  }

  // 方法名使用小驼峰
  openDB(storeNames) { ... }
  
  // 私有方法可使用下划线前缀
  _internalMethod() { ... }
}
```

### 错误处理

```javascript
// 使用 Promise.catch 处理异步错误
fetchBookmarks()
  .then(data => { ... })
  .catch(error => console.error(`${browser.i18n.getMessage("errorLoadingBookmarks")}`, error));

// 使用 try-catch 处理同步代码
try {
  if (!isValidUrl(url)) return null;
  // ...
} catch (error) {
  resolve(null);
}

// 用户错误提示使用自定义函数
function MessageBoxError(message) {
  // 显示错误消息给用户
}

// 验证错误时更新 UI
if (websiteLink.value === "") {
  websiteLinkError.classList.remove('hidden');
  return;
}
```

### 注释规范

```javascript
// 单行注释: 使用中文说明功能
// 获取书签数据

/**
 * JSDoc 风格的多行注释
 * @param {string} url - 要获取图标的网站URL
 * @returns {Promise} - 解析为包含base64编码图标的对象
 */
async function fetchFaviconAsBase64(url) { ... }

// TODO 注释格式
// TODO: 实现书签拖拽到文件夹功能

// 注释掉的代码块保留原因说明
// if (data.CacheIcon) { ... }  // 暂时禁用图标缓存功能
```

### 样式规范

```html
<!-- 使用 Tailwind CSS + DaisyUI -->
<!-- 类名顺序: 布局 -> 尺寸 -> 间距 -> 外观 -> 状态 -->
<div class="flex flex-col border-r border-gray-200 dark:pintree-border-gray-800 bg-white px-4 h-full font-semibold dark:pintree-bg-gray-900">

<!-- 深色模式使用 dark: 前缀 -->
<!-- 自定义深色样式使用 pintree-* 前缀 -->
<div class="dark:pintree-bg-gray-900 dark:pintree-border-gray-800">
```

### Chrome API 使用

```javascript
// 使用 browser 或 chrome API
chrome.bookmarks.getTree((bookmarks) => { ... });
browser.storage.sync.get('key', (data) => { ... });
browser.storage.sync.set({ 'key': value });

// 国际化
browser.i18n.getMessage("messageKey")

// 扩展资源 URL
browser.runtime.getURL('/page.html')
```

### TypeScript 文件

```typescript
// 入口文件使用 defineBackground/defineContentScript
export default defineBackground(() => {
  OpenNewPage();
});

// 类型定义
// 使用 WXT 自动生成的类型，通过 .wxt/tsconfig.json 继承
```

## 最佳实践

1. **不要使用** `as any`、`@ts-ignore`、`@ts-expect-error` 抑制类型错误
2. **不要删除** 失败的测试来"通过"测试
3. **不要** 在修复 bug 时进行无关重构
4. **遵循** 项目现有的代码模式和风格
5. **使用** i18n 进行所有用户可见文本的国际化
6. **优先使用** 现有工具函数，避免重复造轮子

## 国际化 (i18n)

项目支持多语言，所有用户可见文本应使用 i18n:

```javascript
// 使用 browser.i18n.getMessage 获取翻译
const appName = browser.i18n.getMessage("appName");

// HTML 中使用特定类名
<span class="appName_i18n"></span>  // 自动填充翻译
```

## 数据存储

- **IndexedDB**: 用于存储图标缓存等大数据
- **chrome.storage.sync**: 用于存储用户设置

```javascript
// IndexedDB 使用
db.openDB(dbNames).then(() => { ... });
db.getData(IconsStr, id).then((data) => { ... });

// chrome.storage 使用
browser.storage.sync.get('key', (data) => { ... });
browser.storage.sync.set({ 'key': value });
```
