# Project Charter: The One-Time Shop
**ชื่อโครงการ:** The One-Time Shop (ระบบพันธมิตรซอฟต์แวร์ยั่งยืน - Sustainable Software Movement)  
**รหัสโครงการ:** OTS-2026-DOC  
**เวอร์ชันเอกสาร:** 1.0.0  
**สถานะ:** Approved  
**วันที่:** 16 สิงหาคม 2026  

---

## 1. บทสรุปผู้บริหาร (Executive Summary)

ในยุคปัจจุบัน ตลาดซอฟต์แวร์ส่วนใหญ่ถูกครอบงำด้วยโมเดลการคิดค่าบริการแบบบอกรับสมาชิกรายเดือน/รายปี (Subscription-based model) ซึ่งสร้างภาระค่าใช้จ่ายระยะยาวที่ไม่สิ้นสุดให้แก่ผู้ใช้งาน (Subscription Fatigue) รวมถึงความไม่โปร่งใสในเรื่องค่าใช้จ่ายแฝง และการเข้าถึงซอฟต์แวร์แบบซื้อขาดที่นับวันยิ่งค้นหาได้ยากขึ้น ในขณะเดียวกัน นักพัฒนาอิสระ (Independent Developers) และผู้พัฒนาระบบโอเพนซอร์ส (Open-Source Developers) ประสบปัญหาการขาดแคลนช่องทางสร้างรายได้ที่มั่นคงและเป็นธรรม โดยไม่จำเป็นต้องบังคับผู้ใช้เข้าสู่ระบบ Subscription

**The One-Time Shop** จึงถูกริเริ่มขึ้นในฐานะ **Curated Software Marketplace & Sustainable Ecosystem** ที่มุ่งเน้นการรวบรวมและจัดจำหน่ายซอฟต์แวร์คุณภาพที่มีรูปแบบการชำระเงินที่โปร่งใสและเป็นมิตรกับผู้ใช้งานอย่างแท้จริง โดยเฉพาะ **ระบบการซื้อขาด (One-Time Purchase / Lifetime License)**, จ่ายตามการใช้งาน (Pay-per-use), จ่ายตามสมัครใจ (Pay-what-you-want) รวมถึงการสร้างรายได้สำหรับ Open Source ผ่านการจำหน่ายบริการดูแลรักษา (Paid Support) และส่วนเสริม (Add-ons) โครงการนี้จะสร้างมาตรฐานใหม่ด้วยระบบคัดกรองอัจฉริยะ ป้ายการันตีความโปร่งใส (Guarantee Badges) และเครื่องคำนวณเปรียบเทียบต้นทุนความคุ้มค่าระยะยาว (TCO Savings Calculator)

---

## 2. วิสัยทัศน์และพันธกิจ (Vision & Mission)

### 2.1 วิสัยทัศน์ (Vision)
> **“สร้างระบบนิเวศซอฟต์แวร์ที่ผู้ใช้มีทางเลือกที่โปร่งใสและคุ้มค่าตลอดอายุการใช้งาน นักพัฒนาได้รับผลตอบแทนอย่างเป็นธรรม และชุมชน Open Source สามารถเติบโตได้อย่างยั่งยืน”**

### 2.2 พันธกิจ (Mission)
1. **Curate & Verify:** คัดสรรซอฟต์แวร์คุณภาพที่มีสัญญาอนุญาตการใช้งานแบบซื้อขาดและโปร่งใส พร้อมติดป้ายรับรองความน่าเชื่อถือ (Guarantee & Sustainable Badges)
2. **Transparent Economics:** ปลดล็อกภาระค่าใช้จ่ายรายเดือนของผู้ใช้ ด้วยข้อมูลราคาที่ชัดเจน ไม่มีค่าธรรมเนียมแอบแฝง พร้อมเครื่องมือเปรียบเทียบต้นทุนเทียบกับระบบ Subscription
3. **Empower Developers:** สร้างแพลตฟอร์มที่เป็นธรรมให้นักพัฒนาอิสระและชุมชน Open-Source สามารถสร้างรายได้จากซอฟต์แวร์ บริการ Support และ Add-on โดยไม่ต้องพึ่งพา Platform ผูกขาด
4. **Alternative Ecosystem Expansion:** วางรากฐานระบบนิเวศทางเลือกที่รองรับ Cross-platform ตั้งแต่ PC (Windows, macOS, Linux) ไปจนถึง Android TV, อุปกรณ์ IoT และ Smart Devices

---

## 3. วัตถุประสงค์โครงการ (Project Objectives - SMART)

| มิติ | วัตถุประสงค์ (Objectives) | ตัวชี้วัดความสำเร็จ (KPIs) |
| :--- | :--- | :--- |
| **ความโปร่งใสและคุ้มค่า** | พัฒนาหน้ารายละเอียดและระบบคำนวณความคุ้มค่า (Subscription Cost Calculator) เพื่อแสดงต้นทุนที่ประหยัดได้ใน 1, 3 และ 5 ปี | ผู้ใช้งาน 100% สามารถตรวจสอบเงื่อนไขสัญญาอนุญาต (License Scope), นโยบายการอัปเดต และผลการเปรียบเทียบค่าใช้จ่ายได้ก่อนตัดสินใจซื้อ |
| **การคัดสรรและการันตี** | ติดตั้งระบบประเมินและป้ายรับรอง **Sustainable Software Badge** และ **Verified Lifetime Guarantee** บนหน้าคลังแอป | ซอฟต์แวร์ทุกตัวบนแพลตฟอร์มผ่านเกณฑ์การตรวจสอบสัญญาอนุญาตไม่มีค่าธรรมเนียมแอบแฝง 100% |
| **ระบบการค้นหาและคัดกรอง** | พัฒนาระบบ Multi-facet Filtering ที่สามารถแยกประเภทแอป, แพลตฟอร์ม (Windows, Mac, Linux, IoT), รูปแบบราคา (One-Time, Pay-per-use, Open Source + Support) | เวลาในการค้นหาซอฟต์แวร์ตามเงื่อนไขของผู้ใช้เฉลี่ยไม่เกิน 2 วินาที |
| **ระบบการชำระเงินซื้อขาด** | พัฒนาระบบออกใบอนุญาตและส่งมอบ License Key แบบอัตโนมัติทันทีหลังการชำระเงินเสร็จสิ้น | อัตราความสำเร็จในการส่งมอบ License และดาวน์โหลดสำเร็จ (Order-to-License Fulfillment) ≥ 99.9% ภายในเวลา < 5 วินาที |
| **การสนับสนุนนักพัฒนา** | สร้าง Developer Portal เพื่อสนับสนุนการลงทะเบียนซอฟต์แวร์และการสร้างรายได้จาก Paid Support/Add-on/Donation | ดึงดูดนักพัฒนาอิสระและโครงการ Open Source เข้าร่วมแพลตฟอร์มมากกว่า 100 ผลิตภัณฑ์ภายใน 6 เดือนแรก |

---

## 4. ขอบเขตโครงการ (Project Scope)

### 4.1 ขอบเขตงานที่ครอบคลุม (In-Scope)
* **1. หน้าคลังแอปคัดสรรและป้ายการันตี (Curated Catalog & Badges):**
  * หน้ารวมแอปพลิเคชันที่ผ่านการคัดสรร (Curated Showcase)
  * ระบบประเมินและแสดงคะแนนความยั่งยืน (Sustainable Software Score)
  * ป้ายการันตี (Badges): *Verified Lifetime*, *No Hidden Costs*, *Active Support Guarantee*, *Open Source Verified*
* **2. ระบบคัดกรองและค้นหาอัจฉริยะ (Smart Filter & Search):**
  * คัดกรองตามหมวดหมู่ (Productivity, Developer Tools, Graphics, Utilities ฯลฯ)
  * คัดกรองตามแพลตฟอร์ม (Windows, macOS, Linux, Android TV, IoT)
  * คัดกรองตามรูปแบบโมเดลการจ่ายเงิน (One-Time, Pay-per-use, Pay-what-you-want, Open-Source Support)
  * คัดกรองตามช่วงคะแนน Sustainable Score และช่วงราคา
* **3. หน้าแสดงรายละเอียดและราคา (Product Detail & Pricing Transparency):**
  * รายละเอียดฟีเจอร์, ภาพตัวอย่าง, ประวัติเวอร์ชัน (Changelog)
  * รายละเอียดความคุ้มครองของ License (Major/Minor Update policy, จำนวนเครื่องที่ติดตั้งได้, นโยบาย Support)
  * เครื่องคำนวณเปรียบเทียบต้นทุนเทียบกับ SaaS ทั่วไป (1 / 3 / 5 Year Savings Calculator)
  * ตัวเลือกซื้อบริการเสริม (Paid Add-on, Extended Support, Commercial License)
* **4. ระบบการสั่งซื้อและชำระเงินซื้อขาด (One-Time Checkout & License Engine):**
  * ช่องทางชำระเงินที่โปร่งใส (Credit/Debit Card, PromptPay QR, Stripe)
  * ระบบออกใบเสร็จรับเงินระบุเงื่อนไข "ซื้อขาดตลอดชีพ (Lifetime)" ชัดเจน
  * ระบบสร้างและส่งมอบ License Key และสิทธิ์ดาวน์โหลดไฟล์ติดตั้งดิจิทัลแบบอัตโนมัติ
* **5. พอร์ทัลนักพัฒนาและโมเดลสร้างรายได้โอเพนซอร์ส (Developer & Open-Source Portal):**
  * แผงควบคุมสำหรับจัดการแอปพลิเคชันและเวอร์ชัน
  * การตั้งค่าโมเดลรายได้ (ขาย Support, ขาย Add-on/Plugin, Sponsorship, Donation)
  * ระบบติดตามยอดขายและรายงานการจ่ายเงิน (Payout Reporting)
* **6. ระบบสมาชิกและคลังซอฟต์แวร์ส่วนตัว (User Library):**
  * เก็บรวบรวม License Key, ใบเสร็จรับเงิน, ลิงก์ดาวน์โหลด และประวัติการสั่งซื้อ

### 4.2 ขอบเขตงานที่ไม่ครอบคลุมในเฟสแรก (Out-of-Scope)
* การพัฒนา Native Package Manager / App Store Client แบบ Daemon ระดับ OS (จะอยู่ใน Roadmap เฟสถัดไป)
* การรองรับระบบตัดเงินอัตโนมัติแบบ Recurring Subscription (ปฏิเสธตามนโยบายหลักของแพลตฟอร์ม)
* การรับประกันการดูแลซอฟต์แวร์แทนตัวผู้พัฒนาต้นทาง (แพลตฟอร์มทำหน้าที่เป็นตัวกลางและผู้ตรวจสอบสัญญาอนุญาต)

---

## 5. แผนการดำเนินงานและหมุดหมายสำคัญ (Milestones & Timeline)

```mermaid
gantt
    title The One-Time Shop Project Roadmap
    dateFormat  YYYY-MM-DD
    section Phase 1: Planning & Design
    Project Charter & Requirements    :milestone, m1, 2026-08-16, 0d
    UI/UX Design & Prototype          :active, p1_1, 2026-08-17, 14d
    Database & Architecture Design    :active, p1_2, 2026-08-20, 10d
    section Phase 2: Core Platform
    Curated Catalog & Filter Engine   :p2_1, 2026-09-01, 21d
    Product Detail & TCO Calculator   :p2_2, 2026-09-15, 14d
    Guarantee & Sustainable Scoring   :p2_3, 2026-09-22, 10d
    section Phase 3: Commerce & License
    One-Time Payment Integration      :p3_1, 2026-10-01, 14d
    License Key Generator & Library   :p3_2, 2026-10-10, 14d
    section Phase 4: Dev Portal & Launch
    Developer Portal & Open-Source Monetization :p4_1, 2026-10-24, 21d
    QA, Security Audit & Beta Launch  :p4_2, 2026-11-15, 14d
    Public Launch (MVP)               :milestone, m2, 2026-12-01, 0d
```

| หมุดหมาย (Milestone) | รายละเอียดผลส่งมอบ | กำหนดเวลา |
| :--- | :--- | :--- |
| **M1: Baseline & Design Sign-off** | อนุมัติเอกสาร Requirement, Architecture, DB Design และ UI/UX Mockup | สัปดาห์ที่ 2 |
| **M2: Core Catalog & Filter MVP** | ระบบหน้าคลังแอป, ระบบคัดกรอง, ระบบแสดงคะแนนและป้ายการันตีเสร็จสมบูรณ์ | สัปดาห์ที่ 6 |
| **M3: Checkout & License Fulfillment** | ระบบชำระเงิน One-Time, ระบบออก License Key และคลังซอฟต์แวร์ส่วนตัว | สัปดาห์ที่ 10 |
| **M4: Developer Portal & OSS Engine** | ระบบลงทะเบียนแอปของนักพัฒนา, ระบบ Add-on/Support และแดชบอร์ดรายได้ | สัปดาห์ที่ 13 |
| **M5: Public Launch (v1.0)** | การทดสอบความปลอดภัย, การตรวจสอบคุณภาพ (QA) และการเปิดให้บริการจริง | สัปดาห์ที่ 16 |

---

## 6. บทบาทและความรับผิดชอบของผู้มีส่วนได้ส่วนเสีย (Stakeholders & RACI Matrix)

### 6.1 รายชื่อผู้มีส่วนได้ส่วนเสียหลัก
* **Project Sponsor / Product Owner:** ผู้กำหนดทิศทางเชิงกลยุทธ์ อนุมัติฟีเจอร์ และควบคุมงบประมาณ
* **Project Manager / Scrum Master:** ผู้ดูแลกระบวนการพัฒนา กำกับติดตามความคืบหน้า และบริหารความเสี่ยง
* **System Architect & Tech Lead:** ผู้ออกแบบสถาปัตยกรรมระบบ, โครงสร้างฐานข้อมูล และมาตรฐานความปลอดภัย
* **Software Engineers (Frontend / Backend):** ทีมพัฒนาฟังก์ชันตามข้อกำหนด
* **UI/UX Designer:** ผู้ออกแบบประสบการณ์ผู้ใช้และส่วนต่อประสานที่เน้นความโปร่งใสและสวยงาม
* **QA & Security Specialist:** ผู้ทดสอบระบบความปลอดภัย ความถูกต้องของธุรกรรม และการทำงานของระบบ
* **Developer Partners (Indie & Open Source):** กลุ่มนักพัฒนาผู้ส่งซอฟต์แวร์เข้าร่วมจำหน่าย
* **End Users (Consumers, Freelancers, SMEs):** ผู้ซื้อและใช้งานซอฟต์แวร์

### 6.2 RACI Matrix

| กิจกรรม / ผลส่งมอบ | Product Owner | Project Manager | Tech Lead | Dev Team | UI/UX | QA Team | Dev Partners |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| การกำหนดความต้องการและขอบเขต | **A** | **R** | C | C | C | I | C |
| ออกแบบ UI/UX และหน้ารายละเอียด/คลังแอป | C | I | I | I | **A/R** | I | C |
| ออกแบบสถาปัตยกรรมและฐานข้อมูล | I | I | **A/R** | C | I | I | I |
| พัฒนาระบบคัดกรองและป้ายการันตี | I | I | C | **A/R** | C | C | I |
| พัฒนาระบบ One-Time Checkout & License | I | I | C | **A/R** | I | C | I |
| การทดสอบระบบความปลอดภัยและฟังก์ชัน | I | I | C | C | I | **A/R** | I |
| อนุมัติการเผยแพร่ระบบ (Go-Live) | **A** | C | C | I | I | C | I |

*(คำอธิบาย: **R** = Responsible, **A** = Accountable, **C** = Consulted, **I** = Informed)*

---

## 7. การประเมินความเสี่ยงและมาตรการรับมือ (Risk Management)

| ความเสี่ยง (Risk) | ระดับผลกระทบ | โอกาสเกิด | มาตรการป้องกันและรับมือ (Mitigation Strategy) |
| :--- | :---: | :---: | :--- |
| **1. นักพัฒนาทอดทิ้งซอฟต์แวร์หลังขาย (Abandoned Software)** | สูง | ปานกลาง | บังคับใช้เกณฑ์การประเมิน Sustainable Score, ตรวจสอบประวัติการอัปเดต และมีกองทุนประกันความเสี่ยงคืนเงินตามเงื่อนไขหากผิดสัญญาภายในระยะเวลาที่กำหนด |
| **2. ความพยายามลักลอบแปลงเป็น Subscription แฝง** | สูง | ต่ำ | ตรวจสอบ Source/Binary และ License Agreement อย่างเข้มงวดก่อนอนุมัติขึ้น Store พร้อมระบบรายงาน (Report Violation) จากผู้ใช้ |
| **3. ปัญหาการละเมิดลิขสิทธิ์ / การแจกจ่าย License เถื่อน** | ปานกลาง | ปานกลาง | เข้ารหัสการสร้าง License Token, ผูกสิทธิ์การดาวน์โหลดกับบัญชีผู้ซื้อที่ได้รับการตรวจสอบสิทธิ์ (Authenticated Download URLs) |
| **4. ความลังเลของผู้ใช้ในการซื้อขาดราคาสูงกว่า 1 เดือนของ SaaS** | ปานกลาง | สูง | ชูฟีเจอร์ **Subscription Cost Calculator** เพื่อเน้นย้ำเงินที่ประหยัดได้ในระยะ 1, 3 และ 5 ปีอย่างเป็นรูปธรรม |

---

## 8. เกณฑ์การยอมรับและการปิดโครงการ (Project Success Criteria)
1. ทุกโมดูลหลัก (คลังแอปคัดสรร, ระบบคัดกรอง, หน้ารายละเอียดราคา, ระบบ One-Time Checkout, Developer Portal) พัฒนาและทดสอบผ่านเกณฑ์ Acceptance Criteria ทั้งหมด
2. ระบบมีความพร้อมใช้งานตามเกณฑ์ความปลอดภัย รองรับ SSL/TLS, เข้ารหัสข้อมูลธุรกรรม และผ่านการทดสอบช่องโหว่ OWASP Top 10
3. เอกสารคู่มือการใช้งาน เอกสาร API และเอกสารทางเทคนิคจัดทำครบถ้วนสมบูรณ์
4. มีการจัดตั้งระเบียบปฏิบัติการตรวจสอบซอฟต์แวร์ (Software Curation & Badge Audit Guidelines) เพื่อรองรับการเปิดรับนักพัฒนาในระยะยาว
