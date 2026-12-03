```markdown
# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time

## สมาชิกผู้พัฒนา
- นายปภาวิณ สืบวงษ์รุ่ง (รหัสนักศึกษา 6814952022 )

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
   ```bash
   docker-compose up -d
   ```

## ผลการทดสอบการทำงาน
### ภาพแสดงสถานะระบบตอนปกติ (Online)
<img width="594" height="301" alt="สกรีนช็อต 2026-12-03 095132" src="https://github.com/user-attachments/assets/b15ca640-d172-40e5-aacb-5226642aad70" />

### ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
<img width="593" height="362" alt="สกรีนช็อต 2026-12-03 095226" src="https://github.com/user-attachments/assets/2bf692bf-0782-4979-94c3-2106fb526f0b" />


```
