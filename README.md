# CS422 Kernel Compilation and Code Modification

ผู้จัดทำ: Witchayut Silaprom  
รหัสนักศึกษา: [1660706282]  


## วัตถุประสงค์
ศึกษาการแก้ไข Source Code ของ Linux Kernel การ Compile
และการ Boot เข้า Kernel ที่สร้างเอง
โดยเพิ่มข้อความเฉพาะของผู้จัดทำใน Kernel log

## เหตุผลที่เลือกทำ
ต้องการเข้าใจขั้นตอนการสร้าง Kernel จาก Source Code
และตรวจสอบว่าการแก้ไขโค้ดส่งผลต่อ Kernel ที่ใช้งานจริงอย่างไร

## สภาพแวดล้อม
- Kali Linux บน VMware Workstation
- RAM ของเครื่องเสมือน 4 GB
- Source Code จากแพ็กเกจ linux-source-7.2
- รุ่น Kernel ที่สร้าง: 7.2.15-cs422

## โค้ดที่แก้ไข
ไฟล์ main.c ใน Repository นี้คัดลอกมาจาก init/main.c
ของ Linux Kernel โดยคงข้อความลิขสิทธิ์เดิมไว้

เพิ่มคำสั่งภายในฟังก์ชัน start_kernel
ถัดจากบรรทัด pr_notice("%s", linux_banner);

```c
pr_notice("CS422 Project by Witchayut Silaprom - Custom Kernel Booted\n");
```

คำสั่งนี้บันทึกข้อความลงใน Kernel log ระหว่างเริ่มต้นระบบ

## ขั้นตอนที่ดำเนินการ
1. ติดตั้งเครื่องมือสำหรับ Build และ Source Code
2. สำรองไฟล์ init/main.c แล้วเพิ่มข้อความ
3. ใช้ config ของ Kernel เดิมเป็นจุดเริ่มต้น
4. ตั้ง LOCALVERSION เป็น -cs422 และปิดข้อมูล Debug ที่ไม่จำเป็น
5. ปรับค่าคีย์สำหรับการ Build Kernel เอง
6. Compile และสร้างแพ็กเกจด้วยคำสั่งด้านล่าง
7. ติดตั้งแพ็กเกจ Kernel ที่สร้างได้
8. Reboot แล้วตรวจรุ่นและข้อความใน Kernel log

### คำสั่ง Compile
```bash
make -j2 bindeb-pkg
```

### คำสั่งติดตั้งที่ใช้
```bash
sudo dpkg -i ../linux-image-7.2.15-cs422_7.2.15-2_amd64.deb
```

## การตรวจสอบผล
```bash
uname -r
sudo dmesg | grep -F "CS422 Project"
```

ผลที่ได้:
```text
7.2.15-cs422
[    0.000000] CS422 Project by Witchayut Silaprom - Custom Kernel Booted
```

ผลนี้ยืนยันว่า Boot เข้า Kernel ที่สร้างเอง
และ Kernel ประมวลผลคำสั่งที่เพิ่มไว้จริง

## ปัญหาที่พบและวิธีแก้
ระหว่างสร้างแพ็กเกจพบว่าขาด Build dependencies
คือ debhelper-compat และ libdw-dev
จึงติดตั้งแพ็กเกจที่ขาดแล้วสั่ง Build อีกครั้งจนสำเร็จ

## การใช้ AI
ใช้ ChatGPT ช่วยแนะนำตำแหน่งแก้ไขโค้ด อธิบายคำสั่ง
และวิเคราะห์ข้อผิดพลาดระหว่าง Build
ผู้จัดทำดำเนินการแก้ไข Compile ติดตั้ง และตรวจผลในเครื่องเสมือนจริง

## ไฟล์ใน Repository
- main.c: Source Code ที่แก้ไข ตำแหน่งเดิมคือ init/main.c
- kernel-message.patch: ส่วนต่างระหว่างไฟล์เดิมกับไฟล์ที่แก้
- result.txt: ผลตรวจรุ่น Kernel และข้อความหลัง Boot
