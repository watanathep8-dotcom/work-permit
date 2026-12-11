# ลายเซ็นตรวจสอบหลังเสร็จงานอัตโนมัติ Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans (recommended) to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** เมื่อ จป. ลงชื่อการตรวจสอบหลังเสร็จงาน ระบบเติมลายเซ็นของผู้รับผิดชอบงานและเจ้าของพื้นที่ พร้อมเวลาเดียวกับ จป. ลงในช่องหลังเสร็จงานที่ยังว่าง

**Architecture:** ให้ Apps Script เป็นแหล่งสร้างข้อมูลตราประทับอัตโนมัติใน `inspections` ภายใต้ lock เดียวกับการบันทึก review โดยติดตัวระบุ `safety_after_auto`; หน้า view และ print ใช้ตัวระบุนี้จับคู่กับไฟล์ลายเซ็นอนุมัติเดิมของแต่ละบุคคลเพื่อแสดงภาพลายเซ็นโดยไม่คัดลอก data URL ลงชีต

**Tech Stack:** Google Apps Script, Google Sheets-backed API, vanilla JavaScript frontend, Node-based repository tests

**Spec:** `docs/superpowers/specs/2026-12-11-after-work-auto-signatures-design.md`

## Global Constraints

- เติมเฉพาะช่อง `contractor.after` และ `owner.after` ที่ยังไม่มีชื่อ
- ใช้ค่า `at` เดียวกับ `inspections.safety.after.at`
- ไม่เขียนทับข้อมูลหลังเสร็จงานเดิม
- ใช้ไฟล์ลายเซ็นอนุมัติเดิมของแต่ละแถวในการแสดงผล
- ไม่เปลี่ยนกติกาลายเซ็นก่อนเริ่มงาน/ระหว่างทำงาน หรือสิทธิ์การปิดงาน

## Review Focus

- จป. ลงชื่อครั้งแรก: สองแถวถูกเติมพร้อม timestamp เดียวกัน — ทดสอบใน `test/e2e.test.js`
- มีลายเซ็นหลังเสร็จงานเดิมเพียงแถวเดียว: แถวนั้นไม่ถูกทับ แต่อีกแถวถูกเติม — ทดสอบใน `test/e2e.test.js`
- ไม่มีลายเซ็นอนุมัติเดิมของผู้รับผิดชอบ/เจ้าของพื้นที่: ยังบันทึกชื่อและเวลาได้ แต่ไม่สร้างภาพผิดคน — ทดสอบการแสดงผลใน `test/workdone.test.js`
- ใบ permit แบบ workflow และ legacy: workflow ใช้ภาพ approval signature ส่วน legacy ไม่แสดงภาพปลอม — ทดสอบใน `test/workdone.test.js`
- การบันทึกซ้ำ/คำขอพร้อมข้อมูลเดิม: ผลลัพธ์คงเดิมและไม่เปลี่ยน timestamp — ทดสอบใน `test/e2e.test.js`

---

### Task 1: เพิ่ม failing API tests สำหรับ auto-fill

**Files:**
- Modify: `test/e2e.test.js` บริเวณชุดทดสอบ review/close
- Modify: `test/workdone.test.js` บริเวณชุดทดสอบ `inspect_sign`/review

**Interfaces:**
- Consumes: `save_review` action และ fixture permit ที่มี `responsible_id`, `area_owner_id`, approval timestamps
- Produces: assertions สำหรับ `inspections.contractor.after`, `inspections.owner.after`, `source`, และเวลาเดียวกับ `safety.after`

- [ ] **Step 1: เขียน test ที่ตรวจการเติมสองแถวหลัง จป. ลงชื่อ**
- [ ] **Step 2: เขียน test ที่ตรวจไม่ทับข้อมูลเดิมและเติมเฉพาะแถวที่ว่าง**
- [ ] **Step 3: รัน `node test/e2e.test.js` และ `node test/workdone.test.js` เพื่อยืนยันว่า test ใหม่ fail เพราะ backend ยังไม่เติมข้อมูล**

### Task 2: ทำ auto-fill ใน Apps Script

**Files:**
- Modify: `apps-script/Permits.gs` ใน `apiSaveReview_` และ helper ที่เกี่ยวข้องถ้าจำเป็น

**Interfaces:**
- Consumes: review payload ที่มี `inspections.safety.after.name/at` และ permit approval identity fields
- Produces: persisted inspection records `{name, at, source: 'safety_after_auto'}` สำหรับ `contractor.after` และ `owner.after`

- [ ] **Step 1: เพิ่ม logic ขั้นต่ำหลัง merge inspections และก่อน `writeRow_`**
- [ ] **Step 2: จำกัด logic ให้ทำงานเมื่อ safety after มีชื่อและเวลา และใช้ค่า timestamp เดียวกัน**
- [ ] **Step 3: ข้ามช่องที่มีชื่ออยู่แล้ว และข้ามแถวที่ไม่มีผู้อนุมัติใน workflow**
- [ ] **Step 4: รัน test ของ Task 1 ให้ผ่าน**

### Task 3: แสดงภาพลายเซ็นที่ถูกคนในหน้า view และ print

**Files:**
- Modify: `docs/assets/js/pages/view.js` ใน `inspectionCell`
- Modify: `docs/assets/js/pages/print.js` ใน `inspectionCell`
- Modify: `test/workdone.test.js` assertions ที่ตรวจ source และ image selection

**Interfaces:**
- Consumes: inspection record ที่มี `source: 'safety_after_auto'`, `sg.resp`, และ `sg.area`
- Produces: after-work cell ที่แสดงชื่อและเวลา จป. แต่ใช้ภาพ approval signature ของแถว contractor/owner

- [ ] **Step 1: เพิ่ม failing source assertions ว่า after auto record เลือก `approvalRecord` ของแถวนั้น**
- [ ] **Step 2: ปรับ view/print ให้ใช้ approval image เฉพาะ auto record และไม่ fallback เป็นภาพ จป.**
- [ ] **Step 3: รัน `node test/workdone.test.js` และ `node test/frontend.test.js` ให้ผ่าน**

### Task 4: ตรวจทั้งชุดและส่งมอบ

**Files:**
- No production files beyond Tasks 1–3

- [ ] **Step 1: รัน `node test/e2e.test.js`**
- [ ] **Step 2: รัน `node test/workflow.test.js`**
- [ ] **Step 3: รัน `node test/workdone.test.js` และ `node test/frontend.test.js`**
- [ ] **Step 4: ตรวจ `git diff --check` และ syntax frontend ตามคำสั่งของ repository**
- [ ] **Step 5: ตรวจสถานะ git และสรุปไฟล์/ผลทดสอบก่อน commit หรือ push ตามสิทธิ์ที่ผู้ใช้อนุมัติ**
