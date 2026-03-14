### ส่วนที่ 1: การออกแบบโครงสร้างฐานข้อมูล (Database Schema)

**ไฟล์ที่เกี่ยวข้อง:** `main.py` (ฟังก์ชัน `setup_database`)
**คำอธิบาย:** มีการปรับปรุงตาราง `Computer` โดยเพิ่มแอททริบิวต์ `IP_Address` เพื่อใช้เป็นข้อมูลอ้างอิงในการจับคู่เครื่องคอมพิวเตอร์กับผู้ใช้งานผ่านระบบเครือข่าย

**โค้ดที่นำไปใส่ในเอกสาร:**

```python
    # สร้างตาราง Computer โดยเพิ่มคอลัมน์ IP_Address (UNIQUE)
    cursor.execute("""
    CREATE TABLE Computer (
        Computer_ID INTEGER PRIMARY KEY AUTOINCREMENT,
        Computer_Name TEXT,
        IP_Address TEXT UNIQUE, 
        Status TEXT DEFAULT 'Online',
        Current_Member_ID INTEGER,
        FOREIGN KEY (Current_Member_ID) REFERENCES Person(Person_ID)
    )
    """)

    # ตัวอย่างการบันทึกข้อมูล IP Address ของแต่ละเครื่องเข้าสู่ระบบ
    pcs = [
        ('PC-01 (Your Mac)', '10.54.54.145', 'Online'),
        ('PC-02 (Friend 1)', '10.54.48.202', 'Online'),
        ('PC-03 (Friend 2)', '10.54.55.217', 'Online'),
        ('Local Test', '127.0.0.1', 'Online')
    ]

```

---

### ส่วนที่ 2: ระบบตรวจสอบและบันทึก IP อัตโนมัติ (Automated IP Tracking)

**ไฟล์ที่เกี่ยวข้อง:** `main.py` (ฟังก์ชัน `login`)
**คำอธิบาย:** เป็นส่วนประมวลผลหลัก (Backend Logic) เมื่อผู้ใช้งานทำการเข้าสู่ระบบสำเร็จ ตัวโปรแกรมจะใช้คำสั่ง `request.remote_addr` ของเฟรมเวิร์ก Flask เพื่อดึงหมายเลข IP ของเครื่อง Client ที่ส่งคำขอมา จากนั้นนำไปตรวจสอบกับฐานข้อมูลเพื่ออัปเดตสถานะของเครื่องนั้นๆ เป็น 'In Use' ทันที

**โค้ดที่นำไปใส่ในเอกสาร:**

```python
            if user_obj.role != "Admin":
                # 1. ดึง IP Address ของเครื่องที่ทำการเข้าสู่ระบบ
                user_ip = request.remote_addr
                
                # 2. ค้นหารหัสเครื่อง (Computer_ID) จาก IP Address ที่ระบุ
                cursor.execute("SELECT Computer_ID FROM Computer WHERE IP_Address = ?", (user_ip,))
                pc = cursor.fetchone()
                
                if pc:
                    # 3. อัปเดตสถานะเครื่องเป็น 'In Use' และบันทึกรหัสผู้ใช้งานปัจจุบัน
                    cursor.execute("""
                        UPDATE Computer SET Status = 'In Use', Current_Member_ID = ? WHERE Computer_ID = ?
                    """, (user_obj.id, pc["Computer_ID"]))
                    connect.commit()
                else:
                    # แจ้งเตือนกรณีใช้งานจากอุปกรณ์ที่ไม่อยู่ในระบบร้าน
                    flash(f"⚠️ กำลังใช้งานจากอุปกรณ์ที่ไม่ได้ลงทะเบียน (IP: {user_ip})")

```

---

### ส่วนที่ 3: การดึงข้อมูลเพื่อแสดงผลบน Monitor (Data Retrieval)

**ไฟล์ที่เกี่ยวข้อง:** `main.py` (ฟังก์ชัน `status`)
**คำอธิบาย:** การเขียนคำสั่ง SQL (Data Manipulation Language: DML) แบบ `LEFT JOIN` เพื่อดึงข้อมูลสถานะเครื่องคอมพิวเตอร์ โดยมีการเรียกคอลัมน์ `IP_Address` พ่วงมาด้วย เพื่อนำไปส่งมอบ (Render) ให้กับหน้าส่วนแสดงผล (Frontend)

**โค้ดที่นำไปใส่ในเอกสาร:**

```python
    # ดึงข้อมูลรหัสเครื่อง, หมายเลข IP, ชื่อเครื่อง, สถานะ และชื่อผู้ใช้งานที่กำลังล็อกอิน
    query = """
        SELECT c.Computer_ID, c.IP_Address, c.Computer_Name, c.Status, p.Full_Name 
        FROM Computer c 
        LEFT JOIN Person p ON c.Current_Member_ID = p.Person_ID
    """
    cursor.execute(query)
    computers = cursor.fetchall()

```

---

### ส่วนที่ 4: การแสดงผลบนหน้าจอผู้ดูแลระบบ (Frontend Display)

**ไฟล์ที่เกี่ยวข้อง:** `status.html`
**คำอธิบาย:** ใช้เทมเพลตเอนจิน Jinja2 ในการวนลูปอ่านค่าจากฐานข้อมูล และนำตัวแปร `IP_Address` ออกมาแสดงผลร่วมกับข้อมูลอื่นๆ ของเครื่องคอมพิวเตอร์ เพื่อให้ผู้ดูแลระบบสามารถตรวจสอบ IP ของแต่ละเครื่องได้แบบ Real-time บน Dashboard

**โค้ดที่นำไปใส่ในเอกสาร:**

```html
      {% for row in computers %}
        {# กำหนดค่าตัวแปรเพื่อรับข้อมูล IP Address จาก Backend #}
        {% set pc_ip = row['IP_Address'] %}
        {% set pc_name = row['Computer_Name'] %}
        {% set pc_status = row['Status'] %}
        {% set user_name = row['Full_Name'] %}
        
        <div class="...">
            <h2 class="text-xl font-bold text-gray-800">{{ pc_name }}</h2>
            
            {# ส่วนแสดงผลหมายเลข IP บนหน้าเว็บ #}
            <p class="text-xs text-gray-600 mb-2 font-mono">{{ pc_ip }}</p>
            
            <p class="{{ text_color }} font-bold uppercase tracking-wide">{{ pc_status }}</p>
        </div>
      {% endfor %}

```

---

คุณสามารถนำโครงสร้างทั้ง 4 ส่วนนี้ไปวางเรียงกันในรายงาน **บทที่ 4 (ผลการดำเนินงาน)** หรือ **บทที่ 3 (การออกแบบระบบ ส่วนของ User Interface และ Process Design)** ได้เลยครับ จะทำให้อาจารย์เห็น Flow การทำงานตั้งแต่ Database -> Backend -> Frontend ได้อย่างชัดเจนมากครับ!
