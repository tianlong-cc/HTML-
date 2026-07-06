## 1. 架构设计

```mermaid
flowchart LR
    A["用户浏览器"] --> B["HTML/CSS/JS 单页应用"]
    B --> C["localStorage 本地存储"]
    B --> D["卡牌数据 (内置JSON)"]
```

## 2. 技术说明

- **前端**：纯 HTML5 + CSS3 + JavaScript (ES6+)，无需构建工具
- **样式**：原生 CSS，使用 CSS 变量管理主题色
- **存储**：localStorage 本地存储游戏进度
- **动画**：CSS3 动画 + JavaScript 控制
- **部署**：静态 HTML 文件，直接在 GitHub Pages 上托管

## 3. 文件结构

| 文件 | 用途 |
|------|------|
| index.html | 主页面，包含所有游戏界面 |
| style.css | 样式文件，包含所有视觉效果 |
| game.js | 游戏逻辑，数据管理，交互控制 |

## 4. 数据模型

### 4.1 卡牌数据结构

```javascript
{
  id: "sunwukong",
  name: "孙悟空",
  rarity: "legendary", // common, rare, epic, legendary
  price: 5000, // 直接购买价格
  sellPrice: 1000, // 出售价格
  description: "花果山水帘洞美猴王，齐天大圣",
  avatar: "🐒", // emoji头像
  element: "金"
}
```

### 4.2 卡包数据结构

```javascript
{
  id: "basic",
  name: "普通卡包",
  price: 100,
  cardCount: 3,
  rates: {
    common: 0.7,
    rare: 0.25,
    epic: 0.04,
    legendary: 0.01
  }
}
```

### 4.3 玩家数据结构

```javascript
{
  coins: 1000, // 金币
  cards: {
    "sunwukong": 2, // 卡牌ID: 数量
    "zhubajie": 1
  }
}
```

## 5. 核心功能模块

### 5.1 游戏状态管理
- 初始化/加载/保存游戏数据
- 金币增减
- 卡牌增删

### 5.2 抽卡系统
- 按稀有度概率随机抽取
- 抽取动画控制
- 结果展示

### 5.3 商店系统
- 卡包购买
- 卡牌直接购买
- 出售卡牌

### 5.4 UI 渲染
- 卡牌渲染
- 页面切换
- 动画效果
- 弹窗交互

## 6. 浏览器兼容性

- 支持现代浏览器 (Chrome, Firefox, Safari, Edge)
- 使用 ES6+ 语法
- CSS3 动画和 Flexbox 布局
