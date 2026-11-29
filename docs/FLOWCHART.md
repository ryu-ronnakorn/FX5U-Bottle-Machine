# Flowchart – FX5U Bottle Injection Machine (ladder v7)

Flowchart ภาษาไทย แบ่งเป็น 7 หน้า ใช้สัญลักษณ์มาตรฐาน ISO 5807 ทุกหน้าตรงกับ [`ladder/BottleMachine_ladder_v7.txt`](../ladder/BottleMachine_ladder_v7.txt)

| หน้า | เนื้อหา | ไฟล์ต้นฉบับ |
|---|---|---|
| 0 | [สัญลักษณ์ที่ใช้](#สัญลักษณ์ที่ใช้) | [`00-legend.mermaid`](flowchart/00-legend.mermaid) |
| 1 | [ภาพรวมและการเดินเครื่อง](#หน้า-1--ภาพรวมและการเดินเครื่อง) | [`01-main.mermaid`](flowchart/01-main.mermaid) |
| 2 | [รอบการฉีด 1 ขวด (M10–M15)](#หน้า-2--รอบการฉีด-1-ขวด) | [`02-injection-cycle.mermaid`](flowchart/02-injection-cycle.mermaid) |
| 3 | [ตรวจคุณภาพและคัดแยก (M18, M16, M17)](#หน้า-3--ตรวจคุณภาพและคัดแยก) | [`03-inspection.mermaid`](flowchart/03-inspection.mermaid) |
| 4 | [Alarm และ Reset](#หน้า-4--alarm-และ-reset) | [`04-alarm-reset.mermaid`](flowchart/04-alarm-reset.mermaid) |
| 5 | [หยุดเครื่อง (STOP)](#หน้า-5--หยุดเครื่อง-stop) | [`05-stop.mermaid`](flowchart/05-stop.mermaid) |
| 6 | [ล้างข้อมูล (CLEAR DATA)](#หน้า-6--ล้างข้อมูล-clear-data) | [`06-clear-data.mermaid`](flowchart/06-clear-data.mermaid) |
| 7 | [งานเบื้องหลังที่ทำทุกสแกน](#หน้า-7--งานเบื้องหลังที่ทำทุกสแกน) | [`07-background.mermaid`](flowchart/07-background.mermaid) |

**วิธีอ่าน:** เริ่มที่หน้า 1 กล่องขอบคู่ (Predefined Process) คือขั้นตอนที่อยู่อีกหน้าหนึ่ง วงกลม "หน้า N" คือให้ไปอ่านต่อที่หน้านั้น ส่วนวงกลมตัวอักษรเดียวกัน (เช่น A) คือจุดเดียวกันในหน้าเดียวกัน

**สีที่ใช้:** 🟦 เอาต์พุต Y · 🟩 ผู้ใช้กดปุ่มหรือทำเอง · 🟨 ตัวตั้งเวลา · 🟥 Alarm · 🟪 จอ HMI

---

## สัญลักษณ์ที่ใช้
![Legend](../assets/flowchart/00-legend.png)

## หน้า 1 · ภาพรวมและการเดินเครื่อง
![Page 1](../assets/flowchart/01-main.png)

## หน้า 2 · รอบการฉีด 1 ขวด
![Page 2](../assets/flowchart/02-injection-cycle.png)

## หน้า 3 · ตรวจคุณภาพและคัดแยก
![Page 3](../assets/flowchart/03-inspection.png)

## หน้า 4 · Alarm และ Reset
![Page 4](../assets/flowchart/04-alarm-reset.png)

## หน้า 5 · หยุดเครื่อง (STOP)
![Page 5](../assets/flowchart/05-stop.png)

## หน้า 6 · ล้างข้อมูล (CLEAR DATA)
![Page 6](../assets/flowchart/06-clear-data.png)

## หน้า 7 · งานเบื้องหลังที่ทำทุกสแกน
![Page 7](../assets/flowchart/07-background.png)
