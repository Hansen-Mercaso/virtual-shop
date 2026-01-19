# 虚拟商品售卖网站 - API接口设计文档

## 1. 接口规范

### 1.1 基本信息
| 项目 | 值 |
|------|-----|
| 基础路径 | `/api` |
| 协议 | HTTPS |
| 数据格式 | JSON |
| 字符编码 | UTF-8 |

### 1.2 请求规范

#### 请求头
| Header | 必填 | 说明 |
|--------|------|------|
| Content-Type | 是 | application/json |
| Authorization | 后台接口 | Bearer {token} |

### 1.3 响应规范

#### 统一响应格式
```json
{
  "code": 200,
  "message": "success",
  "data": {}
}
```

#### 响应码说明
| Code | 说明 |
|------|------|
| 200 | 成功 |
| 400 | 请求参数错误 |
| 401 | 未授权/Token过期 |
| 403 | 无权限 |
| 404 | 资源不存在 |
| 500 | 服务器错误 |

#### 分页响应格式
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "list": [],
    "total": 100,
    "page": 1,
    "pageSize": 10,
    "totalPages": 10
  }
}
```

---

## 2. 前台接口

### 2.1 首页接口

#### 2.1.1 获取轮播图列表
```
GET /api/frontend/banners
```

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": [
    {
      "id": 1,
      "title": "新品上线",
      "imageUrl": "https://xxx.com/banner1.jpg",
      "linkUrl": "/product/1"
    }
  ]
}
```

---

#### 2.1.2 获取热门商品
```
GET /api/frontend/products/hot
```

**请求参数:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| limit | Integer | 否 | 数量限制，默认8 |

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": [
    {
      "id": 1,
      "name": "Steam充值卡50元",
      "coverImage": "https://xxx.com/product1.jpg",
      "price": 48.00,
      "originalPrice": 50.00,
      "salesCount": 1234,
      "stockCount": 100
    }
  ]
}
```

---

### 2.2 分类接口

#### 2.2.1 获取分类列表
```
GET /api/frontend/categories
```

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": [
    {
      "id": 1,
      "name": "游戏点卡",
      "icon": "https://xxx.com/icon1.png"
    },
    {
      "id": 2,
      "name": "软件激活码",
      "icon": "https://xxx.com/icon2.png"
    }
  ]
}
```

---

#### 2.2.2 获取分类下商品列表
```
GET /api/frontend/categories/{categoryId}/products
```

**路径参数:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| categoryId | Long | 是 | 分类ID |

**请求参数:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| page | Integer | 否 | 页码，默认1 |
| pageSize | Integer | 否 | 每页数量，默认12 |
| sort | String | 否 | 排序: price_asc, price_desc, sales_desc |

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "name": "Steam充值卡50元",
        "coverImage": "https://xxx.com/product1.jpg",
        "price": 48.00,
        "originalPrice": 50.00,
        "salesCount": 1234,
        "stockCount": 100
      }
    ],
    "total": 50,
    "page": 1,
    "pageSize": 12,
    "totalPages": 5
  }
}
```

---

### 2.3 商品接口

#### 2.3.1 搜索商品
```
GET /api/frontend/products/search
```

**请求参数:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| keyword | String | 是 | 搜索关键词 |
| page | Integer | 否 | 页码，默认1 |
| pageSize | Integer | 否 | 每页数量，默认12 |
| sort | String | 否 | 排序: price_asc, price_desc, sales_desc |

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "name": "Steam充值卡50元",
        "coverImage": "https://xxx.com/product1.jpg",
        "price": 48.00,
        "originalPrice": 50.00,
        "salesCount": 1234,
        "stockCount": 100
      }
    ],
    "total": 10,
    "page": 1,
    "pageSize": 12,
    "totalPages": 1
  }
}
```

---

#### 2.3.2 获取商品详情
```
GET /api/frontend/products/{productId}
```

**路径参数:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| productId | Long | 是 | 商品ID |

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "id": 1,
    "categoryId": 1,
    "categoryName": "游戏点卡",
    "name": "Steam充值卡50元",
    "description": "Steam钱包充值卡，即买即用...",
    "coverImage": "https://xxx.com/product1.jpg",
    "images": [
      "https://xxx.com/product1.jpg",
      "https://xxx.com/product1-detail.jpg"
    ],
    "price": 48.00,
    "originalPrice": 50.00,
    "salesCount": 1234,
    "stockCount": 100
  }
}
```

---

### 2.4 订单接口

#### 2.4.1 创建订单
```
POST /api/frontend/orders
```

**请求体:**
```json
{
  "productId": 1,
  "quantity": 2
}
```

**请求参数说明:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| productId | Long | 是 | 商品ID |
| quantity | Integer | 是 | 购买数量 |

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "orderNo": "VS202601191025301234",
    "productName": "Steam充值卡50元",
    "quantity": 2,
    "unitPrice": 48.00,
    "totalAmount": 96.00,
    "payUrl": "https://openapi.alipay.com/gateway.do?..."
  }
}
```

---

#### 2.4.2 查询订单
```
GET /api/frontend/orders/{orderNo}
```

**路径参数:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderNo | String | 是 | 订单号 |

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "orderNo": "VS202601191025301234",
    "productName": "Steam充值卡50元",
    "quantity": 2,
    "unitPrice": 48.00,
    "totalAmount": 96.00,
    "status": 1,
    "statusText": "已支付",
    "paidAt": "2026-01-19 10:30:00",
    "cardKeys": [
      {
        "cardCode": "STEAM-XXXX-XXXX-XXXX"
      },
      {
        "cardCode": "STEAM-YYYY-YYYY-YYYY"
      }
    ],
    "createdAt": "2026-01-19 10:25:00"
  }
}
```

---

### 2.5 支付接口

#### 2.5.1 支付宝异步通知
```
POST /api/pay/alipay/notify
```

**说明:** 此接口由支付宝服务器调用，用于接收支付结果通知。

**请求参数:** 支付宝标准异步通知参数

**响应:** 成功返回 `success`，失败返回 `fail`

---

#### 2.5.2 支付宝同步回调
```
GET /api/pay/alipay/return
```

**说明:** 用户支付完成后，支付宝会重定向到此地址。

**处理逻辑:** 验证签名后重定向到前端支付成功页面。

---

## 3. 后台管理接口

### 3.1 认证接口

#### 3.1.1 管理员登录
```
POST /api/admin/login
```

**请求体:**
```json
{
  "username": "admin",
  "password": "admin123"
}
```

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expireTime": "2026-01-20 10:00:00",
    "adminInfo": {
      "id": 1,
      "username": "admin",
      "nickname": "系统管理员"
    }
  }
}
```

---

#### 3.1.2 获取当前管理员信息
```
GET /api/admin/info
```

**请求头:** Authorization: Bearer {token}

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "id": 1,
    "username": "admin",
    "nickname": "系统管理员"
  }
}
```

---

#### 3.1.3 退出登录
```
POST /api/admin/logout
```

**请求头:** Authorization: Bearer {token}

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": null
}
```

---

### 3.2 仪表盘接口

#### 3.2.1 获取统计数据
```
GET /api/admin/dashboard/stats
```

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "todaySales": 1234.56,
    "todayOrders": 50,
    "totalProducts": 100,
    "totalOrders": 5000,
    "weekSales": [
      { "date": "01-13", "amount": 1000 },
      { "date": "01-14", "amount": 1200 },
      { "date": "01-15", "amount": 800 },
      { "date": "01-16", "amount": 1500 },
      { "date": "01-17", "amount": 1100 },
      { "date": "01-18", "amount": 900 },
      { "date": "01-19", "amount": 1234.56 }
    ]
  }
}
```

---

#### 3.2.2 获取近期订单
```
GET /api/admin/dashboard/recent-orders
```

**请求参数:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| limit | Integer | 否 | 数量限制，默认10 |

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": [
    {
      "orderNo": "VS202601191025301234",
      "productName": "Steam充值卡50元",
      "totalAmount": 96.00,
      "status": 1,
      "statusText": "已支付",
      "createdAt": "2026-01-19 10:25:00"
    }
  ]
}
```

---

### 3.3 分类管理接口

#### 3.3.1 获取分类列表
```
GET /api/admin/categories
```

**请求参数:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| page | Integer | 否 | 页码，默认1 |
| pageSize | Integer | 否 | 每页数量，默认10 |

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "name": "游戏点卡",
        "icon": "https://xxx.com/icon1.png",
        "sortOrder": 1,
        "status": 1,
        "productCount": 25,
        "createdAt": "2026-01-01 10:00:00"
      }
    ],
    "total": 5,
    "page": 1,
    "pageSize": 10,
    "totalPages": 1
  }
}
```

---

#### 3.3.2 获取分类详情
```
GET /api/admin/categories/{id}
```

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "id": 1,
    "name": "游戏点卡",
    "icon": "https://xxx.com/icon1.png",
    "sortOrder": 1,
    "status": 1
  }
}
```

---

#### 3.3.3 新增分类
```
POST /api/admin/categories
```

**请求体:**
```json
{
  "name": "游戏点卡",
  "icon": "https://xxx.com/icon1.png",
  "sortOrder": 1,
  "status": 1
}
```

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "id": 1
  }
}
```

---

#### 3.3.4 更新分类
```
PUT /api/admin/categories/{id}
```

**请求体:**
```json
{
  "name": "游戏点卡",
  "icon": "https://xxx.com/icon1.png",
  "sortOrder": 1,
  "status": 1
}
```

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": null
}
```

---

#### 3.3.5 删除分类
```
DELETE /api/admin/categories/{id}
```

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": null
}
```

**错误响应:**
```json
{
  "code": 400,
  "message": "该分类下存在商品，无法删除",
  "data": null
}
```

---

### 3.4 商品管理接口

#### 3.4.1 获取商品列表
```
GET /api/admin/products
```

**请求参数:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| page | Integer | 否 | 页码，默认1 |
| pageSize | Integer | 否 | 每页数量，默认10 |
| categoryId | Long | 否 | 分类ID筛选 |
| keyword | String | 否 | 商品名称搜索 |
| status | Integer | 否 | 状态筛选 |

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "categoryId": 1,
        "categoryName": "游戏点卡",
        "name": "Steam充值卡50元",
        "coverImage": "https://xxx.com/product1.jpg",
        "price": 48.00,
        "originalPrice": 50.00,
        "salesCount": 1234,
        "stockCount": 100,
        "isHot": true,
        "status": 1,
        "createdAt": "2026-01-01 10:00:00"
      }
    ],
    "total": 50,
    "page": 1,
    "pageSize": 10,
    "totalPages": 5
  }
}
```

---

#### 3.4.2 获取商品详情
```
GET /api/admin/products/{id}
```

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "id": 1,
    "categoryId": 1,
    "name": "Steam充值卡50元",
    "description": "Steam钱包充值卡，即买即用...",
    "coverImage": "https://xxx.com/product1.jpg",
    "images": [
      "https://xxx.com/product1.jpg",
      "https://xxx.com/product1-detail.jpg"
    ],
    "price": 48.00,
    "originalPrice": 50.00,
    "isHot": true,
    "status": 1
  }
}
```

---

#### 3.4.3 新增商品
```
POST /api/admin/products
```

**请求体:**
```json
{
  "categoryId": 1,
  "name": "Steam充值卡50元",
  "description": "Steam钱包充值卡，即买即用...",
  "coverImage": "https://xxx.com/product1.jpg",
  "images": ["https://xxx.com/product1.jpg", "https://xxx.com/product1-detail.jpg"],
  "price": 48.00,
  "originalPrice": 50.00,
  "isHot": true,
  "status": 1
}
```

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "id": 1
  }
}
```

---

#### 3.4.4 更新商品
```
PUT /api/admin/products/{id}
```

**请求体:**
```json
{
  "categoryId": 1,
  "name": "Steam充值卡50元",
  "description": "Steam钱包充值卡，即买即用...",
  "coverImage": "https://xxx.com/product1.jpg",
  "images": ["https://xxx.com/product1.jpg", "https://xxx.com/product1-detail.jpg"],
  "price": 48.00,
  "originalPrice": 50.00,
  "isHot": true,
  "status": 1
}
```

---

#### 3.4.5 删除商品
```
DELETE /api/admin/products/{id}
```

---

#### 3.4.6 更新商品状态
```
PATCH /api/admin/products/{id}/status
```

**请求体:**
```json
{
  "status": 0
}
```

---

### 3.5 卡密管理接口

#### 3.5.1 获取卡密列表
```
GET /api/admin/cardkeys
```

**请求参数:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| page | Integer | 否 | 页码，默认1 |
| pageSize | Integer | 否 | 每页数量，默认10 |
| productId | Long | 否 | 商品ID筛选 |
| status | Integer | 否 | 状态筛选: 0-未售, 1-已锁定, 2-已售 |

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "productId": 1,
        "productName": "Steam充值卡50元",
        "cardCode": "STEAM-XXXX-XXXX-XXXX",
        "status": 0,
        "statusText": "未售",
        "orderNo": null,
        "soldAt": null,
        "createdAt": "2026-01-01 10:00:00"
      }
    ],
    "total": 100,
    "page": 1,
    "pageSize": 10,
    "totalPages": 10
  }
}
```

---

#### 3.5.2 单个添加卡密
```
POST /api/admin/cardkeys
```

**请求体:**
```json
{
  "productId": 1,
  "cardCode": "STEAM-XXXX-XXXX-XXXX"
}
```

---

#### 3.5.3 批量添加卡密
```
POST /api/admin/cardkeys/batch
```

**请求体:**
```json
{
  "productId": 1,
  "cardCodes": [
    "STEAM-XXXX-XXXX-XXXX",
    "STEAM-YYYY-YYYY-YYYY",
    "STEAM-ZZZZ-ZZZZ-ZZZZ"
  ]
}
```

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "successCount": 3,
    "failCount": 0
  }
}
```

---

#### 3.5.4 删除卡密
```
DELETE /api/admin/cardkeys/{id}
```

**注意:** 只能删除未售状态的卡密。

---

### 3.6 订单管理接口

#### 3.6.1 获取订单列表
```
GET /api/admin/orders
```

**请求参数:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| page | Integer | 否 | 页码，默认1 |
| pageSize | Integer | 否 | 每页数量，默认10 |
| orderNo | String | 否 | 订单号搜索 |
| status | Integer | 否 | 状态筛选 |
| startDate | String | 否 | 开始日期 |
| endDate | String | 否 | 结束日期 |

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "orderNo": "VS202601191025301234",
        "productId": 1,
        "productName": "Steam充值卡50元",
        "quantity": 2,
        "unitPrice": 48.00,
        "totalAmount": 96.00,
        "status": 1,
        "statusText": "已支付",
        "paidAt": "2026-01-19 10:30:00",
        "createdAt": "2026-01-19 10:25:00"
      }
    ],
    "total": 500,
    "page": 1,
    "pageSize": 10,
    "totalPages": 50
  }
}
```

---

#### 3.6.2 获取订单详情
```
GET /api/admin/orders/{id}
```

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "id": 1,
    "orderNo": "VS202601191025301234",
    "productId": 1,
    "productName": "Steam充值卡50元",
    "quantity": 2,
    "unitPrice": 48.00,
    "totalAmount": 96.00,
    "status": 1,
    "statusText": "已支付",
    "paidAt": "2026-01-19 10:30:00",
    "alipayTradeNo": "2026011922001234567890",
    "cardKeys": [
      {
        "id": 1,
        "cardCode": "STEAM-XXXX-XXXX-XXXX"
      },
      {
        "id": 2,
        "cardCode": "STEAM-YYYY-YYYY-YYYY"
      }
    ],
    "createdAt": "2026-01-19 10:25:00"
  }
}
```

---

### 3.7 轮播图管理接口

#### 3.7.1 获取轮播图列表
```
GET /api/admin/banners
```

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": [
    {
      "id": 1,
      "title": "新品上线",
      "imageUrl": "https://xxx.com/banner1.jpg",
      "linkUrl": "/product/1",
      "sortOrder": 1,
      "status": 1
    }
  ]
}
```

---

#### 3.7.2 新增轮播图
```
POST /api/admin/banners
```

**请求体:**
```json
{
  "title": "新品上线",
  "imageUrl": "https://xxx.com/banner1.jpg",
  "linkUrl": "/product/1",
  "sortOrder": 1,
  "status": 1
}
```

---

#### 3.7.3 更新轮播图
```
PUT /api/admin/banners/{id}
```

---

#### 3.7.4 删除轮播图
```
DELETE /api/admin/banners/{id}
```

---

### 3.8 文件上传接口

#### 3.8.1 上传图片
```
POST /api/admin/upload/image
```

**请求:** multipart/form-data

**参数:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| file | File | 是 | 图片文件 |

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "url": "https://your-domain.com/uploads/2026/01/19/xxx.jpg"
  }
}
```

**说明:** 返回完整URL，可直接用于商品图片、轮播图等字段存储。

---

### 3.9 操作日志接口

#### 3.9.1 获取操作日志列表
```
GET /api/admin/logs
```

**请求参数:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| page | Integer | 否 | 页码，默认1 |
| pageSize | Integer | 否 | 每页数量，默认20 |
| adminId | Long | 否 | 管理员ID筛选 |
| action | String | 否 | 操作类型筛选 |
| targetType | String | 否 | 操作对象类型筛选 |
| startDate | String | 否 | 开始日期 (yyyy-MM-dd) |
| endDate | String | 否 | 结束日期 (yyyy-MM-dd) |

**响应示例:**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "adminId": 1,
        "adminUsername": "admin",
        "action": "CREATE_PRODUCT",
        "actionText": "创建商品",
        "targetType": "PRODUCT",
        "targetId": 5,
        "detail": "{\"name\": \"Steam充值卡50元\"}",
        "ip": "192.168.1.100",
        "createdAt": "2026-01-19 10:30:00"
      },
      {
        "id": 2,
        "adminId": 1,
        "adminUsername": "admin",
        "action": "LOGIN",
        "actionText": "登录",
        "targetType": null,
        "targetId": null,
        "detail": null,
        "ip": "192.168.1.100",
        "createdAt": "2026-01-19 09:00:00"
      }
    ],
    "total": 150,
    "page": 1,
    "pageSize": 20,
    "totalPages": 8
  }
}
```

**action 可选值:**
| action | actionText |
|--------|------------|
| LOGIN | 登录 |
| LOGOUT | 登出 |
| CREATE_PRODUCT | 创建商品 |
| UPDATE_PRODUCT | 更新商品 |
| DELETE_PRODUCT | 删除商品 |
| CREATE_CATEGORY | 创建分类 |
| UPDATE_CATEGORY | 更新分类 |
| DELETE_CATEGORY | 删除分类 |
| CREATE_CARDKEY | 添加卡密 |
| DELETE_CARDKEY | 删除卡密 |
| CREATE_BANNER | 创建轮播图 |
| UPDATE_BANNER | 更新轮播图 |
| DELETE_BANNER | 删除轮播图 |

**targetType 可选值:**
- PRODUCT
- CATEGORY
- CARDKEY
- BANNER
- ORDER

---

## 4. 错误码定义

| 错误码 | 说明 |
|--------|------|
| 10001 | 用户名或密码错误 |
| 10002 | Token已过期 |
| 10003 | 无效的Token |
| 20001 | 商品不存在 |
| 20002 | 商品已下架 |
| 20003 | 库存不足 |
| 30001 | 订单不存在 |
| 30002 | 订单已关闭 |
| 30003 | 订单已支付 |
| 40001 | 支付签名验证失败 |
| 40002 | 支付回调处理失败 |
| 50001 | 分类不存在 |
| 50002 | 分类下存在商品，无法删除 |
| 60001 | 卡密不存在 |
| 60002 | 卡密已售出，无法删除 |

---

## 文档信息
| 项目 | 内容 |
|------|------|
| 文档版本 | v1.2 |
| 创建日期 | 2026-01-19 |
| 最后更新 | 2026-01-19 |
| 更新说明 | v1.2: 统一订单号格式为VS前缀、补充轮播图title字段、上传接口返回完整URL |
