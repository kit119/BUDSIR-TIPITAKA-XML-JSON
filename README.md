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

## Texts / Volumes List (001–115) / รายชื่อคัมภีร์ (001–115)

| No. | Roman / โรมัน | Thai / ภาษาไทย | Myanmar / မြန်မာ |
| :---: | :--- | :--- | :--- |
| 001 | Mahavibhanga-1 | มหาวิภังค์ 1 | မဟာဝိဘင်္ဂ ၁ |
| 002 | Mahavibhanga-2 | มหาวิภังค์ 2 | မဟာဝိဘင်္ဂ ၂ |
| 003 | Bhikkunivibhanga | ภิกขุนีวิภังค์ | ဘိက္ခုနီဝိဘင်္ဂ |
| 004 | Mahavagga-1 | มหาวรรค 1 | မဟာဝဂ္ဂ ၁ |
| 005 | Mahavagga-2 | มหาวรรค 2 | မဟာဝဂ္ဂ ၂ |
| 006 | Cullavagga-1 | จุลวรรค 1 | စူဠဝဂ္ဂ ၁ |
| 007 | Cullavagga-2 | จุลวรรค 2 | စူဠဝဂ္ဂ ၂ |
| 008 | Parivara | ปริวาร | ပရိဝါရ |
| 009 | Digha-1 | ทีฆนิกาย 1 | ဒီဃနိကာယ် ၁ |
| 010 | Digha-2 | ทีฆนิกาย 2 | ဒီဃနိကာယ် ၂ |
| 011 | Digha-3 | ทีฆนิกาย 3 | ဒီဃနိကာယ် ၃ |
| 012 | Majjhima-1 | มัชฌิมนิกาย 1 | မဇ္ဈိမနိကာယ် ၁ |
| 013 | Majjhima-2 | มัชฌิมนิกาย 2 | မဇ္ဈိမနိကာယ် ၂ |
| 014 | Majjhima-3 | มัชฌิมนิกาย 3 | မဇ္ဈိမနိကာယ် ၃ |
| 015 | Samyutta-1 | สังยุตตนิกาย 1 | သံယုတ္တနိကာယ် ၁ |
| 016 | Samyutta-2 | สังยุตตนิกาย 2 | သံယုတ္တနိကာယ် ၂ |
| 017 | Samyutta-3 | สังยุตตนิกาย 3 | သံယုတ္တနိကာယ် ၃ |
| 018 | Samyutta-4 | สังยุตตนิกาย 4 | သံယုတ္တနိကာယ် ၄ |
| 019 | Samyutta-5 | สังยุตตนิกาย 5 | သံယုတ္တနိကာယ် ၅ |
| 020 | Anguttara-1 | อังคุตตรนิกาย 1 | အင်္ဂုတ္တရနိကာယ် ၁ |
| 021 | Anguttara-2 | อังคุตตรนิกาย 2 | အင်္ဂုတ္တရနိကာယ် ၂ |
| 022 | Anguttara-3 | อังคุตตรนิกาย 3 | အင်္ဂုတ္တရနိကာယ် ၃ |
| 023 | Anguttara-4 | อังคุตตรนิกาย 4 | အင်္ဂုတ္တရနိကာယ် ၄ |
| 024 | Anguttara-5 | อังคุตตรนิกาย 5 | အင်္ဂုတ္တရနိကာယ် ၅ |
| 025 | Khp-Dhp-Ud-Iti-Sn | ขุททกปาฐะ-ธรรมบท-อุทาน-อิติวุตตกะ-สุตตนิบาต | ခုဒ္ဒကပါဌ-ဓမ္မပဒ-ဥဒါန-ဣတိဝုတ္တက-သုတ္တနိပါတ |
| 026 | Vv-Pv-Th-Thi | วิมานวัตถุ-เปตวัตถุ-เถรคาถา-เถรีคาถา | ဝိမာနဝတ္ထု-ပေတဝတ္ထု-ထေရဂါထာ-ထေရီဂါထာ |
| 027 | Jataka-1 | ชาดก 1 | ဇာတက ၁ |
| 028 | Jataka-2 | ชาดก 2 | ဇာတက ၂ |
| 029 | Mahaniddesa | มหานิทเทส | မဟာနိဒ္ဒေသ |
| 030 | Culaniddesa | จูฬนิทเทส | စူဠနိဒ္ဒေသ |
| 031 | Patisambhidamagga | ปฏิสัมภิทามรรค | ပဋိသမ္ဘိဒါမဂ္ဂ |
| 032 | Apadana-1 | อปทาน 1 | အပဒါန ၁ |
| 033 | Apadana-2 | อปทาน 2 | အပဒါန ၂ |
| 034 | Dhammasangani | ธัมมสังคณี | ဓမ္မသင်္ဂဏီ |
| 035 | Vibhanga | วิภังค์ | ဝိဘင်္ဂ |
| 036 | Dhatukatha | ธาตุกถา | ဓာတုကထာ |
| 037 | Puggalakatha | บุคคลบัญญัติ | ပုဂ္ဂလပညတ္တိ |
| 038 | Yamaka-1 | ยมก 1 | ယမက ၁ |
| 039 | Yamaka-2 | ยมก 2 | ယမက ၂ |
| 040 | Patthana-1 | ปัฏฐาน 1 | ပဋ္ဌာန ၁ |
| 041 | Patthana-2 | ปัฏฐาน 2 | ပဋ္ဌာန ၂ |
| 042 | Patthana-3 | ปัฏฐาน 3 | ပဋ္ဌာန ၃ |
| 043 | Patthana-4 | ปัฏฐาน 4 | ပဋ္ဌာန ၄ |
| 044 | Patthana-5 | ปัฏฐาน 5 | ပဋ္ဌာန ၅ |
| 045 | Patthana-6 | ปัฏฐาน 6 | ပဋ္ဌာန ၆ |
| 046 | Samanatapasadika-1 | สมันตปาสาทิกา อรรถกถาพระวินัย 1 | သမန္တပါသာဒိကာ ၁ |
| 047 | Samanatapasadika-2 | สมันตปาสาทิกา อรรถกถาพระวินัย 2 | သမန္တပါသာဒိကာ ၂ |
| 048 | Samanatapasadika-3 | สมันตปาสาทิกา อรรถกถาพระวินัย 3 | သမန္တပါသာဒိကာ ၃ |
| 049 | Sumangalavilasini-1 | สุมังคลวิลาสินี อรรถกถาทีฆนิกาย 1 | သုမင်္ဂလဝိလာသိနီ ၁ |
| 050 | Sumangalavilasini-2 | สุมังคลวิลาสินี อรรถกถาทีฆนิกาย 2 | သုမင်္ဂလဝိလာသိနီ ၂ |
| 051 | Sumangalavilasini-3 | สุมังคลวิลาสินี อรรถกถาทีฆนิกาย 3 | သုမင်္ဂလဝိလာသိနီ ၃ |
| 052 | Papancasudani-1 | ปปัญจสูทนี อรรถกถามัชฌิมนิกาย 1 | ပပဉ္စသူဒနီ ၁ |
| 053 | Papancasudani-2 | ปปัญจสูทนี อรรถกถามัชฌิมนิกาย 2 | ပပဉ္စသူဒနီ ၂ |
| 054 | Papancasudani-3 | ปปัญจสูทนี อรรถกถามัชฌิมนิกาย 3 | ပပဉ္စသူဒနီ ၃ |
| 055 | Papancasudani-4 | ปปัญจสูทนี อรรถกถามัชฌิมนิกาย 4 | ပပဉ္စသူဒနီ ၄ |
| 056 | Saratthappakasini-1 | สารัตถปกาสินี อรรถกถาสังยุตตนิกาย 1 | သာရတ္ထပ္ပကာသိနီ ၁ |
| 057 | Saratthappakasini-2 | สารัตถปกาสินี อรรถกถาสังยุตตนิกาย 2 | သာရတ္ထပ္ပကာသိနီ ၂ |
| 058 | Saratthappakasini-3 | สารัตถปกาสินี อรรถกถาสังยุตตนิกาย 3 | သာရတ္ထပ္ပကာသိနီ ၃ |
| 059 | Manorathapurani-1 | มโนรถปูรณี อรรถกถาอังคุตตรนิกาย 1 | မနောရထပူရဏီ ၁ |
| 060 | Manorathapurani-2 | มโนรถปูรณี อรรถกถาอังคุตตรนิกาย 2 | မနောရထပူရဏီ ၂ |
| 061 | Manorathapurani-3 | มโนรถปูรณี อรรถกถาอังคุตตรนิกาย 3 | မနောရထပူရဏီ ၃ |
| 062 | Paramatthajotika-1 | ปรมัตถโชติกา อรรถกถาขุททกปาฐะ 1 | ပရမတ္ထဇောတိကာ ၁ |
| 063 | Dhammapadatthakatha-1 | ธัมมปทัฏฐกถา อรรถกถาธรรมบท 1 | ဓမ္မပဒဋ္ဌကထာ ၁ |
| 064 | Dhammapadatthakatha-2 | ธัมมปทัฏฐกถา อรรถกถาธรรมบท 2 | ဓမ္မပဒဋ္ဌကထာ ၂ |
| 065 | Dhammapadatthakatha-3 | ธัมมปทัฏฐกถา อรรถกถาธรรมบท 3 | ဓမ္မပဒဋ္ဌကထာ ၃ |
| 066 | Dhammapadatthakatha-4 | ธัมมปทัฏฐกถา อรรถกถาธรรมบท 4 | ဓမ္မပဒဋ္ဌကထာ ၄ |
| 067 | Dhammapadatthakatha-5 | ธัมมปทัฏฐกถา อรรถกถาธรรมบท 5 | ဓမ္မပဒဋ္ဌကထာ ၅ |
| 068 | Dhammapadatthakatha-6 | ธัมมปทัฏฐกถา อรรถกถาธรรมบท 6 | ဓမ္မပဒဋ္ဌကထာ ၆ |
| 069 | Dhammapadatthakatha-7 | ธัมมปทัฏฐกถา อรรถกถาธรรมบท 7 | ဓမ္မပဒဋ္ဌကထာ ၇ |
| 070 | Dhammapadatthakatha-8 | ธัมมปทัฏฐกถา อรรถกถาธรรมบท 8 | ဓမ္မပဒဋ္ဌကထာ ၈ |
| 071 | Paramatthadipani-1 | ปรมัตถทีปนี อรรถกถาอุทาน 1 | ပရမတ္ထဒီပနီ ၁ |
| 072 | Paramatthadipani-2 | ปรมัตถทีปนี อรรถกถาอิติวุตตกะ 2 | ပရမတ္ထဒီပနီ ၂ |
| 073 | Paramatthajotika-2 | ปรมัตถโชติกา อรรถกถาสุตตนิบาต 2 | ပရမတ္ထဇောတိကာ ၂ |
| 074 | Paramatthajotika-3 | ปรมัตถโชติกา อรรถกถาสุตตนิบาต 3 | ပရမတ္ထဇောတိကာ ၃ |
| 075 | Paramatthadipani-3 | ปรมัตถทีปนี อรรถกถาวิมานวัตถุ 3 | ပရမတ္ထဒီပနီ ၃ |
| 076 | Paramatthadipani-4 | ปรมัตถทีปนี อรรถกถาเปตวัตถุ 4 | ပရမတ္ထဒီပနီ ၄ |
| 077 | Paramatthadipani-5 | ปรมัตถทีปนี อรรถกถาเถรคาถา 5 | ပရမတ္ထဒီပနီ ၅ |
| 078 | Paramatthadipani-6 | ปรมัตถทีปนี อรรถกถาเถรคาถา 6 | ပရမတ္ထဒီပနီ ၆ |
| 079 | Paramatthadipani-7 | ปรมัตถทีปนี อรรถกถาเถรีคาถา 7 | ပရမတ္ထဒီပနီ ၇ |
| 080 | Jatakatthakatha-1 | ชาตกัฏฐกถา อรรถกถาชาดก 1 | ဇာတကဋ္ဌကထာ ၁ |
| 081 | Jatakatthakatha-2 | ชาตกัฏฐกถา อรรถกถาชาดก 2 | ဇာတကဋ္ဌကထာ ၂ |
| 082 | Jatakatthakatha-3 | ชาตกัฏฐกถา อรรถกถาชาดก 3 | ဇာတကဋ္ဌကထာ ၃ |
| 083 | Jatakatthakatha-4 | ชาตกัฏฐกถา อรรถกถาชาดก 4 | ဇာတကဋ္ဌကထာ ၄ |
| 084 | Jatakatthakatha-5 | ชาตกัฏฐกถา อรรถกถาชาดก 5 | ဇာတကဋ္ဌကထာ ၅ |
| 085 | Jatakatthakatha-6 | ชาตกัฏฐกถา อรรถกถาชาดก 6 | ဇာတကဋ္ဌကထာ ၆ |
| 086 | Jatakatthakatha-7 | ชาตกัฏฐกถา อรรถกถาชาดก 7 | ဇာတကဋ္ဌကထာ ၇ |
| 087 | Jatakatthakatha-8 | ชาตกัฏฐกถา อรรถกถาชาดก 8 | ဇာတကဋ္ဌကထာ ၈ |
| 088 | Jatakatthakatha-9 | ชาตกัฏฐกถา อรรถกถาชาดก 9 | ဇာတကဋ္ဌကထာ ၉ |
| 089 | Jatakatthakatha-10 | ชาตกัฏฐกถา อรรถกถาชาดก 10 | ဇာတကဋ္ဌကထာ ၁၀ |
| 090 | Mahaniddesatthakatha | มหานิทเทสัฏฐกถา อรรถกถามหานิทเทส | မဟာနိဒ္ဒေသဋ္ဌကထာ |
| 091 | Culaniddesatthakatha | จูฬนิทเทสัฏฐกถา อรรถกถาจูฬนิทเทส | စူဠနိဒ္ဒေသဋ္ဌကထာ |
| 092 | Saddhammappakasini-1 | สัทธัมมปกาสินี อรรถกถาปฏิสัมภิทามรรค 1 | သဒ္ဓမ္မပ္ပကာသိနီ ၁ |
| 093 | Saddhammappakasini-2 | สัทธัมมปกาสินี อรรถกถาปฏิสัมภิทามรรค 2 | သဒ္ဓမ္မပ္ပကာသိနီ ၂ |
| 094 | Appadanatthakatha-1 | อปทานัฏฐกถา อรรถกถาอปทาน 1 | အပဒါနဋ္ဌကထာ ၁ |
| 095 | Appadanatthakatha-2 | อปทานัฏฐกถา อรรถกถาอปทาน 2 | အပဒါနဋ္ဌကထာ ၂ |
| 096 | Madhuratthavilasini | มธุรัตถวิลาสินี อรรถกถาพุทธวงศ์ | မဓုရတ္ထဝိလာသိနီ |
| 097 | Cariyapitakatthakatha | จริยาปิฏกัฏฐกถา อรรถกถาจริยาปิฎก | စရိယာပိဋကဋ္ဌကထာ |
| 098 | Atthasalini | อัฏฐสาลินี อรรถกถาธัมมสังคณี | အဋ္ဌသာလိနီ |
| 099 | Sammohavinodani | สัมโมหวิโนทนี อรรถกถาวิภังค์ | သမ္မောဟဝိနောဒနီ |
| 100 | Pancappakarana | ปัญจปกรณ์อรรถกถา | ပဉ္စပကရဏအဋ္ဌကထာ |
| 101 | Milindapanha | มิลินทปัญหา | မိလိန္ဒပဉှာ |
| 102 | Visuddhimagga-1 | วิสุทธิมรรค 1 | ဝိသုဒ္ဓိမဂ္ဂ ၁ |
| 103 | Visuddhimagga-2 | วิสุทธิมรรค 2 | ဝိသုဒ္ဓိမဂ္ဂ ၂ |
| 104 | Visuddhimagga-3 | วิสุทธิมรรค 3 | ဝိသုဒ္ဓိမဂ္ဂ ၃ |
| 105 | Abhidhammatthasangaha | อภิธัมมัตถสังคหะ | အဘိဓမ္မတ္ထသင်္ဂဟ |
| 106 | Paramatthamanjusa-1 | ปรมัตถมัญชูสา ฎีกาวิสุทธิมรรค 1 | ပရမတ္ထမဉ္ဇူသာ ၁ |
| 107 | Paramatthamanjusa-2 | ปรมัตถมัญชูสา ฎีกาวิสุทธิมรรค 2 | ပရမတ္ထမဉ္ဇူသာ ၂ |
| 108 | Paramatthamanjusa-3 | ปรมัตถมัญชูสา ฎีกาวิสุทธิมรรค 3 | ပရမတ္ထမဉ္ဇူသာ ၃ |
| 109 | Saratthadipani-1 | สารัตถทีปนี ฎีกาพระวินัย 1 | သာရတ္ထဒီပနီ ၁ |
| 110 | Saratthadipani-2 | สารัตถทีปนี ฎีกาพระวินัย 2 | သာရတ္ထဒီပနီ ၂ |
| 111 | Saratthadipani-3 | สารัตถทีปนี ฎีกาพระวินัย 3 | သာရတ္ထဒီပနီ ၃ |
| 112 | Saratthadipani-4 | สารัตถทีปนี ฎีกาพระวินัย 4 | သာရတ္ထဒီပနီ ၄ |
| 113 | Mangalatthadipani-1 | มังคลัตถทีปนี 1 | မင်္ဂလတ္ထဒီပနီ ၁ |
| 114 | Mangalatthadipani-2 | มังคลัตถทีปนี 2 | မင်္ဂလတ္ထဒီပနီ ၂ |
| 115 | Patimokkhapali | ปาติโมกขปาลิ | ပါတိမောက္ခပါဠိ |


