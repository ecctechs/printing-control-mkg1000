# 🖨️ printing-control-mkg1000

![version](https://img.shields.io/badge/version-1.0.0-blue) ![.NET Framework](https://img.shields.io/badge/.NET_Framework-4.8-512BD4) ![C# WinForms](https://img.shields.io/badge/C%23-WinForms-239120)

โปรแกรม Windows ส่งข้อความเข้าเครื่องพิมพ์อิงค์เจ็ท **KEYENCE MK-G1000** ได้พร้อมกันสูงสุด 4 เครื่อง ผ่านสาย LAN
วางไฟล์ `.txt` ลงโฟลเดอร์ของเครื่องไหน โปรแกรมจะส่งข้อความเข้าเครื่องนั้นให้เอง พร้อมแสดงสถานะและเก็บประวัติการส่ง

![หน้าหลัก](../docs/images/dashboard.png)

<sub>รูปจากการทดสอบกับเครื่องพิมพ์จำลอง ไม่ใช่เครื่องจริง</sub>

## ✨ ทำอะไรได้บ้าง

- **ส่งข้อความอัตโนมัติ** — เจอไฟล์ `.txt` ในโฟลเดอร์ Input แล้วส่งเข้าเครื่องพิมพ์เอง
- **ส่งข้อความเอง** — กดปุ่มดินสอ ✏️ พิมพ์ข้อความ แล้วกดส่ง
- **ดูสถานะเครื่อง** — พร้อมพิมพ์ เตือน ผิดพลาด หรือหลุดการเชื่อมต่อ
- **ต่อเครื่องใหม่ให้เอง** — เครื่องหลุดแล้วกลับมา ไม่ต้องเปิดโปรแกรมใหม่
- **เก็บประวัติ** — ทุกข้อความที่ส่งสำเร็จ พร้อมเวลา และบอกว่าส่งแบบ Auto หรือ Manual

## 🖥️ หน้าจอ

### หน้าหลัก

- **Queue Data / Waiting Print Detail** — ไฟล์และข้อความที่กำลังรอส่ง
- **Current Data / Latest Print Detail** — ไฟล์และข้อความล่าสุดที่ส่งสำเร็จ
- **Browse Output Status Path** — เลือกโฟลเดอร์เก็บไฟล์สถานะ `live_status.csv`
- **Open Output Status Directory** — เปิดโฟลเดอร์นั้น

### เพิ่มเครื่องพิมพ์

<img src="../docs/images/add-inkjet.png" alt="เพิ่มเครื่องพิมพ์" width="480">

- ใส่ชื่อ, IP, Port (ค่าเริ่มต้น 9004), โฟลเดอร์ Input และ Output
- ชื่อ, IP และโฟลเดอร์ ห้ามซ้ำกับเครื่องอื่น

## 🎨 สถานะและสี

| สี | สถานะ |
| :--- | :--- |
| 🟢 เขียว | Printable พร้อมพิมพ์ |
| 🟠 ส้ม | Warning มีคำเตือน เช่น หมึกใกล้หมด |
| 🔴 แดง | Error เครื่องผิดพลาด |
| ⚪ เทา | Disconnect, Stopped, Suspended หรือกำลังเปิด/ปิดเครื่อง |

## 📡 รูปแบบข้อความ

คั่นแต่ละส่วนด้วย `|` เช่น `L4|-F937|118-M250925015|25-09-25|15.25|200|`

| Block ในเครื่อง | ได้ข้อความ |
| :--- | :--- |
| 01 (บาร์โค้ด) | ทุกส่วนต่อกัน คั่นด้วยช่องว่าง |
| 02 | ส่วนที่ 1 + 2 → `L4-F937` |
| 03 | ส่วนที่ 3 → `118-M250925015` |
| 04 | ส่วนที่ 4 เป็นต้นไป → `25-09-25 15.25 200` |

ถ้าไม่มี `|` เลย ข้อความจะไปที่ block 01 อย่างเดียว

## 🔄 ระบบทำงานยังไง

```
ไฟล์ .txt ──▶ โฟลเดอร์ Input ──▶ โปรแกรม ──TCP 9004──▶ KEYENCE MK-G1000 (1–4 เครื่อง)
                                  │
                                  ├──▶ processing_log.txt   ประวัติการส่ง
                                  └──▶ live_status.csv      สถานะล่าสุดของทุกเครื่อง
```

1. ตรวจโฟลเดอร์ Input ทุก 2 วินาที เจอไฟล์แล้วรอ 10 วินาทีก่อนส่ง
2. ส่งสำเร็จ → บันทึกประวัติ แล้ว**ลบไฟล์ต้นทาง** ถ้าส่งไม่สำเร็จ ไฟล์จะยังอยู่และลองส่งใหม่
3. ถามสถานะเครื่องทุก 3 วินาที

## 🚀 เริ่มใช้งาน

**📋 ต้องมี:** Windows + .NET Framework 4.8, Visual Studio 2022 ขึ้นไป, เครื่อง MK-G1000 ในวง LAN เดียวกัน

**📦 ติดตั้ง**
1. clone repo แล้วเปิด `KEYENCE_inkjet_printing_control_DEMO.sln` ด้วย Visual Studio
2. คลิกขวาที่ Solution → Restore NuGet Packages

**⚙️ ตั้งค่า**
- ตั้งค่าเครื่องพิมพ์ตาม [คู่มือตั้งค่าเครื่องพิมพ์](../docs/manual/printer-setup.pdf) แล้วลอง `ping` ให้เจอ
- เพิ่มเครื่องและเลือกโฟลเดอร์จากหน้าโปรแกรม ค่าจะเก็บใน `inkjet_config.json` และ `appsettings.json` ข้างตัวโปรแกรม

**▶️ รัน / build**

กด Run (F5) ใน Visual Studio หรือใช้ Developer PowerShell:
```
msbuild KEYENCE_inkjet_printing_control_DEMO\KEYENCE_inkjet_printing_control_DEMO.csproj -p:Configuration=Release
```

## 🛠️ Tech Stack

| ส่วน | ใช้อะไร |
| :--- | :--- |
| โปรแกรม | C# WinForms, .NET Framework 4.8 |
| หน้าจอ | Guna.UI2 2.0.4.7, Ookii.Dialogs 4.0.0 |
| ข้อมูล | ไฟล์ JSON (Newtonsoft.Json 13.0.3), CSV, TXT |
| การสื่อสาร | TCP พอร์ต 9004 คำสั่ง `SB` `EV` `FR` `BE` `FS` |

## 📁 โครงสร้างโฟลเดอร์

```
KEYENCE_inkjet_printing_control_DEMO/   โปรแกรม (WinForms)
  Class/                                  ต่อเครื่องพิมพ์ ส่งคำสั่ง และเก็บค่าตั้งค่า
  UserControls/                           การ์ดเครื่องพิมพ์และหน้ารวม
  Data/                                   ตารางแปลรหัสสถานะ
KeyencePrinterSetup/                    โปรเจคและไฟล์ติดตั้ง MSI
docs/                                   คู่มือและรูปหน้าจอ
```

## ⚠️ ข้อจำกัด

- ไฟล์ติดตั้ง MSI เป็นรุ่นเก่า ยังไม่มีโค้ดแก้โปรแกรมดับ ต้อง build ใหม่ก่อนนำไปติดตั้ง
- โปรเจคตัวติดตั้งยังอ้างไฟล์จากเครื่องที่สร้างครั้งแรก ต้องเลือกไฟล์ใหม่ก่อน build
- ไม่มีไฟล์ `communication_errors.json` ใน repo เมื่อส่งไม่สำเร็จจึงเห็นแค่รหัส ไม่มีคำอธิบาย
- ถ้าเครื่องไม่ตอบกลับภายใน 5 วินาที โปรแกรมจะตัดการเชื่อมต่อ แล้วต่อใหม่และลองส่งใหม่เอง
- ข้อความส่งแบบ ASCII ภาษาไทยจะกลายเป็น `?`
- ปีในไฟล์ประวัติและสถานะเป็นไปตามภาษาของ Windows เครื่องที่ตั้งเป็นไทยจะได้ปี พ.ศ.

## 📚 เอกสาร

| ไฟล์ | คืออะไร |
| :--- | :--- |
| [docs/manual/user-manual.pdf](../docs/manual/user-manual.pdf) | คู่มือใช้งานโปรแกรม |
| [docs/manual/printer-setup.pdf](../docs/manual/printer-setup.pdf) | วิธีลงโปรแกรมและตั้งค่าในเครื่องพิมพ์ |
| [docs/manual/build-msi.pdf](../docs/manual/build-msi.pdf) | วิธีทำตัวติดตั้งแบบ MSI |
| [docs/images/flowchart.png](../docs/images/flowchart.png) | ผังการทำงานตอนออกแบบ (ปุ่ม Start / Stop ไม่มีในโปรแกรมจริง) |
| [KeyencePrinterSetup/KeyencePrinterSetup.msi](../KeyencePrinterSetup/KeyencePrinterSetup.msi) | ไฟล์ติดตั้งรุ่นเก่า |
