# Factory Project Memory Changelog

ไฟล์นี้เป็นบันทึกแบบ append-only สำหรับการเปลี่ยนแปลงฐานความรู้ ห้ามลบหรือเขียนทับรายการเดิม

## รูปแบบรายการ

- วันที่และเวลา:
- Fact/Record ID:
- ค่าเดิม:
- ค่าใหม่:
- หลักฐาน/แหล่งอ้างอิง:
- เหตุผล:
- ผู้อนุมัติ:
- ผู้ดำเนินการ:

## 2026-07-29 - Initial canonical memory

- วันที่และเวลา: 2026-07-29 Asia/Bangkok
- Fact/Record ID: `SRC-*`, `PRJ-*`, `PLN-*`, `ZON-*`, `MAC-*`, `SYM-*`, `FLW-*`, `STR-*`, `ISO-*`, `FAS-*`, `CAL-*`, `QTE-*`, `GRD-*`, `CF-*`, `RSK-*`, `OI-*`, `CHK-*`, `NEXT-*`
- ค่าเดิม: ยังไม่มีฐานความรู้โรงงานแบบ canonical ใน repository
- ค่าใหม่: สร้าง `CORE.md`, เก็บสำเนาต้นทาง 3 ไฟล์ และสร้าง manifest พร้อม checksum
- หลักฐาน/แหล่งอ้างอิง: `sources/floor-plan-overlay-review.pdf`, `sources/submitted-plan-summary-th.md`, `sources/isowall-project-spec-th.md`
- เหตุผล: ทำให้ Codex อ่านบริบทโครงการที่ผ่านการประมวลผลก่อนทุกงาน ลดการปะปนระหว่างแบบยื่น ข้อเสนอออกแบบ และข้อมูลที่ยังรอตรวจ
- ผู้อนุมัติ: ผู้ใช้ ผ่านคำสั่งให้ implement แผนนี้
- ผู้ดำเนินการ: Codex
