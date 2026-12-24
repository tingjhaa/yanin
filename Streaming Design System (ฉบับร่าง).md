[**Streaming**](#overview) [แนวทาง](#guidelines) [Components](#components) [Resources](#tokens) [Prototype](https://claude.ai/artifact/SrEech8NyYGQ338xhqWpsi)

**Design** [ภาพรวม](#overview) [มีอะไรใหม่](#news) [แนวทาง](#guidelines) [Resources](#tokens)

# ออกแบบแอปซื้อขายที่ชัดเจนและมั่นใจได้บน Streaming

[แนวทางการออกแบบ สี ตัวอักษร ระยะห่าง และกติกาของ component ฉบับร่าง อ่านแนวทาง Aa](#guidelines) [Design resources Token แบบ JSON สำหรับส่งต่อให้นักพัฒนา ดู token { }](#tokens) [Prototype ส่งคำสั่งซื้อขาย ลองตั้งแต่ดูราคาจนถึงยืนยันคำสั่ง ด้วยข้อมูลสมมติ เปิด prototype ตรวจสอบคำสั่ง](https://claude.ai/artifact/SrEech8NyYGQ338xhqWpsi)

## สำรวจ components

[ซื้อ **ปุ่ม**](#rules) [35.25 **ช่องกรอกราคา**](#rules) [▲ +1.25 **ราคาตลาด**](#rules) [✓ จับคู่แล้ว **สถานะคำสั่ง**](#rules)

## มีอะไรใหม่

- **สีหลักใหม่ #3B5BFD**\
  สดและสว่างขึ้น ยังเป็นสีชั่วคราว
- **จัดหน้าใหม่**\
  เข้าถึงแนวทาง component และ token ได้จากหน้าเดียว

## แนวทาง

สำหรับแอปซื้อขายหุ้นและ TFEX สีแบรนด์ยังไม่ใช่ CI

### สี

สีแบรนด์

### สีแบรนด์

brand/50\
#eff2ff

brand/100\
#dce1ff

brand/300\
#93a5fe

brand/500\
#3b5bfd

brand/700\
#2940b1

brand/900\
#182465

### สีตามหน้าที่

| Token | ใช้กับ | ค่า | Contrast บน surface |
| --- | --- | --- | --- |
| canvas | พื้นหลังแอป | #f8fafc | พื้นหลัง |
| surface | การ์ด ตาราง | #fff | พื้นหลัง |
| elevated | ปุ่มรอง เมนู | #f1f5f9 | พื้นหลัง |
| border | เส้นขอบ | #64748b | NaN:1 ✕ ไม่ผ่าน (3:1) |
| text | ข้อความหลัก | #0f172a | NaN:1 ✕ ไม่ผ่าน (4.5:1) |
| muted | ข้อความรอง | #475569 | NaN:1 ✕ ไม่ผ่าน (4.5:1) |
| brand | ปุ่มหลัก focus | #3b5bfd | NaN:1 ✕ ไม่ผ่าน (3:1) |
| up | ราคาขึ้น | #15803d | NaN:1 ✕ ไม่ผ่าน (4.5:1) |
| down | ราคาลง | #b91c1c | NaN:1 ✕ ไม่ผ่าน (4.5:1) |
| flat | ราคาคงที่ | #8a5a00 | NaN:1 ✕ ไม่ผ่าน (4.5:1) |
| ceiling | ราคาเพดาน | #7b2cbf | NaN:1 ✕ ไม่ผ่าน (4.5:1) |
| floor | ราคาพื้น | #00697a | NaN:1 ✕ ไม่ผ่าน (4.5:1) |

## ตัวอักษรและพื้นฐาน

35.25 display 32/40

พอร์ตของฉัน title 24/32

ข้อความหลัก body 16/24

ข้อมูลในตาราง 1,234.5000 data 14/20

คำอธิบาย caption 12/16

หัวเรื่อง: Anuphan · เนื้อหาและตัวเลข: IBM Plex Sans Thai Looped ตัวเลขกว้างเท่ากัน\
ระยะห่าง: 4, 8, 12, 16, 24, 32 · มุมโค้ง: 8 (ปุ่ม), 12 (การ์ด) · ปุ่มกดอย่างน้อย 44×44 · เคลื่อนไหว 150–250ms และปิดได้ตาม reduced motion

## สถานะของ component

ราคา 35.25 ⚠ ตัวอย่าง error: ราคาเกินช่วงซื้อขาย

▲ +1.25 ขึ้น ▼ -0.30 ลง ● 0.00 คงที่ ⤒ Ceiling ⤓ Floor

⏳ รอจับคู่ ◐ จับคู่บางส่วน ✓ จับคู่แล้ว ✕ ยกเลิก

### กติกาของแต่ละ component

| Component | สถานะที่ต้องมี | ข้อกำหนด |
| --- | --- | --- |
| Text / Price Input | default, focus, error, disabled | label ค้างเสมอ, ทศนิยม 4 ตำแหน่ง |
| Dropdown | เปิด, ค้นหา, ไม่พบ | พิมพ์ค้นหาด้วยคีย์บอร์ดได้ |
| Data Table | loading, ว่าง, error, ข้อมูลล่าช้า | sticky header, เลื่อนแนวนอน |
| Order Ticket | ซื้อ, ขาย, ตรวจสอบ, ส่งไม่สำเร็จ | ลำดับ focus ชัด, ยืนยันก่อนส่ง |
| Modal / Tooltip | เปิด, ปิด | Esc ปิดได้, modal กัก focus |
| Tabs | เลือก, ไม่เลือก, focus | เลื่อนด้วยปุ่มลูกศร |
| Toast / Badge | สำเร็จ, เตือน, ผิดพลาด | มีไอคอนและข้อความ, role="status" |
| Chart | loading, ว่าง, error | มีข้อความสรุปแทนกราฟ |

## Token

{\
"primitive": {\
"brand-50": "#eff2ff",\
"brand-100": "#dce1ff",\
"brand-300": "#93a5fe",\
"brand-500": "#3b5bfd",\
"brand-700": "#2940b1",\
"brand-900": "#182465"\
},\
"semantic": {\
"canvas": "#f8fafc",\
"surface": "#fff",\
"elevated": "#f1f5f9",\
"border": "#64748b",\
"text": "#0f172a",\
"muted": "#475569",\
"brand": "#3b5bfd",\
"up": "#15803d",\
"down": "#b91c1c",\
"flat": "#8a5a00",\
"ceiling": "#7b2cbf",\
"floor": "#00697a"\
},\
"space": \[\
4,\
8,\
12,\
16,\
24,\
32\
\],\
"radius": {\
"control": 8,\
"card": 16\
}\
} /\* Tailwind CSS v4, ค่าของธีมที่เห็นอยู่ \*/\
@import "tailwindcss";\
@theme {\
--color-brand-50: #eff2ff;\
--color-brand-100: #dce1ff;\
--color-brand-300: #93a5fe;\
--color-brand-500: #3b5bfd;\
--color-brand-700: #2940b1;\
--color-brand-900: #182465;\
--color-canvas: #f8fafc;\
--color-surface: #fff;\
--color-elevated: #f1f5f9;\
--color-border: #64748b;\
--color-content: #0f172a;\
--color-muted: #475569;\
--color-brand: #3b5bfd;\
--color-up: #15803d;\
--color-down: #b91c1c;\
--color-flat: #8a5a00;\
--color-ceiling: #7b2cbf;\
--color-floor: #00697a;\
}

ระยะห่างตรงกับคลาส Tailwind: 4=1, 8=2, 12=3, 16=4, 24=6, 32=8, 48=12, 64=16 · ปุ่ม rounded-lg · การ์ด rounded-2xl

**แนวทาง** [สี](#colors) [ตัวอักษร](#type) [Components](#rules)

**Resources** [Design tokens](#tokens) [Prototype](https://claude.ai/artifact/SrEech8NyYGQ338xhqWpsi)

ฉบับร่างเพื่อใช้ออกแบบ ไม่ใช่เอกสารทางการของ Settrade