# BUDSIR-TIPITAKA-XML-JSON
BUDSIR-7 Pali Tipitaka in TEI-XML and JSON datasets for digital archive and cross-script pipelines. A structured collection and conversion pipeline for the **BUDSIR 7** Pali Tipitaka dataset in **TEI-XML** and **JSON** formats, built for long-term digital preservation, static/in-memory web readers, and cross-script processing.

Archival Windows disc package on Internet Archive: [budsir7-for-windows](https://archive.org/details/budsir7-for-windows)

---

## Background & Recovery Story

This dataset began when an original **BUDSIR** CD-ROM—complete with its user manual—was discovered in a Dhamma library. Ripping and preserving legacy optical disc archives turned out to be a long haul:

* **Scarce CD/DVD drives:** Working optical drives are increasingly hard to find and maintain in modern setups.
* **Legacy software & environment:** The original reader software was built for older Windows environments and legacy runtime assumptions.
* **Encoded / proprietary disc layout:** Extracting clean, usable text required overcoming legacy packaging, encoding, and structural hurdles before converting content into open, durable formats (`TEI-XML` and `JSON`).

The raw disc recovery package is archived on the Internet Archive at [budsir7-for-windows](https://archive.org/details/budsir7-for-windows).

---

## Repository Structure

* `budsir-lang-xml/` — Source **TEI.2** XML files (e.g., `115-Patimokkhapali.xml`) preserving `<ref ed="BUDSIR" n="..."/>` volume/page/item markers and paragraph text.
* `scripts/` — Python conversion scripts for transforming XML into structured JSON, compressed archives, and SQLite databases.
* `budsir-lang-json/` (or `dist/`) — Derived JSON outputs designed for fast in-memory loading, search, comparison, and cross-script transliteration pipelines.

---

## Thai Summary (สรุปภาษาไทย)

**BUDSIR-TIPITAKA-XML-JSON** คือชุดข้อมูลพระไตรปิฎกบาลีชุด **BUDSIR-7** ในรูปแบบ **TEI-XML** และ **JSON** พร้อมสคริปต์แปลงข้อมูล เพื่อการเก็บรักษาระยะยาว การใช้งานร่วมกับระบบอ่าน/ค้นหาแบบ Static/In-Memory และงานประมวลผลแปลงอักษรข้ามสคริปต์

ดูแพ็กเกจต้นฉบับจากแผ่นซีดีบน Internet Archive ได้ที่: [budsir7-for-windows](https://archive.org/details/budsir7-for-windows)

### ที่มาและการกู้ข้อมูลจากแผ่นซีดี
จุดเริ่มต้นของงานนี้มาจากตอนที่ไปพบแผ่น **ซีดี BUDSIR พร้อมคู่มือใช้งาน** ที่ห้องสมุดธรรมะ แต่กว่าจะได้ข้อมูลออกมาใช้งานจริงต้องใช้ความพยายามอยู่นานมาก เพราะเจอกับอุปสรรคหลายชั้น:

* **อุปกรณ์อ่านแผ่นหายากขึ้นเรื่อยๆ:** ไดรฟ์อ่านซีดี/ดีวีดีที่ยังใช้งานได้ดีเริ่มหาและดูแลรักษายากในระบบปัจจุบัน
* **ซอฟต์แวร์และระบบปฏิบัติการยุคเก่า:** โปรแกรมเดิมออกแบบมาสำหรับวินโดวส์และสภาพแวดล้อมรุ่นเก่า
* **ไฟล์ที่เข้ารหัสหรือจัดเก็บแบบเฉพาะ:** การดึงและจัดระเบียบข้อความให้สะอาดพร้อมใช้งานต่อ ต้องฝ่าทั้งโครงสร้างไฟล์และการเข้ารหัสของชุดข้อมูลเดิมก่อนนำมาแปลงเป็น `TEI-XML` และ `JSON` ที่เปิดกว้างและคงทนกว่า

### โครงสร้างคร่าวๆ ของคลังข้อมูล
* `budsir-lang-xml/` — ไฟล์ต้นฉบับรูปแบบ TEI.2 ที่มีแท็กอ้างอิง `<ref ed="BUDSIR" n="..."/>` และเนื้อหาแต่ละย่อหน้า
* `budsir-lang-json/` (หรือ `dist/`) — ไฟล์ JSON สำหรับโหลดเข้าหน่วยความจำ ค้นหา หรือส่งต่อให้ระบบแปลงอักษรใช้งานได้ทันที


