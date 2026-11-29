# CODESYS Robot Coordinates

สื่อการสอนระบบพิกัดของหุ่นยนต์ใน CODESYS SoftMotion Robotics (ACS, MCS, WCS, PCS, TCS) และการตั้งค่า `MC_SetCoordinateTransform`

- **Frame Step Viewer** (`frame-step-viewer.html`): ดูทีละ step ว่าแกนพิกัดเลื่อนและหมุนอย่างไร พร้อมกฎมือขวาและค่าที่ต้องใส่ใน FB
- **Conveyor Tracking** (`conveyor-tracking.html`): สไลด์อธิบาย MC_TrackConveyorBelt พร้อมภาพจำลอง 3D หุ่น 6 แกนกับสายพาน
- **Robot Coordinate Lab** (`robot-coordinate-lab.html`): จำลอง robot 3D, Manual Jog, ตั้ง WCS/PCS/TCS และเครื่องคำนวณ

เปิดใช้งานผ่าน GitHub Pages หรือดาวน์โหลดไฟล์ `.html` ไปเปิดในเบราว์เซอร์ได้เลย (ไม่ต้องติดตั้งอะไร)

## สูตรที่ใช้ (ยืนยันใน CODESYS 3.5.18.50 simulation, SM3 4.14)
- `CoordSystem := MCS`: p_WCS = R·p_MCS + t → ค่าคือตำแหน่งและทิศของ MCS เมื่อมองจาก WCS
- `CoordSystem := PCS_1`: q = Rᵀ·(p_WCS − t) → ค่าคือตำแหน่งและทิศของ PCS เมื่อมองจาก WCS
- R = Rz(A)·Ry(B)·Rz(C) (Euler Z-Y'-Z'' ตาม `MC_COORD_REF`)

> kinematics ในหน้าจำลองเป็นแบบทำให้ง่ายลงเพื่อการสอน ทิศบวกของข้อต่ออาจต่างจากเครื่องจริง ก่อนใช้งานกับเครื่องจริงควรทดสอบทุกครั้ง
