# 虚拟商品售卖网站 - 设计决策文档

> 本文档记录了设计审查过程中确认的所有决策，作为实现的依据。

## 1. 设计决策汇总

| 项目 | 决定 | 说明 |
|------|------|------|
| 商品图片 | 多图支持 | `cover_image`（封面）+ `images`（多图JSON数组，存完整URL） |
| 订单超时 | Redis + Redisson 延迟队列 | 15分钟未支付自动关闭订单并释放卡密 |
| 图片存储 | 本地存储（开发） | 部署时切换云存储（云服务商待定） |
| 支付宝环境 | 沙箱环境（开发） | 开发完成后切换正式账户 |
| 前端适配 | 仅 PC 端 | 不做移动端响应式适配 |
| 管理员权限 | 单一管理员 | 无多角色权限系统 |
| 卡密存储 | AES-256-GCM 加密 | Base64(IV + 密文 + Tag) 格式存储 |
| 下单验证码 | 暂不需要 | 后续根据情况添加 |
| 操作日志 | 需要 | 记录管理员关键操作 |
| 订单表设计 | 实现计划版本 | 通过 order_item 关联商品，支持将来多商品 |
| 订单号格式 | VS + 时间戳 + 随机数 | 格式：VS202601191030451234（20位） |
| images字段 | JSON数组存完整URL | 示例：["https://cdn.xxx.com/products/xxx.jpg"] |
| 库存字段 | 冗余字段 | 添加/删除卡密、支付成功时更新 |
| 前端主题 | Cyberpunk UI | 霓虹色系 + 深色背景，详见 `05-前端主题设计.md` |

---

## 2. 数据库设计更新

### 2.1 字段命名统一

| 表 | 原字段 | 统一后字段 |
|-----|--------|-----------|
| product | image_url | cover_image, images |
| card_key | card_code | card_content |
| order | "order" | orders |

### 2.2 新增表：管理员操作日志 (admin_log)

```sql
CREATE TABLE admin_log (
    id BIGSERIAL PRIMARY KEY,
    admin_id BIGINT NOT NULL,
    admin_username VARCHAR(50) NOT NULL,
    action VARCHAR(50) NOT NULL,
    target_type VARCHAR(50),
    target_id BIGINT,
    detail TEXT,
    ip VARCHAR(50),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_admin_log_admin ON admin_log(admin_id);
CREATE INDEX idx_admin_log_action ON admin_log(action);
CREATE INDEX idx_admin_log_created ON admin_log(created_at);
```

**字段说明：**
| 字段 | 类型 | 说明 |
|------|------|------|
| id | BIGSERIAL | 主键 |
| admin_id | BIGINT | 管理员ID |
| admin_username | VARCHAR(50) | 管理员用户名（冗余） |
| action | VARCHAR(50) | 操作类型：LOGIN, CREATE, UPDATE, DELETE |
| target_type | VARCHAR(50) | 操作对象类型：PRODUCT, CATEGORY, ORDER, CARDKEY, BANNER |
| target_id | BIGINT | 操作对象ID |
| detail | TEXT | 操作详情（JSON格式） |
| ip | VARCHAR(50) | 操作IP地址 |
| created_at | TIMESTAMP | 操作时间 |

---

## 3. 技术栈更新

### 3.1 新增依赖

**后端新增：**
```kotlin
// build.gradle.kts 新增依赖

// Redis
implementation("org.springframework.boot:spring-boot-starter-data-redis")

// Redisson（延迟队列）
implementation("org.redisson:redisson-spring-boot-starter:3.25.0")
```

### 3.2 配置更新

**application.yml 新增：**
```yaml
# Redis Configuration
spring:
  data:
    redis:
      host: localhost
      port: 6379
      password:
      database: 0

# Redisson Configuration
redisson:
  single-server-config:
    address: redis://localhost:6379

# Card Key Encryption
cardkey:
  encryption:
    secret-key: your-32-char-aes-secret-key-here
```

---

## 4. 新增服务设计

### 4.1 卡密加解密服务 (CardKeyEncryptionService)

```java
public interface CardKeyEncryptionService {
    // 加密卡密
    String encrypt(String plainText);

    // 解密卡密
    String decrypt(String encryptedText);
}
```

**实现说明：**
- 算法：AES-256-GCM（认证加密，防篡改）
- IV：每次加密随机生成 12 字节
- 存储格式：Base64(IV[12] + 密文 + AuthTag[16])
- 密钥：从配置文件读取，32 字节（256 位）

**实现示例：**
```java
@Service
public class CardKeyEncryptionServiceImpl implements CardKeyEncryptionService {

    @Value("${cardkey.encryption.secret-key}")
    private String secretKey;

    private static final String ALGORITHM = "AES/GCM/NoPadding";
    private static final int IV_LENGTH = 12;
    private static final int TAG_LENGTH = 128;

    @Override
    public String encrypt(String plainText) {
        byte[] iv = new byte[IV_LENGTH];
        new SecureRandom().nextBytes(iv);

        SecretKeySpec keySpec = new SecretKeySpec(secretKey.getBytes(), "AES");
        GCMParameterSpec gcmSpec = new GCMParameterSpec(TAG_LENGTH, iv);

        Cipher cipher = Cipher.getInstance(ALGORITHM);
        cipher.init(Cipher.ENCRYPT_MODE, keySpec, gcmSpec);
        byte[] encrypted = cipher.doFinal(plainText.getBytes(StandardCharsets.UTF_8));

        byte[] combined = new byte[iv.length + encrypted.length];
        System.arraycopy(iv, 0, combined, 0, iv.length);
        System.arraycopy(encrypted, 0, combined, iv.length, encrypted.length);

        return Base64.getEncoder().encodeToString(combined);
    }

    @Override
    public String decrypt(String encryptedText) {
        byte[] combined = Base64.getDecoder().decode(encryptedText);

        byte[] iv = Arrays.copyOfRange(combined, 0, IV_LENGTH);
        byte[] encrypted = Arrays.copyOfRange(combined, IV_LENGTH, combined.length);

        SecretKeySpec keySpec = new SecretKeySpec(secretKey.getBytes(), "AES");
        GCMParameterSpec gcmSpec = new GCMParameterSpec(TAG_LENGTH, iv);

        Cipher cipher = Cipher.getInstance(ALGORITHM);
        cipher.init(Cipher.DECRYPT_MODE, keySpec, gcmSpec);
        byte[] decrypted = cipher.doFinal(encrypted);

        return new String(decrypted, StandardCharsets.UTF_8);
    }
}
```

### 4.2 订单超时服务 (OrderTimeoutService)

```java
public interface OrderTimeoutService {
    // 订单创建后，加入延迟队列
    void scheduleOrderTimeout(String orderNo, long delayMinutes);

    // 处理超时订单
    void handleTimeoutOrder(String orderNo);

    // 取消超时任务（支付成功后调用）
    void cancelTimeoutTask(String orderNo);
}
```

**流程说明：**
1. 创建订单 → 调用 `scheduleOrderTimeout(orderNo, 15)`
2. 15分钟后 → Redisson 触发 `handleTimeoutOrder(orderNo)`
3. 处理超时 → 检查订单状态，若未支付则关闭订单、释放卡密
4. 支付成功 → 调用 `cancelTimeoutTask(orderNo)` 取消任务

### 4.3 操作日志服务 (AdminLogService)

```java
public interface AdminLogService {
    // 记录操作日志
    void log(String action, String targetType, Long targetId, String detail);

    // 查询操作日志
    Page<AdminLog> findLogs(AdminLogQuery query, Pageable pageable);
}
```

**记录的操作类型：**
| action | 说明 |
|--------|------|
| LOGIN | 管理员登录 |
| LOGOUT | 管理员登出 |
| CREATE_PRODUCT | 创建商品 |
| UPDATE_PRODUCT | 更新商品 |
| DELETE_PRODUCT | 删除商品 |
| CREATE_CATEGORY | 创建分类 |
| UPDATE_CATEGORY | 更新分类 |
| DELETE_CATEGORY | 删除分类 |
| CREATE_CARDKEY | 添加卡密 |
| DELETE_CARDKEY | 删除卡密 |
| UPDATE_ORDER | 更新订单 |
| CREATE_BANNER | 创建轮播图 |
| UPDATE_BANNER | 更新轮播图 |
| DELETE_BANNER | 删除轮播图 |

---

## 5. 支付流程更新

```
用户点击购买
      │
      ▼
创建订单 + 锁定卡密
      │
      ├──────────────────────────┐
      ▼                          ▼
加入延迟队列              跳转支付宝支付
(15分钟后触发)                   │
      │                          │
      │                    支付成功？
      │                    /        \
      │                  是          否
      │                  │           │
      │                  ▼           │
      │            异步通知回调       │
      │                  │           │
      │                  ▼           │
      │         更新订单状态为已支付   │
      │         发放卡密（解密展示）   │
      │         取消超时任务          │
      │                              │
      ▼                              │
15分钟到期                           │
      │                              │
      ▼                              │
检查订单状态 ◄────────────────────────┘
      │
  未支付？
  /     \
是       否
│        │
▼        ▼
关闭订单   忽略
释放卡密
```

---

## 6. 部署提醒清单

部署到服务器时需要处理：

- [ ] **图片存储**：配置云存储服务（阿里云OSS/腾讯云COS/AWS S3等）
- [ ] **支付宝**：切换为正式环境账户
- [ ] **Redis**：配置生产环境 Redis 地址和密码
- [ ] **数据库**：配置生产环境 PostgreSQL
- [ ] **HTTPS**：配置 SSL 证书
- [ ] **域名**：配置支付回调域名

---

## 7. 文档信息

| 项目 | 内容 |
|------|------|
| 文档版本 | v1.1 |
| 创建日期 | 2026-01-19 |
| 最后更新 | 2026-01-19 |
| 更新说明 | 新增前端 Cyberpunk 主题设计 |
| 状态 | 已确认 |
