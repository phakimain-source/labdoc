# Software Requirements Specification (SRS)
## The One-Time Shop (Sustainable Software Movement)
**รหัสเอกสาร:** OTS-SRS-2026  
**เวอร์ชัน:** 1.0.0  
**สถานะ:** Approved Baseline  
**วันที่:** 16 สิงหาคม 2026  

---

## 1. บทนำ (Introduction)

### 1.1 วัตถุประสงค์ของเอกสาร (Purpose)
เอกสารข้อกำหนดความต้องการซอฟต์แวร์ฉบับนี้ จัดทำขึ้นเพื่อระบุรายละเอียดความต้องการเชิงฟังก์ชัน (Functional Requirements) และความต้องการที่ไม่ใช่เชิงฟังก์ชัน (Non-Functional Requirements) สำหรับระบบ **The One-Time Shop** เพื่อใช้เป็นมาตรฐานอ้างอิงสำหรับทีมออกแบบ UI/UX, ทีมวิศวกรรมซอฟต์แวร์, ทีมทดสอบคุณภาพ (QA) และผู้มีส่วนได้ส่วนเสียในโครงการ

### 1.2 ขอบเขตของผลิตภัณฑ์ (Product Scope)
**The One-Time Shop** คือ แพลตฟอร์มตลาดกลางซอฟต์แวร์คัดสรร (Curated Software Marketplace) และระบบนิเวศทางเลือกที่สนับสนุนการซื้อขายซอฟต์แวร์ในรูปแบบ **ซื้อขาด (One-Time Purchase / Lifetime License)**, จ่ายตามการใช้งาน (Pay-per-use) และการสร้างรายได้ของซอฟต์แวร์โอเพนซอร์ส (Open-Source Monetization) ผ่านบริการ Support และ Add-on แพลตฟอร์มมุ่งเน้นความโปร่งใสทางราคา ปราศจากค่าธรรมเนียมแอบแฝง พร้อมระบบประเมินความยั่งยืน (Sustainable Software Score) และระบบคำนวณเปรียบเทียบต้นทุนเทียบกับบริการรายเดือน (Subscription Cost Calculator)

### 1.3 นิยาม คำศัพท์ และคำย่อ (Definitions & Acronyms)
* **One-Time Purchase (OTP):** รูปแบบการชำระเงินครั้งเดียวเพื่อรับสิทธิ์การใช้งานซอฟต์แวร์ตลอดชีพ (Lifetime License) โดยไม่มีการตัดเงินรอบบิลซ้ำ
* **Sustainable Software Badge:** ตราสัญลักษณ์รับรองความโปร่งใส ความคุ้มค่า และการดูแลรักษาซอฟต์แวร์อย่างต่อเนื่อง
* **TCO (Total Cost of Ownership):** ต้นทุนรวมในการเป็นเจ้าของซอฟต์แวร์ คำนวณเปรียบเทียบระหว่างโมเดลซื้อขาดกับโมเดลสมาชิก (SaaS Subscription) ในระยะเวลา 1, 3 และ 5 ปี
* **Open-Source Monetization:** กลไกการสร้างรายได้สำหรับโครงการรหัสเปิด ผ่านการจำหน่ายคู่มือ/บริการสนับสนุนทางเทคนิค (Support Tiers), ส่วนเสริม (Plugins/Add-ons), การสนับสนุน (Sponsorships/Donations)

---

## 2. ภาพรวมของระบบ (Overall Description)

### 2.1 สถาปัตยกรรมระบบโดยรวม (System Context)

```mermaid
graph TD
    User([ผู้ใช้งานทั่วไป / ลูกค้า]) -->|ค้นหา / คัดกรอง / เปรียบเทียบราคา| UI[Web Application Frontend]
    Dev([นักพัฒนาอิสระ / Open Source]) -->|ลงทะเบียนแอป / จัดการ Support & Add-on| DevPortal[Developer Portal UI]
    
    UI -->|RESTful API / GraphQL| Backend[Core API Gateway & Application Services]
    DevPortal -->|RESTful API| Backend
    
    Backend --> DB[(PostgreSQL Database)]
    Backend --> Cache[(Redis Cache & Session)]
    Backend --> PayGateway[Payment Gateway<br/>PromptPay / Credit Card / Stripe]
    Backend --> Storage[Secure Object Storage<br/>Artifacts / Binaries / Invoices]
    Backend --> LicenseEngine[License Key Generation & Validation Engine]
```

### 2.2 กลุ่มผู้ใช้งานและลักษณะเฉพาะ (User Classes & Personas)

| กลุ่มผู้ใช้งาน | บทบาทและความต้องการหลัก | พฤติกรรมและความคาดหวัง |
| :--- | :--- | :--- |
| **นักศึกษา / ผู้ใช้งานทั่วไป** | มองหาเครื่องมือทำงานที่ราคาประหยัด จ่ายครั้งเดียวจบ | ไม่ต้องการผูกบัตรเครดิตตัดเงินรายเดือน ต้องการทราบราคาสุทธิที่แน่นอน |
| **Freelancer / Programmer / Designer** | ใช้งานซอฟต์แวร์เพื่อสร้างผลงานระดับมืออาชีพ | ต้องการเครื่องมือที่เสถียร สิทธิ์การใช้งานเชิงพาณิชย์ (Commercial Use) และเปรียบเทียบความคุ้มค่าเทียบกับเครื่องมือกระแสหลักได้ |
| **ธุรกิจขนาดเล็ก (SMEs)** | ควบคุมงบประมาณค่าใช้จ่ายด้านไอทีและซอฟต์แวร์ | ต้องการใบเสร็จรับเงินที่ถูกต้อง การันตีไม่มีค่าใช้จ่ายแอบแฝง และบริการ Support ที่น่าเชื่อถือ |
| **นักพัฒนาอิสระ (Indie Developers)** | ผู้สร้างสรรค์โปรแกรมที่ต้องการช่องทางจำหน่ายที่เป็นธรรม | ต้องการระบบจัดการ License, ส่วนแบ่งรายได้ที่เป็นธรรม และข้อมูลสถิติผู้ใช้งาน |
| **นักพัฒนา Open Source (OSS Maintainers)** | ผู้พัฒนาเครื่องมือรหัสเปิดที่ต้องการรายได้ที่ยั่งยืน | ต้องการขายบริการ Support, Enterprise SLA, Add-on/Plugin หรือรับเงินสนับสนุนโดยไม่ต้องเปลี่ยนเป็นระบบปิด |
| **ผู้ดูแลระบบ (Platform Admin)** | ผู้ตรวจสอบความปลอดภัยและคุณภาพของแอปพลิเคชัน | ตรวจสอบสัญญาอนุญาต คำนวณ Sustainable Score และออกป้ายการันตี (Guarantee Badges) |

---

## 3. ข้อกำหนดเชิงฟังก์ชัน (Functional Requirements)

### 3.1 โมดูลที่ 1: หน้าคลังแอปคัดสรรและระบบป้ายการันตี (Curated App Catalog & Guarantee Engine)

* **FR-1.1: การแสดงผลคลังซอฟต์แวร์คัดสรร (Curated Catalog Showcase)**
  * ระบบต้องแสดงรายการซอฟต์แวร์ที่ผ่านการคัดสรร โดยเน้นการจัดหมวดหมู่ "Editor's Choice", "Top Sustainable Apps", "Alternative Open-Source Gems" และ "Recently Verified"
  * แต่ละการ์ดซอฟต์แวร์ต้องแสดง: ไอคอน, ชื่อแอป, คำอธิบายสั้น, แพลตฟอร์มที่รองรับ, ราคาซื้อขาดเริ่มต้น, คะแนนรีวิว และป้ายการันตี

* **FR-1.2: ระบบป้ายการันตี (Guarantee Badges)**
  * ระบบต้องมีกลไกแสดงป้ายการันตีความโปร่งใสตามเกณฑ์ที่ผ่านการตรวจสอบ ดังนี้:
    * `Verified Lifetime`: รับรองว่าเป็นสัญญาซื้อขาดจริง 100% ไม่มีหมดอายุและไม่มีการบังคับจ่ายรายเดือน
    * `No Hidden Cost Guarantee`: รับรองว่าไม่มีค่าธรรมเนียมแอบแฝงในการใช้งานฟังก์ชันพื้นฐานที่ระบุ
    * `Transparent Support Badge`: ระบุระยะเวลาและช่องทางการให้บริการซัพพอร์ตอย่างชัดเจน
    * `Open-Source Verified`: รับรองโค้ดต้นฉบับที่เป็นโอเพนซอร์สและไม่มีมัลแวร์แอบแฝง

* **FR-1.3: ระบบคะแนนความยั่งยืน (Sustainable Software Score)**
  * ระบบต้องคำนวณและแสดงคะแนนความยั่งยืนของซอฟต์แวร์ (สเกล 0 – 100 คะแนน หรือ Tier A+/A/B/C) โดยพิจารณาจาก 5 เกณฑ์:
    1. ความโปร่งใสของราคาและเงื่อนไข License (25%)
    2. ความถี่และประวัติการอัปเดตซอฟต์แวร์ (25%)
    3. ความเป็นส่วนตัวของข้อมูลและการทำงานแบบ Offline-first (20%)
    4. คุณภาพและช่องทางการสนับสนุนผู้ใช้งาน (15%)
    5. สิทธิประโยชน์และความเป็นมิตรต่อสิ่งแวดล้อม/ไม่ใช้ทรัพยากรเกินจำเป็น (15%)

```mermaid
flowchart LR
    A[ตรวจคุณสมบัติซอฟต์แวร์] --> B[คำนวณ Sustainable Score]
    B --> C{คะแนน ≥ เกณฑ์มาตรฐาน?}
    C -->|ใช่| D[ออก Sustainable Badge]
    C -->|ไม่| E[แสดงรายงานจุดที่ต้องปรับปรุงให้ผู้พัฒนา]
    D --> F[แสดงป้ายการันตีบนหน้ารายละเอียดและคลังแอป]
```

---

### 3.2 โมดูลที่ 2: ระบบค้นหาและคัดกรองประเภทของแอป (Advanced Categorization & Filtering)

* **FR-2.1: ระบบค้นหาอัจฉริยะ (Smart Search)**
  * ค้นหาแบบ Full-text Search ตามชื่อซอฟต์แวร์, คีย์เวิร์ด, แท็ก, ชื่อผู้พัฒนา และซอฟต์แวร์คู่แข่งที่ใช้ทดแทน (เช่น พิมพ์ "Photoshop Alternative" แล้วค้นพบแอปที่เกี่ยวข้อง)
  * รองรับการแนะนำคำค้นหาอัตโนมัติ (Auto-suggestion)

* **FR-2.2: การคัดกรองตามหมวดหมู่ (Category Taxonomy)**
  * ระบบต้องรองรับการกรองตามประเภทซอฟต์แวร์ เช่น:
    * Developer Tools (IDE, Database Clients, Git GUI, API Tools)
    * Productivity & Office (Notes, Task Management, PDF Editors)
    * Design & Multimedia (Vector Graphics, Photo/Video Editors, 3D)
    * Utilities & System Tools (File Managers, Backup, Cleaners)
    * Security & Privacy (Password Managers, VPNs, Encryption)

* **FR-2.3: การคัดกรองตามระบบปฏิบัติการและอุปกรณ์ (Platform & Alternative Ecosystem)**
  * ระบบต้องรองรับการกรองตาม Platform หลักและระบบนิเวศทางเลือก ได้แก่:
    * Desktop: Windows, macOS, Linux (Debian, Arch, Flatpak, AppImage)
    * Mobile & Smart: Android, iOS, Android TV
    * Alternative & IoT: Raspberry Pi, Self-hosted / Docker, IoT Edge Devices

* **FR-2.4: การคัดกรองตามรูปแบบโมเดลราคา (Pricing Model Filtering)**
  * `One-Time Purchase (ซื้อขาด)`
  * `Pay-per-use (จ่ายตามจริง/ตามปริมาณการใช้)`
  * `Pay-what-you-want (กำหนดราคาตามความพึงพอใจ / มีราคาขั้นต่ำ)`
  * `Open Source + Paid Support (โปรแกรมฟรี + ซื้อบริการซัพพอร์ต)`
  * `Paid Add-on / Plugin (ตัวหลักฟรี + ซื้อเฉพาะฟังก์ชันเสริม)`

* **FR-2.5: การคัดกรองขั้นสูงเพิ่มเติม (Advanced Filters)**
  * กรองตามช่วงราคา (Price Range Slider: Free – Max Price)
  * กรองตามระดับคะแนนความยั่งยืน (Sustainable Score ≥ 80, 90)
  * กรองเฉพาะแอปที่รองรับการทำงานแบบออฟไลน์ (Offline Capable)
  * การเรียงลำดับ (Sort by): ยอดนิยม, คะแนนรีวิวสูงสุด, Sustainable Score สูงสุด, ราคาต่ำไปสูง, ราคาคุ้มค่าระยะยาวสูงสุด

---

### 3.3 โมดูลที่ 3: หน้าแสดงรายละเอียดและราคา (Product Detail & Pricing Transparency)

* **FR-3.1: ข้อมูลสรุปและสื่อประชาสัมพันธ์ (Product Overview & Media)**
  * แสดงชื่อแอป, สโลแกน, เวอร์ชันปัจจุบัน, วันที่อัปเดตล่าสุด, ลิงก์ไปยัง Source Code (กรณี Open Source)
  * แกลเลอรีภาพถ่ายหน้าจอ (Screenshots) และวิดีโอสาธิตการใช้งาน
  * รายการฟีเจอร์หลัก (Key Features Checklist)

* **FR-3.2: ตารางโครงสร้างราคาและความโปร่งใส (Transparent Pricing Matrix)**
  * แสดงราคาซื้อขาดสุทธิ (Net One-Time Price) ระบุชัดเจนว่าไม่มีค่าใช้จ่ายแอบแฝง
  * ระบุขอบเขตของสัญญาอนุญาต (License Scope):
    * จำนวนอุปกรณ์/ที่นั่งที่สามารถเปิดใช้งานพร้อมกันได้ (Seat/Device Limits)
    * สิทธิ์การใช้งาน: Personal Use หรือ Commercial Use
    * ขอบเขตการอัปเดต: ฟรีตลอดชีพ (Lifetime Updates) หรือ ฟรีทุก Minor Update ภายใน Major Version
    * ขอบเขตการบริการ Support: ระยะเวลาบริการ (เช่น 1 ปี) และช่องทาง (Community Forum / Direct Email)

* **FR-3.3: เครื่องคำนวณเปรียบเทียบต้นทุนระยะยาว (Subscription Cost Calculator)**
  * ฟังก์ชันเปรียบเทียบต้นทุนแบบ Interactive:
    * ผู้ใช้สามารถเลือกเปรียบเทียบกับโปรแกรม Subscription ในกลุ่มเดียวกัน (Baseline Competitor)
    * คำนวณและแสดงกราฟิกเปรียบเทียบค่าใช้จ่ายในปีที่ 1, 3 และ 5
    * สรุปตัวเลขเงินที่ประหยัดได้ทั้งหมด (Total Amount Saved) และระยะเวลาคืนทุน (Break-even Point) เช่น "คืนทุนภายใน 4 เดือนเมื่อเทียบกับการจ่ายรายเดือน"

* **FR-3.4: ส่วนเสริมและบริการสนับสนุนเพิ่มเติม (Add-ons & Extended Services Selector)**
  * แสดงรายการบริการเสริมที่ผู้ใช้สามารถเลือกซื้อเพิ่มได้ตามความสมัครใจ เช่น:
    * Extended Support SLA (บริการดูแลพิเศษ 24/7)
    * Pro Plugin Bundle (ชุดปลั๊กอินสำหรับผู้เชี่ยวชาญ)
    * Cloud Sync / Relay Storage (พื้นที่สำรองข้อมูลแบบ Add-on จ่ายตามจริง)
    * Community Sponsor Badge (เงินสมทบทุนสนับสนุนผู้พัฒนา)

* **FR-3.5: ระบบรีวิวและคะแนนโปร่งใส (Community Reviews & Sustainable Feedback)**
  * รีวิวจากผู้ซื้อที่ได้รับการยืนยันสิทธิ์ (Verified Buyers)
  * ประเมินคะแนนแยกตามมิติ: ประสิทธิภาพการทำงาน, ความคุ้มค่าของราคา, ความรวดเร็วในการ Support

---

### 3.4 โมดูลที่ 4: ระบบการสั่งซื้อและชำระเงินซื้อขาด (One-Time Payment & Lifetime License Engine)

* **FR-4.1: ระบบสั่งซื้อที่โปร่งใส (Transparent Checkout)**
  * ยืนยันยอดเงินชำระครั้งเดียว ไม่มีตัวเลือกผูก Recurring Subscription แอบแฝง
  * สรุปรายการสินค้า, ภาษีมูลค่าเพิ่ม (ถ้ามี), รหัสส่วนลด (Promo Code) และเงื่อนไขการรับประกัน

* **FR-4.2: ช่องทางการชำระเงินที่หลากหลาย (Payment Gateways)**
  * รองรับ PromptPay QR Code (ชำระเงินทันทีในประเทศไทย)
  * รองรับบัตรเครดิต/เดบิต (Visa, Mastercard, JCB) ผ่านระบบ Payment Gateway มาตรฐานความปลอดภัยสูง
  * รองรับ International Payment (Stripe) สำหรับผู้ใช้งานต่างประเทศ

* **FR-4.3: การออก License Key และการส่งมอบอัตโนมัติ (Automated Fulfillment)**
  * ระบบต้องสร้าง License Key ที่เข้ารหัสแบบ Cryptographically Signed Token หลังยืนยันการชำระเงินสำเร็จ
  * ส่งมอบ License Key, ลิงก์ดาวน์โหลดตัวติดตั้ง (Signed Binary Download URL) และเอกสารคู่มือผ่านทางหน้าจอสั่งซื้อสำเร็จและทาง Email ทันทีภายในเวลา < 5 วินาที

* **FR-4.4: คลังซอฟต์แวร์ส่วนตัวและประวัติการสั่งซื้อ (User Library & Asset Vault)**
  * หน้า "My Library" สำหรับผู้ใช้ในการดูซอฟต์แวร์ทั้งหมดที่ตนเองเป็นเจ้าของ
  * สามารถคัดลอก License Key, ตรวจสอบจำนวนเครื่องที่ผูกสิทธิ์, ดาวน์โหลดไฟล์ติดตั้งเวอร์ชันล่าสุด หรือย้อนหลัง (Archive Builds)
  * ดาวน์โหลดใบเสร็จรับเงินแบบอิเล็กทรอนิกส์ (E-Receipt / Tax Invoice) ที่ระบุสถานะ "Paid Once - Lifetime License"

---

### 3.5 โมดูลที่ 5: พอร์ทัลนักพัฒนาและการสร้างรายได้โอเพนซอร์ส (Developer Portal & OSS Monetization)

* **FR-5.1: การลงทะเบียนและตรวจสอบตัวตนนักพัฒนา (Developer Onboarding & Verification)**
  * ระบบสมัครสมาชิกสำหรับนักพัฒนาอิสระและผู้ดูแลโครงการ Open Source
  * การยืนยันตัวตน (Identity / GitHub Repository Verification)

* **FR-5.2: การจัดการผลิตภัณฑ์และสัญญาอนุญาต (Product & Pricing Management)**
  * แบบฟอร์มกรอกข้อมูลแอปพลิเคชัน, อัปโหลดไฟล์ Binary/Installers, บันทึกการเปลี่ยนแปลง (Changelog)
  * ตัวเลือกกำหนดโมเดลราคา: One-Time Purchase, Pay-what-you-want, Open-Source Support Package, Add-ons

* **FR-5.3: แดชบอร์ดสถิติและการเงิน (Analytics & Payout Management)**
  * แสดงสถิติยอดจำหน่าย, จำนวน License ที่ถูกเปิดใช้งาน, คะแนนความพึงพอใจ
  * ระบบคำนวณส่วนแบ่งรายได้ (Revenue Share) และระบบแจ้งถอนเงินเข้าบัญชีธนาคาร (Payout Request)

---

## 4. ข้อกำหนดส่วนต่อประสานภายนอก (External Interface Requirements)

### 4.1 ส่วนต่อประสานกับผู้ใช้ (User Interfaces)
* ออกแบบตามหลัก Responsive Web Design รองรับการใช้งานทั้งบน Desktop, Tablet และ Mobile
* ใช้โทนสีที่สื่อถึงความมั่นคง โปร่งใส และยั่งยืน (Harmonious Modern Palette)
* เน้น Typography ที่อ่านง่าย มีการจัดลำดับข้อมูล (Visual Hierarchy) ชัดเจน
* มีหน้าตา Interactive เช่น ตัวเลื่อนปรับค่าใช้จ่ายใน Subscription Cost Calculator

### 4.2 ส่วนต่อประสานซอฟต์แวร์และฮาร์ดแวร์ (Software & Hardware Interfaces)
* **Payment Gateway API:** เชื่อมต่อกับผู้ให้บริการชำระเงินเพื่อรับสถานะ Webhook แบบเรียลไทม์
* **Cloud Storage CDN:** เชื่อมต่อกับ Secure Object Storage สำหรับจัดเก็บและแจกจ่ายไฟล์ติดตั้ง (Installers/Binaries) ที่มีระบบ Time-limited Signed URLs
* **Email Service (SMTP / Transactional Email API):** สำหรับส่ง License Key และใบเสร็จ

---

## 5. ข้อกำหนดที่ไม่ใช่เชิงฟังก์ชัน (Non-Functional Requirements)

### 5.1 ด้านประสิทธิภาพ (Performance Requirements)
* **NFR-P1:** หน้าแรก (Curated Catalog) และหน้าแสดงรายละเอียดแอปพลิเคชัน ต้องมีเวลาในการโหลดหน้าแรก (First Contentful Paint) ไม่เกิน 1.5 วินาที
* **NFR-P2:** ระบบค้นหาและตัวกรอง (Search & Filter) ต้องส่งผลลัพธ์กลับมาภายใน 100 มิลลิวินาที ภายใต้การค้นหาที่มีข้อมูลมากกว่า 50,000 รายการ
* **NFR-P3:** ระบบสร้าง License Key และยืนยันคำสั่งซื้อต้องประมวลผลเสร็จสิ้นภายใน 3 วินาที

### 5.2 ด้านความปลอดภัยและความน่าเชื่อถือ (Security & Privacy Requirements)
* **NFR-S1:** การรับส่งข้อมูลทั้งหมดต้องทำงานผ่านโพรโทคอล HTTPS (TLS 1.3)
* **NFR-S2:** ไม่มีการเก็บข้อมูลบัตรเครดิตลงในฐานข้อมูลของแพลตฟอร์ม (ปฏิบัติตามมาตรฐาน PCI-DSS ผ่าน Tokenization ของ Payment Gateway)
* **NFR-S3:** License Key ต้องสร้างด้วยอัลกอริทึมการลงลายมือชื่อดิจิทัล (เช่น Ed25519 หรือ RSA-SHA256) เพื่อป้องกันการปลอมแปลง
* **NFR-S4:** ป้องกันช่องโหว่ความปลอดภัยตามมาตรฐาน OWASP Top 10 (SQL Injection, XSS, CSRF, Rate Limiting สำหรับ API ป้องกัน Brute Force)

### 5.3 ด้านความพร้อมใช้งานและความยืดหยุ่น (Availability & Scalability)
* **NFR-A1:** ระบบต้องมี Service Uptime ไม่ต่ำกว่า 99.9% ต่อเดือน
* **NFR-A2:** สถาปัตยกรรมระบบต้องรองรับการขยายตัวในแนวนอน (Horizontal Scalability) เพื่อรองรับผู้ใช้งานพร้อมกัน (Concurrent Users) ได้อย่างน้อย 10,000 ผู้ใช้งาน

### 5.4 ด้านความสามารถในการบำรุงรักษาและการเข้าถึง (Maintainability & Accessibility)
* **NFR-M1:** โค้ดและ API ต้องมีเอกสารกำกับ (OpenAPI / Swagger Specs)
* **NFR-M2:** หน้าเว็บต้องรองรับมาตรฐานการเข้าถึง WCAG 2.1 ระดับ AA (รองรับการใช้งาน Screen Reader และ Contrast สีที่เหมาะสม)
