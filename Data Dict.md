## 1. ตาราง Person (ข้อมูลผู้ใช้งานระบบทั้งหมด)
รายละเอียด: เก็บข้อมูลพื้นฐานของผู้ใช้งานทุกคน เพื่อใช้ในการ Login และแยกประเภทผู้ใช้งาน
| ชื่อคอลัมน์ (Field Name) | ชนิดข้อมูล (Data Type) | คีย์ (Key) | เงื่อนไข (Constraints) | คำอธิบาย (Description) |
| :--- | :--- | :---: | :--- | :--- |
| Person_ID | INTEGER | PK | AUTOINCREMENT | รหัสประจำตัวผู้ใช้งาน (รันอัตโนมัติ) |
| Username | TEXT | - | NOT NULL, UNIQUE | ชื่อผู้ใช้งานสำหรับเข้าสู่ระบบ (ห้ามซ้ำ) |
| Password | TEXT | - | NOT NULL | รหัสผ่านสำหรับเข้าสู่ระบบ |
| Full_Name | TEXT | - | NOT NULL | ชื่อ-นามสกุลจริงของผู้ใช้งาน |
| Type | TEXT | - | NOT NULL, CHECK | ประเภทผู้ใช้งาน ('Member', 'Staff', 'Admin') |

## 2. ตาราง Member (ข้อมูลสมาชิกลูกค้าร้านเน็ต)
รายละเอียด: เก็บข้อมูลเฉพาะของลูกค้า โดยสืบทอด (Sub-type) มาจากตาราง Person
| ชื่อคอลัมน์ (Field Name) | ชนิดข้อมูล (Data Type) | คีย์ (Key) | เงื่อนไข (Constraints) | คำอธิบาย (Description) |
| :--- | :--- | :---: | :--- | :--- |
| Person_ID | INTEGER | PK, FK | REFERENCES Person | รหัสสมาชิกลูกค้า (เชื่อมโยงกับ Person_ID) |
| Phone_Number | TEXT | - | NOT NULL | เบอร์โทรศัพท์สำหรับติดต่อ |
| Remaining_Time | INTEGER | - | DEFAULT 0 | เวลาคงเหลือสำหรับใช้งานคอมพิวเตอร์ (หน่วย: วินาที) |

## 3. ตาราง Admin (ข้อมูลพนักงานและผู้จัดการ)
รายละเอียด: เก็บข้อมูลเฉพาะของพนักงาน/ผู้จัดการ โดยสืบทอด (Sub-type) มาจากตาราง Person
| ชื่อคอลัมน์ (Field Name) | ชนิดข้อมูล (Data Type) | คีย์ (Key) | เงื่อนไข (Constraints) | คำอธิบาย (Description) |
| :--- | :--- | :---: | :--- | :--- |
| Person_ID | INTEGER | PK, FK | REFERENCES Person | รหัสพนักงาน (เชื่อมโยงกับ Person_ID) |
| Role | TEXT | - | NOT NULL, CHECK | ตำแหน่งหน้าที่ ('Staff', 'Manager') |
| Salary | DECIMAL(10, 2)| - | DEFAULT 0.00 | เงินเดือนของพนักงาน |

## 4. ตาราง Computer (ข้อมูลเครื่องคอมพิวเตอร์)
รายละเอียด: เก็บข้อมูลและสถานะของเครื่องคอมพิวเตอร์ภายในร้าน
| ชื่อคอลัมน์ (Field Name) | ชนิดข้อมูล (Data Type) | คีย์ (Key) | เงื่อนไข (Constraints) | คำอธิบาย (Description) |
| :--- | :--- | :---: | :--- | :--- |
| Computer_ID | INTEGER | PK | AUTOINCREMENT | รหัสประจำเครื่องคอมพิวเตอร์ (รันอัตโนมัติ) |
| Machine_Name | TEXT | - | NOT NULL, UNIQUE | ชื่อเครื่องคอมพิวเตอร์ (เช่น COM-01) |
| Status | TEXT | - | DEFAULT 'Available' | สถานะเครื่อง ('Available', 'Occupied', 'Maintenance') |
| Grid_Row | INTEGER | - | DEFAULT 1 | ตำแหน่งแถวของเครื่อง (สำหรับแสดงผล UI) |
| Grid_Col | INTEGER | - | DEFAULT 1 | ตำแหน่งคอลัมน์ของเครื่อง (สำหรับแสดงผล UI) |

## 5. ตาราง Transaction (ประวัติการทำธุรกรรม/การเติมเงิน)
รายละเอียด: เก็บประวัติการเติมเงินเวลาของลูกค้า เพื่อให้ตรวจสอบย้อนหลังได้
| ชื่อคอลัมน์ (Field Name) | ชนิดข้อมูล (Data Type) | คีย์ (Key) | เงื่อนไข (Constraints) | คำอธิบาย (Description) |
| :--- | :--- | :---: | :--- | :--- |
| Transaction_ID | INTEGER | PK | AUTOINCREMENT | รหัสใบเสร็จ/การทำรายการ (รันอัตโนมัติ) |
| Transaction_Type | TEXT | - | NOT NULL, CHECK | ประเภทรายการ ('Topup', 'Payment') |
| Payment_Method | TEXT | - | NOT NULL, CHECK | วิธีการชำระเงิน ('Cash', 'QRCode') |
| Amount | DECIMAL(10, 2)| - | NOT NULL | จำนวนเงินที่ชำระ (บาท) |
| Time_Added_Seconds| INTEGER | - | NOT NULL, DEFAULT 0 | จำนวนเวลาที่ได้รับเพิ่มจากการเติมเงิน (วินาที) |
| Timestamp | DATETIME | - | DEFAULT CURRENT_TIMESTAMP | วันและเวลาที่ทำรายการ |
| Member_ID | INTEGER | FK | NOT NULL, REFERENCES Member | รหัสลูกค้าที่ทำการเติมเงิน |
| Admin_ID | INTEGER | FK | REFERENCES Admin | รหัสพนักงานที่ทำรายการรับเงิน |

## 6. ตาราง Session (ประวัติการใช้งานคอมพิวเตอร์)
รายละเอียด: เก็บข้อมูลการเปิด-ปิดเครื่องของลูกค้า เพื่อนำไปคำนวณการหักเวลา
| ชื่อคอลัมน์ (Field Name) | ชนิดข้อมูล (Data Type) | คีย์ (Key) | เงื่อนไข (Constraints) | คำอธิบาย (Description) |
| :--- | :--- | :---: | :--- | :--- |
| Session_ID | INTEGER | PK | AUTOINCREMENT | รหัสรอบการใช้งาน (รันอัตโนมัติ) |
| Start_Time | DATETIME | - | DEFAULT CURRENT_TIMESTAMP | วันและเวลาที่เริ่มใช้งานเครื่อง (เข้าสู่ระบบ) |
| End_Time | DATETIME | - | - | วันและเวลาที่เลิกใช้งานเครื่อง (ออกจากระบบ) |
| Total_Usage_Seconds| INTEGER | - | - | จำนวนเวลาที่ใช้งานไปทั้งหมดในรอบนี้ (วินาที) |
| Member_ID | INTEGER | FK | NOT NULL, REFERENCES Member | รหัสลูกค้าที่ใช้งานเครื่อง |
| Computer_ID | INTEGER | FK | NOT NULL, REFERENCES Computer| รหัสเครื่องคอมพิวเตอร์ที่ถูกใช้งาน |
