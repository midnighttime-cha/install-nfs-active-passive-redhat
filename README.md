# วิธีตั้งตั้ง และตั้งค่า NFS แบบ Active/Passive บน Redhat Enterprise 9.7
1. เตรียม Disk บน Node ใด Node หนึ่ง (เช่น nfs-01)
2. ปิดการใช้งาน NFS Service ปกติ (ทำทั้ง 2 Nodes)
3. สร้าง Resource Group บน Pacemaker (ทำที่ nfs-01)
4. ตรวจสอบสถานะ

## 1. เตรียม Disk บน Node ใด Node หนึ่ง (เช่น nfs-01)
สมมติว่า Shared Disk ของคุณคือ /dev/sdb (ตรวจสอบด้วยคำสั่ง lsblk)
1.1. สร้าง Partition และ Format (ทำที่ nfs-01 เท่านั้น):
```bash
mkfs.xfs /dev/sdb1
```
1.2. สร้างจุด Mount Point (ทำทั้ง 2 Nodes):
```bash
mkdir -p /data/nfs
```
1.3. สร้างโฟลเดอร์สำหรับเก็บ Metadata ของ NFS (ทำที่ nfs-01): เพื่อให้สถานะการ Lock ไฟล์ของ NFS ต่อเนื่องเวลาเกิด Failover เราต้องมีที่เก็บข้อมูลส่วนนี้บน Shared Disk
```bash
mount /dev/sdb1 /data/nfs
mkdir /data/nfs/nfsinfo
umount /data/nfs
```
## 2. ปิดการใช้งาน NFS Service ปกติ (ทำทั้ง 2 Nodes)
เราต้องป้องกันไม่ให้ OS เรียก NFS ขึ้นมาเองตอน Boot แต่จะให้ Pacemaker เป็นคนสั่งรัน:
```bash
systemctl disable --now nfs-server
```
## 3. ปิดการใช้งาน NFS Service ปกติ (ทำทั้ง 2 Nodes)
```bash
systemctl disable --now nfs-server
```
## 4. สร้าง Resource Group บน Pacemaker (ทำที่ nfs-01)
```bash
# 1. ปิด STONITH ชั่วคราว (หากยังไม่มี Fencing Hardware)
pcs property set stonith-enabled=false

# 2. สร้าง Virtual IP (เปลี่ยน IP เป็นเลขที่ว่างในวงของคุณ)
pcs resource create VirtualIP ocf:heartbeat:IPaddr2 ip=192.168.1.100 cidr_netmask=24 op monitor interval=30s

# 3. สร้าง Resource สำหรับ Mount Disk
pcs resource create NFS_FS ocf:heartbeat:Filesystem device="/dev/sdb1" directory="/data/nfs" fstype="xfs"

# 4. สร้าง Resource สำหรับ NFS Server
pcs resource create NFS_Server ocf:heartbeat:nfsserver nfs_shared_infodir="/data/nfs/nfsinfo" nfs_no_notify=true

# 5. รวมเข้ากลุ่มเดียวกันชื่อ "nfsgroup"
pcs resource group add nfsgroup VirtualIP NFS_FS NFS_Server
```
## 4. ตรวจสอบสถานะ
```bash
pcs status
```
