---
name: "Dr.พี่เป้ Math Academy"
description: "Bright, modern EdTech design system in vibrant royal blue and sky cyan for Dr.พี่เป้ (Computer Engineering) math tutoring across Primary, Lower Secondary, and Upper Secondary levels."
---

## Overview

**Dr.พี่เป้ Math Academy** ออกแบบมาเพื่อสร้างความเชื่อมั่นให้ผู้ปกครองและสร้างความสนุกสนานในการเรียนคณิตศาสตร์ให้กับนักเรียนยุคใหม่ (ประถมศึกษา มัธยมศึกษาตอนต้น และมัธยมศึกษาตอนปลาย) บุคลิกภาพของแบรนด์ผสานความเป็นมืออาชีพด้านตรรกะจากดีกรี Computer Engineering เข้ากับความสดใส เข้าถึงง่าย และทันสมัย

แนวทางการออกแบบใช้สไตล์ **Corporate / Modern EdTech** ที่สะอาด โปร่งสบายตา เน้นโทนสีฟ้าสดใสเป็นแกนหลัก ตัดกับสีส้ม Coral สำหรับจุดดึงดูดสายตาและปุ่มสำคัญ ใช้การจัดวางแบบ Bento และ Section ที่แบ่งระดับชั้นและรูปแบบการเรียนอย่างชัดเจน

## Colors

ชุดสีเน้นโทนสีฟ้าสดใสสไตล์คนรุ่นใหม่ โดยใช้สีน้ำเงิน-ฟ้า (`#004AC6` และ `#2563EB`) เป็นสีหลักเพื่อสื่อถึงความฉลาด ตรรกะ และความน่าเชื่อถือ เสริมด้วยสีฟ้า Sky Cyan (`#39B8FD`) เพื่อความสดใส และสีส้ม Coral (`#C45600` / `#F97316`) สำหรับป้ายกำกับและจุดเน้นสำคัญ รวมถึงสีเขียว LINE (`#06C755`) สำหรับปุ่มติดต่อผ่าน LINE โดยเฉพาะ พื้นหลังหลักใช้สีขาวอมฟ้าอ่อน (`#F8F9FF`) เพื่อลดความล้าสายตาและแยกชั้นการ์ดด้วยโทนสีฟ้าอ่อน (`#EFF4FF`, `#E5EEFF`)

```yaml
colors:
  primary: "#004AC6"
  on-primary: "#FFFFFF"
  primary-container: "#2563EB"
  on-primary-container: "#EEEFFF"
  secondary: "#006591"
  on-secondary: "#FFFFFF"
  secondary-container: "#39B8FD"
  on-secondary-container: "#004666"
  tertiary: "#8E3C00"
  on-tertiary: "#FFFFFF"
  tertiary-container: "#B54E00"
  on-tertiary-container: "#FFECE5"
  accent: "#F97316"
  on-accent: "#1C0A00"
  line-brand: "#05963F"
  on-line-brand: "#1A1A1A"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  error-container: "#FFDAD6"
  on-error-container: "#93000A"
  background: "#F8F9FF"
  on-background: "#0B1C30"
  surface: "#F8F9FF"
  surface-dim: "#CBDBF5"
  surface-bright: "#F8F9FF"
  surface-container-lowest: "#FFFFFF"
  surface-container-low: "#EFF4FF"
  surface-container: "#E5EEFF"
  surface-container-high: "#DCE9FF"
  surface-container-highest: "#D3E4FE"
  on-surface: "#0B1C30"
  surface-variant: "#DFE1F4"
  on-surface-variant: "#434655"
  outline: "#737686"
  outline-variant: "#C3C6D7"
  inverse-surface: "#213145"
  inverse-on-surface: "#EAF1FF"
  inverse-primary: "#B4C5FF"
```

## Typography

ระบบตัวอักษรเลือกใช้ฟอนต์ภาษาไทยที่อ่านง่ายและมีบุคลิกทันสมัยจาก Google Fonts:
- **Prompt** สำหรับหัวข้อ (`display-*`, `headline-*`, `title-*`, `label-*`) ให้รูปทรงเรขาคณิตที่คมชัด สื่อถึงความเป็นคนรุ่นใหม่และสายวิศวกรรม
- **Sarabun** สำหรับเนื้อหา (`body-*`) เพื่อความสบายตาในการอ่านรายละเอียดคอร์สเรียนและคำอธิบายบทเรียนยาวๆ
- **JetBrains Mono** สำหรับตัวเลข (`mono-*`) เช่น อัตราค่าเรียน คะแนนสอบ จำนวนชั่วโมง และสถิติ

```yaml
typography:
  display-lg:
    fontFamily: "Prompt"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 58px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Prompt"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.25px
  display-md:
    fontFamily: "Prompt"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: -0.25px
  display-md-mobile:
    fontFamily: "Prompt"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Prompt"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 42px
    letterSpacing: -0.2px
  headline-lg-mobile:
    fontFamily: "Prompt"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Prompt"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: 0px
  headline-md-mobile:
    fontFamily: "Prompt"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "Prompt"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Prompt"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Prompt"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Sarabun"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Sarabun"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Sarabun"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Prompt"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Prompt"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Prompt"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "JetBrains Mono"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "JetBrains Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

ใช้ระบบ **Fixed-Max-Width Grid** สำหรับ Desktop (ความกว้างสูงสุด `1200px` จัดกึ่งกลาง พร้อมระยะขอบ `24px`) และ **Fluid Grid** สำหรับ Mobile (`390px` พร้อมระยะขอบ `16px`) ยึดสเกลระยะห่างฐาน `4px` / `8px` อย่างเคร่งครัดเพื่อความสอดคล้องกันทั้งหน้าเว็บ ระหว่าง Section เว้นระยะห่าง `64px` บน Desktop และ `40px` บน Mobile เพื่อความโปร่งสบายตา

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 24px
```

## Elevation & Depth

ใช้กลยุทธ์ **Tonal Layers + Soft Tinted Shadows** เพื่อสร้างมิติที่ทันสมัยและสะอาดตา การ์ดข้อมูลวางบนพื้นหลัง `surface-container-lowest` (`#FFFFFF`) หรือ `surface-container-low` (`#EFF4FF`) บนพื้นหลังหน้าเว็บ `surface` (`#F8F9FF`) พร้อมขอบบางสี `outline-variant` และเงาฟุ้งโทนน้ำเงินจางๆ เฉพาะองค์ประกอบเด่น (เช่น Hero Card และแพ็กเกจแนะนำ) หลีกเลี่ยงเงาสีดำทึบ

## Shapes

ใช้ภาษาของรูปทรงแบบ **Dynamic Asymmetric** ที่ให้ความรู้สึกเป็นมิตรและทันสมัย: การ์ดหลักและ Bento Card ใช้ความโค้งมน `24px` (`rounded-xl`), การ์ดย่อยใช้ `16px` (`rounded-lg`), ปุ่มกดและช่องกรอกข้อมูลใช้ `12px` (`rounded-md`), และป้าย Tag หรือ Badge ใช้ทรงแคปซูล `9999px` (`rounded-full`)

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

การเคลื่อนไหวกระชับและตอบสนองไว เน้นเฉพาะ `transform`, `opacity` และสี เคารพการตั้งค่า `prefers-reduced-motion` ไม่ใช้แอนิเมชันวนซ้ำที่รบกวนสายตาขณะอ่านเนื้อหาคอร์สเรียน

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **น้ำเสียง (Tone of Voice):** เป็นกันเอง ฉลาด ชัดเจน และให้กำลังใจ ใช้คำแทนตัวผู้สอนว่า **"Dr.พี่เป้"** เพื่อสื่อถึงทั้งความเชี่ยวชาญระดับปริญญาเอก/วิศวกรรมคอมพิวเตอร์และความเข้าถึงง่ายเหมือนพี่ติวให้น้อง
- **การเขียนปุ่มและคำสั่ง:** ใช้คำกริยาที่ระบุผลลัพธ์ชัดเจน เช่น `ทัก LINE สมัครเรียน`, `จองทดลองเรียนฟรี`, `ดูตารางคอร์สและราคา`, `ส่งข้อมูลให้พี่เป้ติดต่อกลับ` (หลีกเลี่ยงคำว่า "ส่ง" หรือ "ตกลง" ลอยๆ)
- **ตัวเลขและราคา:** แสดงราคาเป็นเงินบาทพร้อมหน่วยชัดเจน (เช่น `฿350 / ชม.` หรือ `฿3,900 / คอร์ส`) โดยใช้ฟอนต์ `JetBrains Mono` คู่กับ `tabular-nums`

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
