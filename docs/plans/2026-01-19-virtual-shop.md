# 虚拟商品售卖网站 Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a complete virtual goods selling website with guest purchasing, card key delivery on payment success, and admin management.

**Architecture:**
- Frontend SPA (Vue 3 + Vite + Element Plus) with two entry points: user-facing shop and admin panel
- Backend REST API (Spring Boot 3 + Spring Data JPA + PostgreSQL)
- Alipay payment integration with async/sync callbacks

**Tech Stack:**
- Frontend: Vue 3.4+, Vite 5+, Element Plus 2.4+, Pinia, Vue Router 4, Axios
- Backend: Spring Boot 3.2+, Spring Data JPA, Spring Security, PostgreSQL 15+, JWT, Redis + Redisson
- Build: **Gradle** (backend), npm/pnpm (frontend)

**Design Decisions:** See `docs/plans/2026-01-19-virtual-shop-design.md` for confirmed design decisions including:
- 商品多图支持、卡密AES加密、Redis延迟队列处理订单超时、操作日志记录等

---

## Phase 1: Project Initialization

### Task 1.1: Initialize Backend Project (Gradle)

**Files:**
- Create: `backend/build.gradle.kts`
- Create: `backend/settings.gradle.kts`
- Create: `backend/gradle.properties`
- Create: `backend/src/main/resources/application.yml`
- Create: `backend/src/main/java/com/virtualshop/VirtualShopApplication.java`

**Step 1: Create backend directory structure**

```bash
mkdir -p backend/src/main/java/com/virtualshop
mkdir -p backend/src/main/resources
mkdir -p backend/src/test/java/com/virtualshop
```

**Step 2: Initialize Gradle wrapper**

```bash
cd backend
gradle wrapper --gradle-version 8.5
```

Note: If gradle command is not available, download wrapper files manually or create them.

**Step 3: Create settings.gradle.kts**

```kotlin
rootProject.name = "virtualshop-backend"
```

**Step 4: Create build.gradle.kts**

```kotlin
plugins {
    java
    id("org.springframework.boot") version "3.2.1"
    id("io.spring.dependency-management") version "1.1.4"
}

group = "com.virtualshop"
version = "1.0.0"

java {
    sourceCompatibility = JavaVersion.VERSION_17
}

configurations {
    compileOnly {
        extendsFrom(configurations.annotationProcessor.get())
    }
}

repositories {
    mavenCentral()
}

dependencies {
    // Spring Boot Starters
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    implementation("org.springframework.boot:spring-boot-starter-security")
    implementation("org.springframework.boot:spring-boot-starter-validation")
    implementation("org.springframework.boot:spring-boot-starter-data-redis")

    // Database
    runtimeOnly("org.postgresql:postgresql")

    // Redis + Redisson (延迟队列)
    implementation("org.redisson:redisson-spring-boot-starter:3.25.0")

    // JWT
    implementation("io.jsonwebtoken:jjwt-api:0.12.3")
    runtimeOnly("io.jsonwebtoken:jjwt-impl:0.12.3")
    runtimeOnly("io.jsonwebtoken:jjwt-jackson:0.12.3")

    // Alipay SDK
    implementation("com.alipay.sdk:alipay-sdk-java:4.38.0.ALL")

    // Lombok
    compileOnly("org.projectlombok:lombok")
    annotationProcessor("org.projectlombok:lombok")

    // Test
    testImplementation("org.springframework.boot:spring-boot-starter-test")
    testImplementation("org.springframework.security:spring-security-test")
    testRuntimeOnly("com.h2database:h2")
}

tasks.withType<Test> {
    useJUnitPlatform()
}
```

**Step 5: Create gradle.properties**

```properties
org.gradle.daemon=true
org.gradle.parallel=true
org.gradle.caching=true
```

**Step 6: Create application.yml**

```yaml
spring:
  application:
    name: virtualshop-backend
  datasource:
    url: jdbc:postgresql://localhost:5432/virtualshop
    username: postgres
    password: postgres
    driver-class-name: org.postgresql.Driver
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: false
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect
        format_sql: true
  servlet:
    multipart:
      max-file-size: 10MB
      max-request-size: 10MB
  data:
    redis:
      host: localhost
      port: 6379
      password:
      database: 0

server:
  port: 8080

# JWT Configuration
jwt:
  secret: your-256-bit-secret-key-for-jwt-token-generation-min-32-chars
  expiration: 86400000

# Alipay Configuration (沙箱环境)
alipay:
  app-id: your-sandbox-app-id
  private-key: your-sandbox-private-key
  public-key: alipay-sandbox-public-key
  gateway: https://openapi-sandbox.dl.alipaydev.com/gateway.do
  notify-url: http://your-domain/api/pay/notify
  return-url: http://your-domain/pay-success

# File Upload (开发阶段本地存储)
upload:
  path: ./uploads
  url-prefix: /uploads

# Card Key Encryption
cardkey:
  encryption:
    secret-key: your-32-char-aes-secret-key-here

# Order Configuration
order:
  timeout-minutes: 15
```

**Step 7: Create main application class**

```java
package com.virtualshop;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class VirtualShopApplication {
    public static void main(String[] args) {
        SpringApplication.run(VirtualShopApplication.class, args);
    }
}
```

**Step 8: Verify project compiles**

Run: `cd backend && ./gradlew build -x test`
Expected: BUILD SUCCESSFUL

**Step 9: Commit**

```bash
git add backend/
git commit -m "feat: initialize Spring Boot 3 backend project with Gradle

- Add build.gradle.kts with Spring Boot 3.2, JPA, Security, JWT, Alipay SDK
- Add application.yml with database, JWT, Alipay config
- Add main application class

Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

### Task 1.2: Initialize Frontend Project

**Files:**
- Create: `frontend/package.json`
- Create: `frontend/vite.config.ts`
- Create: `frontend/src/main.ts`
- Create: `frontend/src/App.vue`

**Step 1: Create frontend with Vite**

```bash
cd C:/workspace/hansen/virtual-shop
npm create vite@latest frontend -- --template vue-ts
cd frontend
npm install
```

**Step 2: Install dependencies**

```bash
npm install element-plus @element-plus/icons-vue
npm install vue-router@4 pinia axios
npm install -D sass unplugin-vue-components unplugin-auto-import
```

**Step 3: Update vite.config.ts**

```typescript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import AutoImport from 'unplugin-auto-import/vite'
import Components from 'unplugin-vue-components/vite'
import { ElementPlusResolver } from 'unplugin-vue-components/resolvers'
import { fileURLToPath, URL } from 'node:url'

export default defineConfig({
  plugins: [
    vue(),
    AutoImport({
      resolvers: [ElementPlusResolver()],
    }),
    Components({
      resolvers: [ElementPlusResolver()],
    }),
  ],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url))
    }
  },
  server: {
    port: 5173,
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true
      }
    }
  }
})
```

**Step 4: Verify frontend runs**

Run: `npm run dev`
Expected: Server starts at http://localhost:5173

**Step 5: Commit**

```bash
git add frontend/
git commit -m "feat: initialize Vue 3 + Vite frontend project

- Create Vite project with Vue 3 + TypeScript template
- Add Element Plus, Vue Router, Pinia, Axios
- Configure auto-import and API proxy

Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

## Phase 2: Database & Entity Layer

### Task 2.1: Create Database Schema

**Files:**
- Create: `backend/src/main/resources/db/migration/V1__init_schema.sql`

**Step 1: Create migration directory**

```bash
mkdir -p backend/src/main/resources/db/migration
```

**Step 2: Create V1__init_schema.sql**

```sql
-- 分类表
CREATE TABLE IF NOT EXISTS category (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    icon VARCHAR(255),
    sort_order INT DEFAULT 0,
    status SMALLINT DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 商品表
CREATE TABLE IF NOT EXISTS product (
    id BIGSERIAL PRIMARY KEY,
    category_id BIGINT NOT NULL REFERENCES category(id),
    name VARCHAR(100) NOT NULL,
    description TEXT,
    cover_image VARCHAR(255),
    images TEXT,
    price DECIMAL(10,2) NOT NULL,
    original_price DECIMAL(10,2),
    stock INT DEFAULT 0,
    sales INT DEFAULT 0,
    status SMALLINT DEFAULT 1,
    is_hot BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 卡密表
CREATE TABLE IF NOT EXISTS card_key (
    id BIGSERIAL PRIMARY KEY,
    product_id BIGINT NOT NULL REFERENCES product(id),
    card_content TEXT NOT NULL,
    status SMALLINT DEFAULT 0,
    order_id BIGINT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    sold_at TIMESTAMP
);

-- 订单表
CREATE TABLE IF NOT EXISTS orders (
    id BIGSERIAL PRIMARY KEY,
    order_no VARCHAR(32) NOT NULL UNIQUE,
    total_amount DECIMAL(10,2) NOT NULL,
    pay_amount DECIMAL(10,2),
    status SMALLINT DEFAULT 0,
    buyer_email VARCHAR(100),
    buyer_contact VARCHAR(100),
    pay_time TIMESTAMP,
    trade_no VARCHAR(64),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 订单明细表
CREATE TABLE IF NOT EXISTS order_item (
    id BIGSERIAL PRIMARY KEY,
    order_id BIGINT NOT NULL REFERENCES orders(id),
    product_id BIGINT NOT NULL REFERENCES product(id),
    product_name VARCHAR(100) NOT NULL,
    product_price DECIMAL(10,2) NOT NULL,
    quantity INT NOT NULL DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 轮播图表
CREATE TABLE IF NOT EXISTS banner (
    id BIGSERIAL PRIMARY KEY,
    title VARCHAR(100),
    image_url VARCHAR(255) NOT NULL,
    link_url VARCHAR(255),
    sort_order INT DEFAULT 0,
    status SMALLINT DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 管理员表
CREATE TABLE IF NOT EXISTS admin (
    id BIGSERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    nickname VARCHAR(50),
    avatar VARCHAR(255),
    status SMALLINT DEFAULT 1,
    last_login_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 索引
CREATE INDEX IF NOT EXISTS idx_product_category ON product(category_id);
CREATE INDEX IF NOT EXISTS idx_product_status ON product(status);
CREATE INDEX IF NOT EXISTS idx_card_key_product ON card_key(product_id);
CREATE INDEX IF NOT EXISTS idx_card_key_status ON card_key(status);
CREATE INDEX IF NOT EXISTS idx_order_no ON orders(order_no);
CREATE INDEX IF NOT EXISTS idx_order_status ON orders(status);
CREATE INDEX IF NOT EXISTS idx_order_item_order ON order_item(order_id);

-- 管理员操作日志表
CREATE TABLE IF NOT EXISTS admin_log (
    id BIGSERIAL PRIMARY KEY,
    admin_id BIGINT NOT NULL,
    admin_username VARCHAR(50) NOT NULL,
    action VARCHAR(50) NOT NULL,
    target_type VARCHAR(50),
    target_id BIGINT,
    detail TEXT,
    ip VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_admin_log_admin ON admin_log(admin_id);
CREATE INDEX IF NOT EXISTS idx_admin_log_action ON admin_log(action);
CREATE INDEX IF NOT EXISTS idx_admin_log_created ON admin_log(created_at);

-- 初始管理员 (密码: admin123)
INSERT INTO admin (username, password, nickname)
VALUES ('admin', '$2a$10$N.zmdr9k7uOCQb376NoUnuTJ8iAt6Z5EHsM8lE9lBpwTTyU3VxqW6', '超级管理员')
ON CONFLICT (username) DO NOTHING;
```

**Step 3: Commit**

```bash
git add backend/src/main/resources/db/
git commit -m "feat: add database schema migration

- Create 8 tables: category, product, card_key, orders, order_item, banner, admin, admin_log
- Add indexes for performance
- Add default admin user

Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

### Task 2.2: Create JPA Entities

**Files:**
- Create: `backend/src/main/java/com/virtualshop/entity/Category.java`
- Create: `backend/src/main/java/com/virtualshop/entity/Product.java`
- Create: `backend/src/main/java/com/virtualshop/entity/CardKey.java`
- Create: `backend/src/main/java/com/virtualshop/entity/Order.java`
- Create: `backend/src/main/java/com/virtualshop/entity/OrderItem.java`
- Create: `backend/src/main/java/com/virtualshop/entity/Banner.java`
- Create: `backend/src/main/java/com/virtualshop/entity/Admin.java`
- Create: `backend/src/main/java/com/virtualshop/entity/AdminLog.java`

**Step 1: Create entity directory**

```bash
mkdir -p backend/src/main/java/com/virtualshop/entity
```

**Step 2: Create Category.java**

```java
package com.virtualshop.entity;

import jakarta.persistence.*;
import lombok.Data;
import java.time.LocalDateTime;

@Data
@Entity
@Table(name = "category")
public class Category {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 50)
    private String name;

    @Column(length = 255)
    private String icon;

    @Column(name = "sort_order")
    private Integer sortOrder = 0;

    private Short status = 1;

    @Column(name = "created_at")
    private LocalDateTime createdAt = LocalDateTime.now();

    @Column(name = "updated_at")
    private LocalDateTime updatedAt = LocalDateTime.now();
}
```

**Step 3: Create Product.java**

```java
package com.virtualshop.entity;

import jakarta.persistence.*;
import lombok.Data;
import java.math.BigDecimal;
import java.time.LocalDateTime;

@Data
@Entity
@Table(name = "product")
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "category_id", nullable = false)
    private Long categoryId;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "category_id", insertable = false, updatable = false)
    private Category category;

    @Column(nullable = false, length = 100)
    private String name;

    @Column(columnDefinition = "TEXT")
    private String description;

    @Column(name = "cover_image")
    private String coverImage;

    @Column(columnDefinition = "TEXT")
    private String images;

    @Column(nullable = false, precision = 10, scale = 2)
    private BigDecimal price;

    @Column(name = "original_price", precision = 10, scale = 2)
    private BigDecimal originalPrice;

    private Integer stock = 0;

    private Integer sales = 0;

    private Short status = 1;

    @Column(name = "is_hot")
    private Boolean isHot = false;

    @Column(name = "created_at")
    private LocalDateTime createdAt = LocalDateTime.now();

    @Column(name = "updated_at")
    private LocalDateTime updatedAt = LocalDateTime.now();
}
```

**Step 4: Create CardKey.java**

```java
package com.virtualshop.entity;

import jakarta.persistence.*;
import lombok.Data;
import java.time.LocalDateTime;

@Data
@Entity
@Table(name = "card_key")
public class CardKey {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "product_id", nullable = false)
    private Long productId;

    @Column(name = "card_content", nullable = false, columnDefinition = "TEXT")
    private String cardContent;

    // 0-未售出, 1-已锁定, 2-已售出
    private Short status = 0;

    @Column(name = "order_id")
    private Long orderId;

    @Column(name = "created_at")
    private LocalDateTime createdAt = LocalDateTime.now();

    @Column(name = "sold_at")
    private LocalDateTime soldAt;
}
```

**Step 5: Create Order.java**

```java
package com.virtualshop.entity;

import jakarta.persistence.*;
import lombok.Data;
import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.List;

@Data
@Entity
@Table(name = "orders")
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "order_no", nullable = false, unique = true, length = 32)
    private String orderNo;

    @Column(name = "total_amount", nullable = false, precision = 10, scale = 2)
    private BigDecimal totalAmount;

    @Column(name = "pay_amount", precision = 10, scale = 2)
    private BigDecimal payAmount;

    // 0-待支付, 1-已支付, 2-已关闭
    private Short status = 0;

    @Column(name = "buyer_email", length = 100)
    private String buyerEmail;

    @Column(name = "buyer_contact", length = 100)
    private String buyerContact;

    @Column(name = "pay_time")
    private LocalDateTime payTime;

    @Column(name = "trade_no", length = 64)
    private String tradeNo;

    @Column(name = "created_at")
    private LocalDateTime createdAt = LocalDateTime.now();

    @Column(name = "updated_at")
    private LocalDateTime updatedAt = LocalDateTime.now();

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL)
    private List<OrderItem> items;
}
```

**Step 6: Create OrderItem.java**

```java
package com.virtualshop.entity;

import jakarta.persistence.*;
import lombok.Data;
import java.math.BigDecimal;
import java.time.LocalDateTime;

@Data
@Entity
@Table(name = "order_item")
public class OrderItem {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "order_id", nullable = false)
    private Long orderId;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "order_id", insertable = false, updatable = false)
    private Order order;

    @Column(name = "product_id", nullable = false)
    private Long productId;

    @Column(name = "product_name", nullable = false, length = 100)
    private String productName;

    @Column(name = "product_price", nullable = false, precision = 10, scale = 2)
    private BigDecimal productPrice;

    @Column(nullable = false)
    private Integer quantity = 1;

    @Column(name = "created_at")
    private LocalDateTime createdAt = LocalDateTime.now();
}
```

**Step 7: Create Banner.java**

```java
package com.virtualshop.entity;

import jakarta.persistence.*;
import lombok.Data;
import java.time.LocalDateTime;

@Data
@Entity
@Table(name = "banner")
public class Banner {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(length = 100)
    private String title;

    @Column(name = "image_url", nullable = false)
    private String imageUrl;

    @Column(name = "link_url")
    private String linkUrl;

    @Column(name = "sort_order")
    private Integer sortOrder = 0;

    private Short status = 1;

    @Column(name = "created_at")
    private LocalDateTime createdAt = LocalDateTime.now();
}
```

**Step 8: Create Admin.java**

```java
package com.virtualshop.entity;

import jakarta.persistence.*;
import lombok.Data;
import java.time.LocalDateTime;

@Data
@Entity
@Table(name = "admin")
public class Admin {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 50)
    private String username;

    @Column(nullable = false)
    private String password;

    @Column(length = 50)
    private String nickname;

    private String avatar;

    private Short status = 1;

    @Column(name = "last_login_at")
    private LocalDateTime lastLoginAt;

    @Column(name = "created_at")
    private LocalDateTime createdAt = LocalDateTime.now();
}
```

**Step 9: Verify entities compile**

Run: `cd backend && ./gradlew compileJava`
Expected: BUILD SUCCESSFUL

**Step 10: Commit**

```bash
git add backend/src/main/java/com/virtualshop/entity/
git commit -m "feat: add JPA entities for all database tables

- Category, Product, CardKey entities
- Order, OrderItem entities with relationships
- Banner, Admin entities

Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

## Phase 3: Repository Layer

### Task 3.1: Create JPA Repositories

**Files:**
- Create: `backend/src/main/java/com/virtualshop/repository/CategoryRepository.java`
- Create: `backend/src/main/java/com/virtualshop/repository/ProductRepository.java`
- Create: `backend/src/main/java/com/virtualshop/repository/CardKeyRepository.java`
- Create: `backend/src/main/java/com/virtualshop/repository/OrderRepository.java`
- Create: `backend/src/main/java/com/virtualshop/repository/OrderItemRepository.java`
- Create: `backend/src/main/java/com/virtualshop/repository/BannerRepository.java`
- Create: `backend/src/main/java/com/virtualshop/repository/AdminRepository.java`

**Step 1: Create repository directory**

```bash
mkdir -p backend/src/main/java/com/virtualshop/repository
```

**Step 2: Create CategoryRepository.java**

```java
package com.virtualshop.repository;

import com.virtualshop.entity.Category;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.List;

public interface CategoryRepository extends JpaRepository<Category, Long> {
    List<Category> findByStatusOrderBySortOrderAsc(Short status);
}
```

**Step 3: Create ProductRepository.java**

```java
package com.virtualshop.repository;

import com.virtualshop.entity.Product;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import java.util.List;

public interface ProductRepository extends JpaRepository<Product, Long> {
    Page<Product> findByCategoryIdAndStatus(Long categoryId, Short status, Pageable pageable);
    Page<Product> findByStatus(Short status, Pageable pageable);
    List<Product> findByIsHotAndStatus(Boolean isHot, Short status);

    @Query("SELECT p FROM Product p WHERE p.status = :status AND (p.name LIKE %:keyword% OR p.description LIKE %:keyword%)")
    Page<Product> search(String keyword, Short status, Pageable pageable);
}
```

**Step 4: Create CardKeyRepository.java**

```java
package com.virtualshop.repository;

import com.virtualshop.entity.CardKey;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import java.util.List;

public interface CardKeyRepository extends JpaRepository<CardKey, Long> {
    List<CardKey> findByProductIdAndStatus(Long productId, Short status);
    List<CardKey> findByOrderId(Long orderId);
    long countByProductIdAndStatus(Long productId, Short status);

    @Modifying
    @Query("UPDATE CardKey c SET c.status = :status, c.orderId = :orderId, c.soldAt = CURRENT_TIMESTAMP WHERE c.id IN :ids")
    int updateStatusByIds(List<Long> ids, Short status, Long orderId);
}
```

**Step 5: Create OrderRepository.java**

```java
package com.virtualshop.repository;

import com.virtualshop.entity.Order;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.Optional;

public interface OrderRepository extends JpaRepository<Order, Long> {
    Optional<Order> findByOrderNo(String orderNo);
    Page<Order> findByStatus(Short status, Pageable pageable);
    Page<Order> findByBuyerEmailOrBuyerContact(String email, String contact, Pageable pageable);
}
```

**Step 6: Create OrderItemRepository.java**

```java
package com.virtualshop.repository;

import com.virtualshop.entity.OrderItem;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.List;

public interface OrderItemRepository extends JpaRepository<OrderItem, Long> {
    List<OrderItem> findByOrderId(Long orderId);
}
```

**Step 7: Create BannerRepository.java**

```java
package com.virtualshop.repository;

import com.virtualshop.entity.Banner;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.List;

public interface BannerRepository extends JpaRepository<Banner, Long> {
    List<Banner> findByStatusOrderBySortOrderAsc(Short status);
}
```

**Step 8: Create AdminRepository.java**

```java
package com.virtualshop.repository;

import com.virtualshop.entity.Admin;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.Optional;

public interface AdminRepository extends JpaRepository<Admin, Long> {
    Optional<Admin> findByUsername(String username);
}
```

**Step 9: Verify compile**

Run: `cd backend && ./gradlew compileJava`
Expected: BUILD SUCCESSFUL

**Step 10: Commit**

```bash
git add backend/src/main/java/com/virtualshop/repository/
git commit -m "feat: add JPA repositories with custom queries

Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

## Phase 4: Common Components

### Task 4.1: Create Common Response & Exception Handling

**Files:**
- Create: `backend/src/main/java/com/virtualshop/common/R.java`
- Create: `backend/src/main/java/com/virtualshop/common/ErrorCode.java`
- Create: `backend/src/main/java/com/virtualshop/exception/BusinessException.java`
- Create: `backend/src/main/java/com/virtualshop/exception/GlobalExceptionHandler.java`

### Task 4.2: Create JWT & Security Configuration

**Files:**
- Create: `backend/src/main/java/com/virtualshop/security/JwtUtils.java`
- Create: `backend/src/main/java/com/virtualshop/security/JwtAuthFilter.java`
- Create: `backend/src/main/java/com/virtualshop/config/SecurityConfig.java`

---

## Phase 5: Service Layer

### Task 5.1: Create Category Service

**Files:**
- Create: `backend/src/main/java/com/virtualshop/service/CategoryService.java`
- Test: `backend/src/test/java/com/virtualshop/service/CategoryServiceTest.java`

### Task 5.2: Create Product Service

**Files:**
- Create: `backend/src/main/java/com/virtualshop/service/ProductService.java`
- Test: `backend/src/test/java/com/virtualshop/service/ProductServiceTest.java`

### Task 5.3: Create Order Service

**Files:**
- Create: `backend/src/main/java/com/virtualshop/service/OrderService.java`
- Test: `backend/src/test/java/com/virtualshop/service/OrderServiceTest.java`

### Task 5.4: Create Payment Service (Alipay)

**Files:**
- Create: `backend/src/main/java/com/virtualshop/service/PaymentService.java`
- Test: `backend/src/test/java/com/virtualshop/service/PaymentServiceTest.java`

### Task 5.5: Create Card Key Encryption Service

**Files:**
- Create: `backend/src/main/java/com/virtualshop/service/CardKeyEncryptionService.java`
- Create: `backend/src/main/java/com/virtualshop/service/impl/CardKeyEncryptionServiceImpl.java`

**说明:** 使用 AES-256 加密卡密内容，密钥从配置读取。

### Task 5.6: Create Order Timeout Service (Redis + Redisson)

**Files:**
- Create: `backend/src/main/java/com/virtualshop/service/OrderTimeoutService.java`
- Create: `backend/src/main/java/com/virtualshop/service/impl/OrderTimeoutServiceImpl.java`
- Create: `backend/src/main/java/com/virtualshop/config/RedissonConfig.java`

**说明:** 使用 Redisson 延迟队列实现订单15分钟超时自动关闭。

### Task 5.7: Create Admin Log Service

**Files:**
- Create: `backend/src/main/java/com/virtualshop/service/AdminLogService.java`
- Create: `backend/src/main/java/com/virtualshop/service/impl/AdminLogServiceImpl.java`

**说明:** 记录管理员操作日志（登录、增删改等）。

---

## Phase 6: Controller Layer (API)

### Task 6.1: Create Frontend APIs

**Files:**
- Create: `backend/src/main/java/com/virtualshop/controller/BannerController.java`
- Create: `backend/src/main/java/com/virtualshop/controller/CategoryController.java`
- Create: `backend/src/main/java/com/virtualshop/controller/ProductController.java`
- Create: `backend/src/main/java/com/virtualshop/controller/OrderController.java`
- Create: `backend/src/main/java/com/virtualshop/controller/PayController.java`

### Task 6.2: Create Admin APIs

**Files:**
- Create: `backend/src/main/java/com/virtualshop/controller/admin/AdminAuthController.java`
- Create: `backend/src/main/java/com/virtualshop/controller/admin/AdminCategoryController.java`
- Create: `backend/src/main/java/com/virtualshop/controller/admin/AdminProductController.java`
- Create: `backend/src/main/java/com/virtualshop/controller/admin/AdminOrderController.java`
- Create: `backend/src/main/java/com/virtualshop/controller/admin/AdminCardKeyController.java`
- Create: `backend/src/main/java/com/virtualshop/controller/admin/AdminBannerController.java`
- Create: `backend/src/main/java/com/virtualshop/controller/admin/AdminDashboardController.java`

---

## Phase 7: Frontend - Common Setup

### Task 7.1: Setup Vue Router & Layouts

**Files:**
- Create: `frontend/src/router/index.ts`
- Create: `frontend/src/layouts/DefaultLayout.vue`
- Create: `frontend/src/layouts/AdminLayout.vue`

### Task 7.2: Setup Pinia Stores

**Files:**
- Create: `frontend/src/stores/app.ts`
- Create: `frontend/src/stores/admin.ts`

### Task 7.3: Setup API Client

**Files:**
- Create: `frontend/src/api/request.ts`
- Create: `frontend/src/api/index.ts`

### Task 7.4: Setup Global Styles (Cyberpunk Theme)

**Files:**
- Create: `frontend/src/styles/variables.scss`
- Create: `frontend/src/styles/global.scss`

---

## Phase 8: Frontend - User Pages

### Task 8.1: Create Home Page

**Files:**
- Create: `frontend/src/views/Home.vue`
- Create: `frontend/src/components/Banner.vue`
- Create: `frontend/src/components/CategoryNav.vue`
- Create: `frontend/src/components/ProductCard.vue`

### Task 8.2: Create Product Detail Page

**Files:**
- Create: `frontend/src/views/ProductDetail.vue`

### Task 8.3: Create Pay Success Page

**Files:**
- Create: `frontend/src/views/PaySuccess.vue`

### Task 8.4: Create Order Query Page

**Files:**
- Create: `frontend/src/views/OrderQuery.vue`

---

## Phase 9: Frontend - Admin Pages

### Task 9.1: Create Admin Login Page

**Files:**
- Create: `frontend/src/views/admin/Login.vue`

### Task 9.2: Create Admin Dashboard

**Files:**
- Create: `frontend/src/views/admin/Dashboard.vue`

### Task 9.3: Create Admin Category Management

**Files:**
- Create: `frontend/src/views/admin/Categories.vue`

### Task 9.4: Create Admin Product Management

**Files:**
- Create: `frontend/src/views/admin/Products.vue`

### Task 9.5: Create Admin Order Management

**Files:**
- Create: `frontend/src/views/admin/Orders.vue`

### Task 9.6: Create Admin CardKey Management

**Files:**
- Create: `frontend/src/views/admin/CardKeys.vue`

### Task 9.7: Create Admin Banner Management

**Files:**
- Create: `frontend/src/views/admin/Banners.vue`

---

## Phase 10: Integration & Testing

### Task 10.1: Integration Testing

**Steps:**
1. Run backend: `cd backend && ./gradlew bootRun`
2. Run frontend: `cd frontend && npm run dev`
3. Test all user flows
4. Test all admin flows

### Task 10.2: Fix Issues & Polish

**Steps:**
1. Fix any integration issues
2. Add loading states
3. Add error handling
4. Optimize performance

---

## Summary

| Phase | Tasks | Description |
|-------|-------|-------------|
| 1. Project Init | 2 | Backend (Gradle) + Frontend setup |
| 2. Database & Entity | 2 | Schema (8 tables) + JPA entities |
| 3. Repository | 1 | JPA repositories |
| 4. Common | 2 | Response, Security, JWT |
| 5. Service | 7 | Business logic + Encryption + Timeout + Logging |
| 6. Controller | 2 | REST APIs |
| 7. Frontend Common | 4 | Router, Store, API, Styles |
| 8. Frontend User | 4 | 4 user-facing pages |
| 9. Frontend Admin | 7 | 7 admin pages |
| 10. Integration | 2 | Testing & polish |

**Total: 33 tasks**

**新增内容（基于设计审查）：**
- Redis + Redisson 延迟队列（订单超时处理）
- 卡密 AES 加密存储
- 管理员操作日志记录
- admin_log 数据表

---

*Plan created using superpowers:writing-plans skill. Updated to use Gradle instead of Maven. Use superpowers:executing-plans or superpowers:subagent-driven-development to implement.*
