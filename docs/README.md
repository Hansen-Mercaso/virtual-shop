# 虚拟商品售卖网站 - 设计文档目录

## 项目概述

本项目是一个虚拟商品售卖网站，支持游客浏览和购买各类虚拟商品（游戏点卡、软件激活码、会员服务、数字内容等）。

**技术栈：**
- 前端：Vue 3 + Vite + Element Plus
- 后端：Spring Boot 3
- 数据库：PostgreSQL
- 支付：支付宝

---

## 设计文档清单

### 1. 需求文档
| 文档 | 路径 | 说明 |
|------|------|------|
| 需求规格说明书 | [01-需求规格说明书.md](./01-需求规格说明书.md) | 详细的功能需求、业务流程、非功能性需求 |

### 2. 技术设计文档
| 文档 | 路径 | 说明 |
|------|------|------|
| 技术架构设计 | [02-技术架构设计.md](./02-技术架构设计.md) | 系统架构图、前后端项目结构、安全设计、部署架构 |
| 数据库设计 | [03-数据库设计.md](./03-数据库设计.md) | ER图、数据表设计、完整建表SQL脚本 |
| API接口设计 | [04-API接口设计.md](./04-API接口设计.md) | RESTful API规范、前台/后台接口文档 |

### 3. UI设计效果图
| 页面 | 路径 | 说明 |
|------|------|------|
| 前台首页 | [ui-design/01-home.html](./ui-design/01-home.html) | 轮播图、分类导航、热门商品 |
| 商品详情页 | [ui-design/02-product-detail.html](./ui-design/02-product-detail.html) | 商品信息、数量选择、购买按钮 |
| 支付成功页 | [ui-design/03-pay-success.html](./ui-design/03-pay-success.html) | 订单信息、卡密展示、复制功能 |
| 订单查询页 | [ui-design/04-order-query.html](./ui-design/04-order-query.html) | 订单号查询、订单详情、卡密展示 |
| 后台登录页 | [ui-design/05-admin-login.html](./ui-design/05-admin-login.html) | 管理员登录界面 |
| 后台仪表盘 | [ui-design/06-admin-dashboard.html](./ui-design/06-admin-dashboard.html) | 数据统计、销售趋势、近期订单 |

---

## UI设计风格说明

### 设计理念
采用 **赛博霓虹 + 玻璃态设计（Cyberpunk Neon + Glassmorphism）** 风格，体现虚拟/数字商品的科技感和现代感。

### 设计特点
- **深色主题**：深蓝黑色背景，减少视觉疲劳
- **霓虹渐变**：青色(#00FFFF)、紫色(#a855f7)、粉色(#ec4899) 渐变配色
- **玻璃态效果**：半透明卡片、模糊背景
- **发光效果**：按钮、边框的霓虹发光
- **流畅动画**：悬停效果、页面过渡动画
- **等宽字体**：卡密使用 JetBrains Mono 字体，提升可读性

### 字体选择
- **标题字体**：Orbitron（科技感几何字体）
- **正文字体**：Noto Sans SC（思源黑体，中文支持）
- **代码字体**：JetBrains Mono（卡密、订单号）

### 色彩系统
```
--accent-cyan: #00FFFF    (主色-青色)
--accent-purple: #a855f7  (辅助色-紫色)
--accent-pink: #ec4899    (强调色-粉色)
--accent-green: #10b981   (成功状态)
--accent-yellow: #fbbf24  (警告状态)
--accent-red: #ef4444     (错误状态)
```

---

## 如何查看UI效果图

1. 使用浏览器直接打开 `docs/ui-design/` 目录下的 HTML 文件
2. 建议使用 Chrome、Firefox、Edge 等现代浏览器
3. 效果图之间有链接可以相互跳转

### 快速开始
```bash
# 使用 VS Code Live Server 或其他静态服务器打开
# 或直接双击 01-home.html 在浏览器中打开
```

---

## 下一步：开发阶段

设计文档完成后，可以开始项目开发：

### 前端开发
1. 使用 Vite 创建 Vue 3 项目
2. 安装 Element Plus、Vue Router、Pinia、Axios
3. 按照 UI 效果图实现页面
4. 按照 API 文档对接后端接口

### 后端开发
1. 使用 Spring Initializr 创建 Spring Boot 3 项目
2. 配置 PostgreSQL 数据库连接
3. 使用建表脚本创建数据表
4. 按照 API 文档实现接口
5. 集成支付宝支付 SDK

---

## 文档版本

| 版本 | 日期 | 说明 |
|------|------|------|
| v1.0 | 2026-01-19 | 初始设计文档完成 |

---

## 联系方式

如有问题，请联系项目负责人。
