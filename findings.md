# Findings & Decisions

## Requirements

### 项目概述
虚拟商品售卖网站，支持游客浏览和购买各类虚拟商品（游戏点卡、软件激活码、会员服务、数字内容等）

### 技术栈
- **前端**: Vue 3 + Vite + Element Plus
- **后端**: Spring Boot 3
- **数据库**: PostgreSQL
- **支付**: 支付宝

### 前台用户端功能
1. **首页**
   - 轮播图展示
   - 热门商品推荐
   - 商品分类导航

2. **商品分类**
   - 按分类浏览商品列表
   - 分类筛选

3. **商品搜索**
   - 关键词搜索
   - 筛选排序（价格、销量等）

4. **商品详情**
   - 商品图片展示
   - 商品名称、描述、价格
   - 选择购买数量
   - 立即购买按钮

5. **支付流程**
   - 填写订单信息（数量）
   - 支付宝支付
   - 支付成功页显示卡密

6. **订单查询**
   - 输入订单号查询
   - 显示订单信息和卡密

### 后台管理端功能
1. **登录**
   - 管理员账号密码登录

2. **仪表盘**
   - 销售额统计
   - 订单数统计
   - 商品数统计
   - 近期订单列表

3. **分类管理**
   - 分类列表
   - 新增/编辑/删除分类

4. **商品管理**
   - 商品列表
   - 新增/编辑/删除商品
   - 商品上下架

5. **库存管理**
   - 卡密录入（批量/单个）
   - 库存查看
   - 已售/未售状态

6. **订单管理**
   - 订单列表
   - 订单详情
   - 订单状态管理

### 业务规则
- 游客可直接浏览和购买商品
- 不需要用户注册/登录
- 不需要购物车，单品直接购买
- 支付成功后自动发放卡密
- 卡密在支付成功页面直接显示
- 用户可通过订单号查询已购买的卡密

## Research Findings
<!-- 技术研究发现 -->
-

## Technical Decisions
| Decision | Rationale |
|----------|-----------|
| Element Plus | Vue 3 官方推荐，组件丰富，文档完善 |
| Vite | 更快的开发体验，Vue 3 推荐的构建工具 |
| Spring Boot 3 | Java 17+，最新稳定版本，性能优化 |
| PostgreSQL | 功能强大，支持JSON类型，适合复杂查询 |
| RESTful API | 前后端分离，标准化接口设计 |
| JWT认证 | 后台管理员认证，无状态，适合API |

## Issues Encountered
| Issue | Resolution |
|-------|------------|
|       |            |

## Resources
- Vue 3 官方文档: https://vuejs.org/
- Element Plus: https://element-plus.org/
- Spring Boot 3: https://spring.io/projects/spring-boot
- 支付宝开放平台: https://open.alipay.com/

## Visual/Browser Findings
<!-- 待UI设计时更新 -->
-

---
*Update this file after every 2 view/browser/search operations*
*This prevents visual information from being lost*
