# printing-control-mkg1000

โปรแกรม Windows ส่งข้อความจากไฟล์ `.txt` เข้าเครื่องพิมพ์ KEYENCE MK-G1000 สูงสุด 4 เครื่อง ผ่าน TCP พอร์ต 9004

## ข้อมูลโปรเจค

- Solution: `KEYENCE_inkjet_printing_control_DEMO.sln` — WinForms บน .NET Framework 4.8 (ห้ามเปลี่ยน framework)
- แพ็กเกจเป็นแบบ `packages.config`: restore ด้วย `msbuild -t:Restore -p:RestorePackagesConfig=true -p:SolutionDir=<repo>\`
- Build: `msbuild KEYENCE_inkjet_printing_control_DEMO\KEYENCE_inkjet_printing_control_DEMO.csproj -p:Configuration=Release`
- `Class/KeyenceConnectionManager.cs` แบ่งข้อความเป็น block และส่งคำสั่ง, `Class/KeyencePrinterConnector.cs` ต่อ TCP
- `UserControls/ucItem.cs` การ์ดเครื่องพิมพ์และการอ่านไฟล์, `UserControls/ucOverview.cs` ถามสถานะทุก 3 วินาที

## ข้อควรระวัง

- ห้ามต่อเครื่องพิมพ์จริงโดยไม่ถามผู้ใช้ ทดสอบกับเครื่องจำลองที่ `127.0.0.1` เท่านั้น
- ห้ามเปลี่ยนการแบ่ง block 01–04 โดยไม่ถาม ต้องตรงกับแบบพิมพ์ที่ตั้งไว้ในเครื่อง
- โปรแกรมลบไฟล์ใน Input Directory หลังส่งสำเร็จ อย่าทดสอบกับโฟลเดอร์จริงของลูกค้า
- `live_status.csv` ต้องอัปเดตเสมอ โปรแกรมอื่นอาจอ่านไฟล์นี้อยู่
- repo เป็น Public ห้ามใส่ชื่อหรือข้อมูลลูกค้า
