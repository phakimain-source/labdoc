# Database Design Document
## The One-Time Shop (Sustainable Software Movement)
**รหัสเอกสาร:** OTS-DBD-2026  
**เวอร์ชัน:** 1.0.0  
**สถานะ:** Approved Baseline  
**ระบบจัดการฐานข้อมูล (RDBMS):** PostgreSQL 16+ / Redis 7+  
**วันที่:** 16 สิงหาคม 2026  

---

## 1. ภาพรวมสถาปัตยกรรมฐานข้อมูล (Architecture Overview)

ระบบ **The One-Time Shop** ใช้ฐานข้อมูลเชิงสัมพันธ์ **PostgreSQL (v16+)** เป็นระบบจัดเก็บข้อมูลหลัก (Primary Operational Datastore) เนื่องจากรองรับความถูกต้องตามมาตรฐาน ACID ขั้นสูง, ความปลอดภัยของข้อมูลธุรกรรมการเงิน, การสร้างดัชนีขั้นสูง (GIN/GiST สำหรับ Full-Text Search และ JSONB) และการเชื่อมต่อความสัมพันธ์ของข้อมูลที่ซับซ้อน

นอกจากนี้ ยังใช้ **Redis (v7+)** สำหรับ:
* การทำ Caching รายการซอฟต์แวร์คัดสรร และผลการคัดกรอง (Catalog & Multi-facet Filter Cache)
* Session Management และ Rate Limiting สำหรับ API
* การประมวลผลคำนวณเปรียบเทียบต้นทุนความคุ้มค่า (TCO Calculator Cache)

---

## 2. แผนภาพความสัมพันธ์ของข้อมูล (Entity-Relationship Diagram - ERD)

```mermaid
erDiagram
    USERS ||--o{ DEVELOPER_PROFILES : "has profile"
    USERS ||--o{ ORDERS : "places"
    USERS ||--o{ REVIEWS : "writes"
    USERS ||--o{ LICENSES : "owns"

    DEVELOPER_PROFILES ||--o{ APPS : "publishes"
    DEVELOPER_PROFILES ||--o{ PAYOUTS : "receives"

    CATEGORIES ||--o{ APP_CATEGORIES : "contains"
    APPS ||--o{ APP_CATEGORIES : "classified as"

    PLATFORMS ||--o{ APP_PLATFORMS : "supports"
    APPS ||--o{ APP_PLATFORMS : "runs on"

    APPS ||--o{ APP_BADGES : "awarded"
    GUARANTEE_BADGES ||--o{ APP_BADGES : "applied to"

    APPS ||--|| SUSTAINABLE_METRICS : "evaluated with"
    APPS ||--o{ PRICING_TIERS : "offers"
    APPS ||--o{ ADDONS_AND_SERVICES : "offers addons"
    APPS ||--o{ COMPARISON_BASELINES : "compared against"
    APPS ||--o{ REVIEWS : "receives"

    ORDERS ||--|{ ORDER_ITEMS : "contains"
    PRICING_TIERS ||--o{ ORDER_ITEMS : "purchased in"
    ADDONS_AND_SERVICES ||--o{ ORDER_ITEMS : "selected in"

    ORDER_ITEMS ||--o{ LICENSES : "generates"
    LICENSES ||--o{ LICENSE_ACTIVATIONS : "activated on"

    USERS {
        uuid id PK
        varchar email UK
        varchar password_hash
        varchar full_name
        varchar role "BUYER | DEVELOPER | ADMIN | AUDITOR"
        boolean is_active
        timestamp created_at
    }

    DEVELOPER_PROFILES {
        uuid id PK
        uuid user_id FK
        varchar display_name
        varchar github_handle
        varchar website_url
        varchar payout_bank_name
        varchar payout_account_number
        boolean is_verified
        timestamp created_at
    }

    APPS {
        uuid id PK
        uuid developer_id FK
        varchar name
        varchar slug UK
        text tagline
        text description
        varchar icon_url
        varchar current_version
        decimal sustainable_score "0.00 to 100.00"
        varchar sustainable_grade "A+ | A | B | C"
        boolean is_curated
        boolean is_verified
        varchar github_repo_url
        timestamp created_at
    }

    GUARANTEE_BADGES {
        uuid id PK
        varchar badge_code UK "VERIFIED_LIFETIME | NO_HIDDEN_COST | ACTIVE_SUPPORT | OPEN_SOURCE"
        varchar name
        text description
        varchar icon_asset
    }

    APP_BADGES {
        uuid id PK
        uuid app_id FK
        uuid badge_id FK
        timestamp verified_at
        text audit_notes
    }

    SUSTAINABLE_METRICS {
        uuid id PK
        uuid app_id FK, UK
        decimal pricing_transparency_score "max 25.00"
        decimal update_frequency_score "max 25.00"
        decimal privacy_offline_score "max 20.00"
        decimal support_quality_score "max 15.00"
        decimal resource_efficiency_score "max 15.00"
        timestamp last_audited_at
    }

    PRICING_TIERS {
        uuid id PK
        uuid app_id FK
        varchar tier_name
        varchar pricing_model "ONE_TIME | PAY_PER_USE | PAY_WHAT_YOU_WANT | OSS_SUPPORT"
        decimal price "Net one-time price"
        varchar currency "THB | USD"
        int max_devices
        int support_duration_months
        text update_policy_desc
        boolean is_active
    }

    COMPARISON_BASELINES {
        uuid id PK
        uuid app_id FK
        varchar competitor_name "e.g. Adobe Photoshop"
        decimal competitor_monthly_price
        varchar competitor_billing_type "SUBSCRIPTION_MONTHLY"
        text comparison_notes
    }

    ORDERS {
        uuid id PK
        varchar order_number UK
        uuid user_id FK
        decimal total_amount
        varchar currency
        varchar payment_gateway "PROMPTPAY | STRIPE | CREDIT_CARD"
        varchar payment_status "PENDING | COMPLETED | FAILED | REFUNDED"
        varchar transaction_ref
        timestamp paid_at
        timestamp created_at
    }

    ORDER_ITEMS {
        uuid id PK
        uuid order_id FK
        uuid app_id FK
        uuid pricing_tier_id FK
        uuid addon_id FK
        decimal unit_price
        int quantity
        decimal subtotal
    }

    LICENSES {
        uuid id PK
        uuid user_id FK
        uuid app_id FK
        uuid order_item_id FK
        varchar license_key_hash UK
        text encrypted_license_key
        int max_activations
        int current_activations
        boolean is_active
        timestamp issued_at
        timestamp expires_at "NULL = Lifetime"
    }

    LICENSE_ACTIVATIONS {
        uuid id PK
        uuid license_id FK
        varchar machine_fingerprint
        varchar device_name
        varchar ip_address
        timestamp activated_at
        timestamp last_heartbeat_at
    }
```

---

## 3. พจนานุกรมข้อมูลและโครงสร้างตาราง (Data Dictionary & Table Schema)

### 3.1 ตารางผู้ใช้งานและนักพัฒนา (Users & Developers)

#### ตาราง `users`
เก็บข้อมูลบัญชีผู้ใช้งานทั้งหมดในระบบ (ผู้ซื้อ, นักพัฒนา, ผู้ดูแลระบบ)
| ชื่อคอลัมน์ (Column) | ประเภทข้อมูล (Data Type) | ข้อจำกัด (Constraints) | คำอธิบาย (Description) |
| :--- | :--- | :--- | :--- |
| `id` | UUID | PK, DEFAULT gen_random_uuid() | รหัสผู้ใช้งาน |
| `email` | VARCHAR(255) | UNIQUE, NOT NULL | อีเมลสำหรับเข้าสู่ระบบและรับ License |
| `password_hash` | VARCHAR(255) | NOT NULL | รหัสผ่านที่ผ่านการแฮชด้วย Argon2id/Bcrypt |
| `full_name` | VARCHAR(150) | NOT NULL | ชื่อ-นามสกุล หรือชื่อที่ใช้แสดงผล |
| `role` | VARCHAR(30) | NOT NULL, DEFAULT 'BUYER' | บทบาท: `BUYER`, `DEVELOPER`, `ADMIN`, `AUDITOR` |
| `is_active` | BOOLEAN | NOT NULL, DEFAULT TRUE | สถานะการเปิดใช้งานบัญชี |
| `created_at` | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | วันเวลาที่สร้างบัญชี |
| `updated_at` | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | วันเวลาที่อัปเดตข้อมูลล่าสุด |

#### ตาราง `developer_profiles`
เก็บข้อมูลโปรไฟล์และข้อมูลการเงินของนักพัฒนา
| ชื่อคอลัมน์ (Column) | ประเภทข้อมูล (Data Type) | ข้อจำกัด (Constraints) | คำอธิบาย (Description) |
| :--- | :--- | :--- | :--- |
| `id` | UUID | PK, DEFAULT gen_random_uuid() | รหัสโปรไฟล์นักพัฒนา |
| `user_id` | UUID | FK -> users(id), UNIQUE, NOT NULL | เชื่อมโยงไปยังตารางผู้ใช้ |
| `display_name` | VARCHAR(100) | NOT NULL | ชื่อสตูดิโอหรือชื่อทางการค้าของผู้พัฒนา |
| `bio` | TEXT | NULL | ประวัติและข้อมูลแนะนำตัว |
| `github_handle` | VARCHAR(100) | NULL | ชื่อบัญชี GitHub สำหรับตรวจสอบ Open-Source |
| `website_url` | VARCHAR(255) | NULL | เว็บไซต์ทางการ |
| `payout_bank_name` | VARCHAR(100) | NULL | ชื่อธนาคารสำหรับรับเงินโอน |
| `payout_account_number` | VARCHAR(50) | NULL | เลขที่บัญชีธนาคาร (เข้ารหัส AES-256) |
| `payout_account_name` | VARCHAR(150) | NULL | ชื่อบัญชีผู้รับเงิน |
| `is_verified` | BOOLEAN | NOT NULL, DEFAULT FALSE | สถานะการยืนยันตัวตนของผู้พัฒนา |
| `created_at` | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | วันเวลาที่สร้างโปรไฟล์ |

---

### 3.2 ตารางข้อมูลซอฟต์แวร์ หมวดหมู่ และป้ายการันตี (Apps, Categories, Badges)

#### ตาราง `apps`
เก็บข้อมูลหลักของซอฟต์แวร์แต่ละตัวในระบบ
| ชื่อคอลัมน์ (Column) | ประเภทข้อมูล (Data Type) | ข้อจำกัด (Constraints) | คำอธิบาย (Description) |
| :--- | :--- | :--- | :--- |
| `id` | UUID | PK, DEFAULT gen_random_uuid() | รหัสซอฟต์แวร์ |
| `developer_id` | UUID | FK -> developer_profiles(id), NOT NULL | ผู้พัฒนาเจ้าของซอฟต์แวร์ |
| `name` | VARCHAR(150) | NOT NULL | ชื่อซอฟต์แวร์ |
| `slug` | VARCHAR(180) | UNIQUE, NOT NULL | Slug สำหรับ URL เช่น `speedy-design-studio` |
| `tagline` | VARCHAR(255) | NOT NULL | สโลแกนสั้นอธิบายคุณสมบัติเด่น |
| `description` | TEXT | NOT NULL | รายละเอียดฟังก์ชันการทำงานฉบับเต็ม |
| `icon_url` | VARCHAR(500) | NOT NULL | URL รูปภาพไอคอนประจำแอป |
| `current_version` | VARCHAR(50) | NOT NULL, DEFAULT '1.0.0' | หมายเลขเวอร์ชันปัจจุบัน |
| `sustainable_score` | DECIMAL(5,2) | NOT NULL, DEFAULT 0.00 | คะแนนความยั่งยืน (0.00 – 100.00) |
| `sustainable_grade` | VARCHAR(5) | NOT NULL, DEFAULT 'N/A' | เกรดความยั่งยืน (`A+`, `A`, `B`, `C`) |
| `is_curated` | BOOLEAN | NOT NULL, DEFAULT FALSE | ผ่านการคัดสรรพิเศษ (Editor's Choice) |
| `is_verified` | BOOLEAN | NOT NULL, DEFAULT FALSE | ผ่านการตรวจสอบมาตรฐานโดยทีมงาน |
| `is_published` | BOOLEAN | NOT NULL, DEFAULT FALSE | สถานะเปิดให้บุคคลภายนอกเข้าดูและสั่งซื้อ |
| `github_repo_url` | VARCHAR(500) | NULL | ลิงก์ที่เก็บซอร์สโค้ด (กรณี Open Source) |
| `offline_capable` | BOOLEAN | NOT NULL, DEFAULT TRUE | สามารถใช้งานแบบออฟไลน์ได้โดยไม่ต้องต่อเน็ต |
| `created_at` | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | วันเวลาที่ลงทะเบียนซอฟต์แวร์ |
| `updated_at` | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | วันเวลาที่อัปเดตข้อมูลล่าสุด |

#### ตาราง `categories`
| ชื่อคอลัมน์ | ประเภทข้อมูล | ข้อจำกัด | คำอธิบาย |
| :--- | :--- | :--- | :--- |
| `id` | UUID | PK, DEFAULT gen_random_uuid() | รหัสหมวดหมู่ |
| `parent_id` | UUID | FK -> categories(id), NULL | หมวดหมู่แม่ (กรณีเป็น Sub-category) |
| `name` | VARCHAR(100) | NOT NULL | ชื่อหมวดหมู่ เช่น Developer Tools, Productivity |
| `slug` | VARCHAR(120) | UNIQUE, NOT NULL | Slug หมวดหมู่สำหรับ URL |
| `icon_name` | VARCHAR(50) | NULL | ชื่อไอคอน UI |

#### ตาราง `platforms`
| ชื่อคอลัมน์ | ประเภทข้อมูล | ข้อจำกัด | คำอธิบาย |
| :--- | :--- | :--- | :--- |
| `id` | UUID | PK, DEFAULT gen_random_uuid() | รหัสแพลตฟอร์ม |
| `name` | VARCHAR(50) | UNIQUE, NOT NULL | ชื่อระบบ เช่น `Windows`, `macOS`, `Linux`, `Android TV`, `IoT/Raspberry Pi` |
| `family` | VARCHAR(30) | NOT NULL | กลุ่มระบบ: `DESKTOP`, `MOBILE_TV`, `IOT_EMBEDDED` |
| `slug` | VARCHAR(60) | UNIQUE, NOT NULL | Slug ของแพลตฟอร์ม |

#### ตาราง `guarantee_badges` และ `app_badges`
* `guarantee_badges`: เก็บป้ายมาตรฐานการันตี เช่น `VERIFIED_LIFETIME` (ซื้อขาดตลอดชีพ), `NO_HIDDEN_COST` (ไม่มีค่าใช้จ่ายแอบแฝง), `ACTIVE_SUPPORT` (มีบริการช่วยเหลือจริง), `OPEN_SOURCE_VERIFIED` (รหัสเปิดปลอดภัย)
* `app_badges`: ตารางเชื่อมโยง (Junction Table) พร้อมบันทึก `verified_at` และ `audit_notes` เพื่อความโปร่งใส

#### ตาราง `sustainable_metrics`
แจกแจงรายละเอียดตัวชี้วัด 5 ด้านสำหรับคำนวณ `sustainable_score`:
* `pricing_transparency_score` (max 25.00)
* `update_frequency_score` (max 25.00)
* `privacy_offline_score` (max 20.00)
* `support_quality_score` (max 15.00)
* `resource_efficiency_score` (max 15.00)

---

### 3.3 ตารางโครงสร้างราคาและการเปรียบเทียบต้นทุน (Pricing, Add-ons & Comparisons)

#### ตาราง `pricing_tiers`
| ชื่อคอลัมน์ | ประเภทข้อมูล | ข้อจำกัด | คำอธิบาย |
| :--- | :--- | :--- | :--- |
| `id` | UUID | PK, DEFAULT gen_random_uuid() | รหัสระดับราคา / SKU |
| `app_id` | UUID | FK -> apps(id), NOT NULL | ซอฟต์แวร์ที่เกี่ยวข้อง |
| `tier_name` | VARCHAR(100) | NOT NULL | ชื่อแพ็กเกจ เช่น Single User Lifetime, Commercial Pro |
| `pricing_model` | VARCHAR(40) | NOT NULL | `ONE_TIME`, `PAY_PER_USE`, `PAY_WHAT_YOU_WANT`, `OSS_SUPPORT` |
| `price` | DECIMAL(12,2) | NOT NULL | ราคาซื้อขาดสุทธิ (0.00 สำหรับ Free/OSS) |
| `currency` | VARCHAR(3) | NOT NULL, DEFAULT 'THB' | สกุลเงิน |
| `license_scope` | VARCHAR(50) | NOT NULL, DEFAULT 'COMMERCIAL' | สิทธิ์: `PERSONAL`, `COMMERCIAL`, `EDUCATIONAL` |
| `max_devices` | INT | NOT NULL, DEFAULT 1 | จำนวนอุปกรณ์สูงสุดที่อนุญาตให้เปิดใช้งาน |
| `support_duration_months`| INT | NOT NULL, DEFAULT 12 | ระยะเวลาบริการช่วยเหลือ (เดือน) |
| `update_policy_desc` | TEXT | NOT NULL | นโยบายการอัปเดต เช่น "Lifetime minor updates + v2.x included" |
| `is_active` | BOOLEAN | NOT NULL, DEFAULT TRUE | สถานะเปิดจำหน่าย |

#### ตาราง `comparison_baselines`
เก็บข้อมูลโปรแกรมคู่แข่งที่เป็น Subscription สำหรับเครื่องคำนวณ **Subscription Cost Calculator**
| ชื่อคอลัมน์ | ประเภทข้อมูล | ข้อจำกัด | คำอธิบาย |
| :--- | :--- | :--- | :--- |
| `id` | UUID | PK, DEFAULT gen_random_uuid() | รหัสข้อมูลเปรียบเทียบ |
| `app_id` | UUID | FK -> apps(id), NOT NULL | ซอฟต์แวร์ใน One-Time Shop |
| `competitor_name` | VARCHAR(150) | NOT NULL | ชื่อแอปคู่แข่ง เช่น Adobe Illustrator, Notion Pro |
| `competitor_monthly_price` | DECIMAL(10,2) | NOT NULL | ราคาบริการรายเดือนของคู่แข่ง |
| `competitor_currency` | VARCHAR(3) | NOT NULL, DEFAULT 'THB' | สกุลเงินของคู่แข่ง |
| `feature_parity_summary` | TEXT | NULL | สรุปความเทียบเท่าของฟีเจอร์หลัก |

---

### 3.4 ตารางคำสั่งซื้อ ใบอนุญาต และการเปิดใช้งาน (Orders, Licenses & Activations)

#### ตาราง `orders` และ `order_items`
* `orders`: รหัสคำสั่งซื้อ (`order_number`), ผู้ซื้อ (`user_id`), ยอดเงินสุทธิ (`total_amount`), สถานะ (`payment_status`: PENDING, COMPLETED, FAILED), ช่องทางชำระ (`payment_gateway`: PROMPTPAY, STRIPE, CREDIT_CARD), `paid_at`
* `order_items`: รายการสินค้าที่สั่งซื้อ เชื่อมโยง `pricing_tier_id` และ `addon_id`

#### ตาราง `licenses`
| ชื่อคอลัมน์ | ประเภทข้อมูล | ข้อจำกัด | คำอธิบาย |
| :--- | :--- | :--- | :--- |
| `id` | UUID | PK, DEFAULT gen_random_uuid() | รหัส License Record |
| `user_id` | UUID | FK -> users(id), NOT NULL | ผู้เป็นเจ้าของ License |
| `app_id` | UUID | FK -> apps(id), NOT NULL | ซอฟต์แวร์ที่ได้รับอนุญาต |
| `order_item_id` | UUID | FK -> order_items(id), NOT NULL | รายการสั่งซื้อที่ให้กำเนิด License |
| `license_key_hash` | VARCHAR(128) | UNIQUE, NOT NULL | SHA-256 Hash ของ License Key สำหรับค้นหา |
| `encrypted_license_key` | TEXT | NOT NULL | คีย์ตัวเต็มที่ถูกเข้ารหัสด้วย AES-GCM-256 |
| `max_activations` | INT | NOT NULL, DEFAULT 1 | จำนวนเครื่องสูงสุดที่เปิดใช้งานได้ |
| `current_activations` | INT | NOT NULL, DEFAULT 0 | จำนวนเครื่องที่กำลังเปิดใช้งานอยู่ในปัจจุบัน |
| `is_active` | BOOLEAN | NOT NULL, DEFAULT TRUE | สถานะความถูกต้องของคีย์ |
| `issued_at` | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | วันเวลาที่ออกใบอนุญาต |
| `expires_at` | TIMESTAMPTZ | NULL | วันหมดอายุ (**NULL หมายถึง Lifetime ตลอดชีพ**) |

#### ตาราง `license_activations`
บันทึกการ Activate เครื่องของผู้ใช้ เพื่อป้องกันการนำ License Key เดียวกันไปใช้เกินโควตาเครื่องที่กำหนด
* `license_id`: FK เชื่อมโยงไปยังใบอนุญาต
* `machine_fingerprint`: แฮชระบุเอกลักษณ์ของฮาร์ดแวร์เครื่อง (Hardware Fingerprint)
* `device_name`: ชื่อคอมพิวเตอร์/อุปกรณ์ที่ผู้ใช้ตั้ง
* `ip_address`: ที่อยู่ IP ขณะเปิดใช้งาน
* `activated_at`: วันเวลาที่ทำการเปิดใช้งาน

---

## 4. สคริปต์สร้างฐานข้อมูล SQL DDL (PostgreSQL Schema DDL)

```sql
-- ====================================================================
-- THE ONE-TIME SHOP: DATABASE SCHEMA DEFINITIONS (PostgreSQL 16+)
-- ====================================================================

CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- Enum Types
CREATE TYPE user_role_enum AS ENUM ('BUYER', 'DEVELOPER', 'ADMIN', 'AUDITOR');
CREATE TYPE pricing_model_enum AS ENUM ('ONE_TIME', 'PAY_PER_USE', 'PAY_WHAT_YOU_WANT', 'OSS_SUPPORT', 'ADDON_ONLY');
CREATE TYPE order_status_enum AS ENUM ('PENDING', 'COMPLETED', 'FAILED', 'REFUNDED');
CREATE TYPE platform_family_enum AS ENUM ('DESKTOP', 'MOBILE_TV', 'IOT_EMBEDDED');

-- 1. Users Table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(150) NOT NULL,
    role user_role_enum NOT NULL DEFAULT 'BUYER',
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 2. Developer Profiles Table
CREATE TABLE developer_profiles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID UNIQUE NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    display_name VARCHAR(100) NOT NULL,
    bio TEXT,
    github_handle VARCHAR(100),
    website_url VARCHAR(255),
    payout_bank_name VARCHAR(100),
    payout_account_number VARCHAR(255), -- Encrypted
    payout_account_name VARCHAR(150),
    is_verified BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 3. Categories Table
CREATE TABLE categories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    parent_id UUID REFERENCES categories(id) ON DELETE SET NULL,
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(120) UNIQUE NOT NULL,
    icon_name VARCHAR(50),
    sort_order INT NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 4. Platforms Table
CREATE TABLE platforms (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(50) UNIQUE NOT NULL,
    slug VARCHAR(60) UNIQUE NOT NULL,
    family platform_family_enum NOT NULL DEFAULT 'DESKTOP',
    icon_name VARCHAR(50),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 5. Apps Table
CREATE TABLE apps (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    developer_id UUID NOT NULL REFERENCES developer_profiles(id) ON DELETE RESTRICT,
    name VARCHAR(150) NOT NULL,
    slug VARCHAR(180) UNIQUE NOT NULL,
    tagline VARCHAR(255) NOT NULL,
    description TEXT NOT NULL,
    icon_url VARCHAR(500) NOT NULL,
    current_version VARCHAR(50) NOT NULL DEFAULT '1.0.0',
    sustainable_score DECIMAL(5,2) NOT NULL DEFAULT 0.00 CHECK (sustainable_score >= 0 AND sustainable_score <= 100),
    sustainable_grade VARCHAR(5) NOT NULL DEFAULT 'N/A',
    is_curated BOOLEAN NOT NULL DEFAULT FALSE,
    is_verified BOOLEAN NOT NULL DEFAULT FALSE,
    is_published BOOLEAN NOT NULL DEFAULT FALSE,
    github_repo_url VARCHAR(500),
    website_url VARCHAR(500),
    offline_capable BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 6. Junction Tables for Categories & Platforms
CREATE TABLE app_categories (
    app_id UUID NOT NULL REFERENCES apps(id) ON DELETE CASCADE,
    category_id UUID NOT NULL REFERENCES categories(id) ON DELETE CASCADE,
    PRIMARY KEY (app_id, category_id)
);

CREATE TABLE app_platforms (
    app_id UUID NOT NULL REFERENCES apps(id) ON DELETE CASCADE,
    platform_id UUID NOT NULL REFERENCES platforms(id) ON DELETE CASCADE,
    min_os_version VARCHAR(50),
    download_artifact_url VARCHAR(500),
    PRIMARY KEY (app_id, platform_id)
);

-- 7. Guarantee Badges & App Badges
CREATE TABLE guarantee_badges (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    badge_code VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(100) NOT NULL,
    description TEXT NOT NULL,
    icon_asset VARCHAR(100) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE app_badges (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    app_id UUID NOT NULL REFERENCES apps(id) ON DELETE CASCADE,
    badge_id UUID NOT NULL REFERENCES guarantee_badges(id) ON DELETE CASCADE,
    verified_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    audit_notes TEXT,
    UNIQUE (app_id, badge_id)
);

-- 8. Sustainable Score Metrics Breakdown
CREATE TABLE sustainable_metrics (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    app_id UUID UNIQUE NOT NULL REFERENCES apps(id) ON DELETE CASCADE,
    pricing_transparency_score DECIMAL(5,2) NOT NULL DEFAULT 0.00 CHECK (pricing_transparency_score BETWEEN 0 AND 25),
    update_frequency_score DECIMAL(5,2) NOT NULL DEFAULT 0.00 CHECK (update_frequency_score BETWEEN 0 AND 25),
    privacy_offline_score DECIMAL(5,2) NOT NULL DEFAULT 0.00 CHECK (privacy_offline_score BETWEEN 0 AND 20),
    support_quality_score DECIMAL(5,2) NOT NULL DEFAULT 0.00 CHECK (support_quality_score BETWEEN 0 AND 15),
    resource_efficiency_score DECIMAL(5,2) NOT NULL DEFAULT 0.00 CHECK (resource_efficiency_score BETWEEN 0 AND 15),
    audit_notes TEXT,
    last_audited_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 9. Pricing Tiers / SKUs
CREATE TABLE pricing_tiers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    app_id UUID NOT NULL REFERENCES apps(id) ON DELETE CASCADE,
    tier_name VARCHAR(100) NOT NULL,
    pricing_model pricing_model_enum NOT NULL DEFAULT 'ONE_TIME',
    price DECIMAL(12,2) NOT NULL CHECK (price >= 0),
    currency VARCHAR(3) NOT NULL DEFAULT 'THB',
    license_scope VARCHAR(50) NOT NULL DEFAULT 'COMMERCIAL',
    max_devices INT NOT NULL DEFAULT 1 CHECK (max_devices >= 1),
    support_duration_months INT NOT NULL DEFAULT 12,
    update_policy_desc TEXT NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 10. Comparison Baselines (for Subscription Cost Calculator)
CREATE TABLE comparison_baselines (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    app_id UUID NOT NULL REFERENCES apps(id) ON DELETE CASCADE,
    competitor_name VARCHAR(150) NOT NULL,
    competitor_monthly_price DECIMAL(10,2) NOT NULL CHECK (competitor_monthly_price > 0),
    competitor_currency VARCHAR(3) NOT NULL DEFAULT 'THB',
    feature_parity_summary TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 11. Add-ons and Services
CREATE TABLE addons_and_services (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    app_id UUID NOT NULL REFERENCES apps(id) ON DELETE CASCADE,
    title VARCHAR(150) NOT NULL,
    description TEXT,
    price DECIMAL(12,2) NOT NULL CHECK (price >= 0),
    currency VARCHAR(3) NOT NULL DEFAULT 'THB',
    addon_type VARCHAR(50) NOT NULL DEFAULT 'PLUGIN', -- PLUGIN | EXTENDED_SUPPORT | SPONSORSHIP
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 12. Orders Table
CREATE TABLE orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_number VARCHAR(64) UNIQUE NOT NULL,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    total_amount DECIMAL(12,2) NOT NULL CHECK (total_amount >= 0),
    currency VARCHAR(3) NOT NULL DEFAULT 'THB',
    payment_gateway VARCHAR(50) NOT NULL,
    payment_status order_status_enum NOT NULL DEFAULT 'PENDING',
    transaction_ref VARCHAR(255),
    invoice_pdf_url VARCHAR(500),
    paid_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 13. Order Items
CREATE TABLE order_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    app_id UUID NOT NULL REFERENCES apps(id) ON DELETE RESTRICT,
    pricing_tier_id UUID REFERENCES pricing_tiers(id) ON DELETE RESTRICT,
    addon_id UUID REFERENCES addons_and_services(id) ON DELETE RESTRICT,
    unit_price DECIMAL(12,2) NOT NULL,
    quantity INT NOT NULL DEFAULT 1 CHECK (quantity >= 1),
    subtotal DECIMAL(12,2) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 14. Licenses Table
CREATE TABLE licenses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    app_id UUID NOT NULL REFERENCES apps(id) ON DELETE RESTRICT,
    order_item_id UUID UNIQUE NOT NULL REFERENCES order_items(id) ON DELETE CASCADE,
    license_key_hash VARCHAR(128) UNIQUE NOT NULL,
    encrypted_license_key TEXT NOT NULL,
    max_activations INT NOT NULL DEFAULT 1,
    current_activations INT NOT NULL DEFAULT 0,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    issued_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMPTZ DEFAULT NULL -- NULL implies Lifetime
);

-- 15. License Activations
CREATE TABLE license_activations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    license_id UUID NOT NULL REFERENCES licenses(id) ON DELETE CASCADE,
    machine_fingerprint VARCHAR(128) NOT NULL,
    device_name VARCHAR(100),
    ip_address INET,
    activated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_heartbeat_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (license_id, machine_fingerprint)
);

-- 16. Reviews & Sustainable Rating
CREATE TABLE reviews (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    app_id UUID NOT NULL REFERENCES apps(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    rating INT NOT NULL CHECK (rating BETWEEN 1 AND 5),
    sustainable_rating INT NOT NULL CHECK (sustainable_rating BETWEEN 1 AND 5),
    title VARCHAR(150),
    comment TEXT,
    is_verified_buyer BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (app_id, user_id)
);

-- 17. Developer Payouts Table
CREATE TABLE payouts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    developer_id UUID NOT NULL REFERENCES developer_profiles(id) ON DELETE RESTRICT,
    amount DECIMAL(12,2) NOT NULL CHECK (amount > 0),
    currency VARCHAR(3) NOT NULL DEFAULT 'THB',
    status VARCHAR(30) NOT NULL DEFAULT 'PENDING',
    transaction_ref VARCHAR(255),
    requested_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    processed_at TIMESTAMPTZ
);
```

---

## 5. แผนการจัดทำดัชนีและการเพิ่มประสิทธิภาพ (Indexing & Performance Optimization)

```sql
-- Full-Text Search Index on App Name, Tagline, and Description
CREATE INDEX idx_apps_fts ON apps USING GIN (
    to_tsvector('english', name || ' ' || tagline || ' ' || description)
);

-- B-Tree Indexes for Fast Filtering and Sorting
CREATE INDEX idx_apps_published_curated ON apps(is_published, is_curated);
CREATE INDEX idx_apps_sustainable_score ON apps(sustainable_score DESC);
CREATE INDEX idx_pricing_tiers_app_price ON pricing_tiers(app_id, price);
CREATE INDEX idx_orders_user_status ON orders(user_id, payment_status);
CREATE INDEX idx_licenses_user_app ON licenses(user_id, app_id);
CREATE INDEX idx_licenses_key_hash ON licenses(license_key_hash);
CREATE INDEX idx_app_platforms_platform ON app_platforms(platform_id);
CREATE INDEX idx_app_categories_category ON app_categories(category_id);
```

---

## 6. ความปลอดภัยและการเข้ารหัสข้อมูล (Security & Data Protection)
1. **การปกป้องกุญแจ License (License Key Protection):**
   * บันทึกค่า SHA-256 Hash ของ License Key ลงในคอลัมน์ `license_key_hash` สำหรับการค้นหาอย่างรวดเร็ว
   * จัดเก็บตัว License Key ดั้งเดิมในคอลัมน์ `encrypted_license_key` โดยเข้ารหัสระดับ Application Layer ด้วยอัลกอริทึม AES-256-GCM
2. **การปกป้องข้อมูลการเงิน (Financial Data Protection):**
   * ข้อมูลบัญชีธนาคารของนักพัฒนา (`payout_account_number`) ถูกเข้ารหัสแบบสมมาตรก่อนบันทึก
   * ไม่มีการจัดเก็บหมายเลขบัตรเครดิต หรือรหัส CVV ใดๆ ภายในระบบ (ใช้ Payment Token จาก Gateway)
3. **การควบคุมการเข้าถึง (Access Control):**
   * บังคับใช้ Foreign Key Cascade อย่างระมัดระวัง เพื่อป้องกันการลบข้อมูลธุรกรรมการเงินและสิทธิ์ License ย้อนหลัง
   * ข้อมูลคำสั่งซื้อและ License ผูกติดกับผู้ซื้ออย่างถาวร (Immutable Purchase Records)
