---
title: 01 SQL Injection
tags:
  - security
  - systemdesign
  - sql_injection
  - database
---

ระบบเกือบทุกระบบต้องรับ Input จาก User แล้วเอาไปค้นหาข้อมูลใน [[01 Database|Database]] เช่น App ธนาคารที่ให้ User พิมพ์ค้นหารายการเดินบัญชีของตัวเอง

**ปัญหาคือ**ถ้า Developer เอา Input นั้นไปต่อเป็นคำสั่ง SQL ตรงๆ Attacker ก็สามารถพิมพ์คำสั่ง SQL เข้ามาแทนข้อความได้ แล้ว Database ก็จะรันคำสั่งนั้นให้เสมือนว่าเป็น SQL Script แทนที่จะเป็น User Input เราเรียกการโจมตีแบบนี้ว่า **SQL Injection**

ถึงจะเป็นช่องโหว่ที่รู้จักกันมากว่า 25 ปีแล้ว แต่ Injection ก็ยังติดอยู่ใน OWASP Top 10 ทุกรุ่น เพราะแค่ Developer เขียนโค้ดพลาดบรรทัดเดียว Attacker ก็อาจอ่านข้อมูลได้ทั้ง Database

![[sql_injection_overview.png]]

---

## 1. SQL Injection คืออะไร

สมมติว่า App ธนาคารมีช่องค้นหารายการเดินบัญชีจากบันทึกช่วยจำ (Note) แล้ว Backend สร้าง Query แบบนี้

```sql
SELECT id, amount, note
FROM transactions
WHERE account_id = 123
AND note LIKE '%<input>%'
```

ถ้า User ปกติพิมพ์ `ค่าเช่า` เข้ามา Query ก็จะค้นเฉพาะรายการของบัญชี 123 ที่ Note มีคำว่า `ค่าเช่า` ตามที่ตั้งใจไว้ แต่ถ้า Attacker พิมพ์ `' OR '1'='1' --` เข้ามา Query จะกลายเป็นแบบนี้

```sql
SELECT id, amount, note
FROM transactions
WHERE account_id = 123
AND note LIKE '%' OR '1'='1' --%'
```

ผลที่เกิดขึ้นคือ

1. Database รัน Query ที่ถูกแก้แล้ว ซึ่งเงื่อนไข `'1'='1'` เป็นจริงเสมอ และ `--` ทำให้ทุกอย่างที่ตามมากลายเป็น Comment
2. Database ส่งรายการเดินบัญชี **ของทุกบัญชีในระบบ** กลับไปให้ Attacker

แต่การอ่านข้อมูลเกินสิทธิ์เป็นแค่จุดเริ่มต้นเท่านั้น เพราะถ้า Attacker ใช้ `UNION SELECT` ก็จะดึงข้อมูลจากตารางอื่นมาต่อท้ายผลลัพธ์ได้ด้วย เช่น

การใส่ input ว่า...

```txt
' UNION SELECT id, 0, email || ':' || password_hash FROM users --
```

ทำให้ Query กลายเป็น...

```sql
SELECT id, amount, note
FROM transactions
WHERE account_id = 123
AND note LIKE '%' UNION SELECT id, 0, email || ':' || password_hash FROM users --%'
```

ซึ่งจะเป็นการดึง Email และ Password Hash ของ User ทุกคนออกมาด้วย เป็นต้น

---

## 2. เกิดจากอะไร

ต้นเหตุของ SQL Injection มีอยู่ข้อเดียว ก็คือ **ระบบเอา Data กับ Code มาปนกันใน String เดียว** เพราะเมื่อ Backend ต่อ String เสร็จแล้วส่งให้ Database ทั้งก้อน Database จะไม่มีทางรู้เลยว่าส่วนไหน Developer เป็นคนเขียน และส่วนไหน User พิมพ์เข้ามา ดังนั้น Database จึงตีความทุกตัวอักษรเป็นคำสั่ง SQL เหมือนกันหมด

ตัวอย่าง Code ที่มีช่องโหว่

```go
query := fmt.Sprintf(
	`
	SELECT id, amount, note
	FROM transactions
	WHERE account_id = %d
	AND note LIKE '%%%s%%'
	`,
	accountID, keyword,
)
rows, err := db.Query(query)
```

```ts
const result = await pool.query(
  `
  SELECT id, amount, note 
  FROM transactions
  WHERE account_id = ${accountId} 
  AND note LIKE '%${keyword}%'
  `,
)
```

ทั้ง 2 อัน เป็นการเอา keyword ต่อเข้าไปใน String ของ Query ตรงๆ

---

## 3. เช็คยังไง

การเช็ค SQL Injection ทำได้ 3 ทาง ตามช่วงเวลาของการพัฒนา ก็คือ

1. อ่าน Code ก่อน Deploy
2. ลองยิง API ทดสอบเองก่อน
3. ดูสัญญาณใน Production

### 1. อ่าน Code (Static Analysis)

วิธีที่เร็วที่สุดคือการค้นหาจุดที่ Query ถูกสร้างจากการต่อ String เช่น `fmt.Sprintf` หรือ `+` ใน Go และ Template Literal ที่อยู่ใน `query()` ของ TypeScript

นอกจากนี้ยังมี Tool ที่ช่วยหาให้อัตโนมัติและใส่ไว้ใน CI ได้ เช่น **gosec** (กฎ G201 และ G202 ตรวจการสร้าง SQL จาก String ใน Go), **Semgrep** และ **CodeQL** ซึ่งรองรับทั้ง Go และ TypeScript

### 2. ลองยิง API ทดสอบเอง (Dynamic Testing)

การทดสอบแบบนี้ต้องทำบน Environment ของเราเอง หรือระบบที่ได้รับอนุญาตให้ทดสอบเท่านั้น โดยไล่ Payload ทีละขั้นแบบนี้

![[sql_injection_manual_check.png]]

1. Tester ใส่ `'` ตัวเดียวลงในช่อง Input ถ้าระบบตอบ 500 หรือมี Error ของ SQL โผล่มา แปลว่า `'` ไปทำให้ Syntax ของ Query พัง ซึ่งเป็นสัญญาณแรกว่า Input ถูกต่อเข้าไปใน Query ตรงๆ
2. Tester ใส่ `' AND '1'='1' --` ซึ่งเป็นเงื่อนไขจริง แล้วตามด้วย `' AND '1'='2' --` ซึ่งเป็นเงื่อนไขเท็จ ถ้า Response ของทั้ง 2 ครั้งต่างกัน เช่น ครั้งแรกได้รายการกลับมาตามปกติ แต่ครั้งที่สองได้ผลลัพธ์ว่างเปล่า แปลว่า Database กำลังรันเงื่อนไขที่ Tester พิมพ์เข้าไปจริงๆ
3. ถ้า Response เหมือนกันทุกครั้ง Tester ก็ยังลองแบบ Time-based ได้ เช่น `'||pg_sleep(5)--` สำหรับ PostgreSQL ถ้า Response ช้าลงอย่างน้อย 5 วินาที ก็แปลว่า Database รันคำสั่งของเรา (อาจช้ากว่านั้นเป็นเท่าตัว เพราะ Database เรียก `pg_sleep` ใหม่ทุกแถวที่ตรวจ)

หลังจากเจอจุดที่น่าสงสัยแล้ว Tester สามารถใช้ Tool อย่าง **sqlmap**, **Burp Suite** หรือ **OWASP ZAP** ยิง Payload ต่อแบบอัตโนมัติ เพื่อยืนยันว่าช่องโหว่นี้ดึงข้อมูลออกไปได้แค่ไหน

### 3. สัญญาณใน Production

- **SQL Syntax Error เพิ่มขึ้นผิดปกติ**: ปกติแล้ว Query ที่ Developer เขียนไม่ควร Syntax Error เลย ดังนั้นถ้า Log ของ Database มี Error แบบนี้เยอะขึ้น ก็มีโอกาสสูงที่มีคนกำลังลองยิง `'` เข้ามาอยู่
- **Query ที่ App ปกติไม่ทำ**: เช่น Query ที่อ่าน `information_schema` หรือเรียก `pg_sleep` จาก DB User ของ App
- **WAF Log**: ถ้ามี WAF (Web Application Firewall) อยู่หน้าระบบ WAF จะบันทึก Request ที่ตรงกับ Pattern ของ SQL Injection ไว้ ทำให้เราเห็นว่าใครกำลังสแกนระบบอยู่
- **Response ใหญ่ผิดปกติ**: ถ้า Endpoint ที่ปกติคืนข้อมูลไม่กี่แถว จู่ๆ คืนข้อมูลหลายหมื่นแถว ก็อาจแปลว่ามีคนดึงข้อมูลออกไปแล้ว

---

## 4. ป้องกันยังไง

วิธีป้องกันหลักๆ จะมี 4 ชั้น เรียงจากสำคัญที่สุด ก็คือ

1. Parameterized Query
2. ใช้ ORM ให้ถูกวิธี
3. Allowlist สำหรับส่วนที่ใส่ Parameter ไม่ได้
4. Least Privilege และ Defense in Depth

### 1. Parameterized Query (Prepared Statement)

วิธีนี้แก้ที่ต้นเหตุโดยตรง ด้วยการแยก Code กับ Data ออกจากกัน คือ... Backend จะส่ง Query Template ที่มีช่องว่างไว้ (`$1`, `$2`) ไปให้ Database ก่อน แล้วค่อยส่งค่าของแต่ละช่องตามไปแยกกัน

![[sql_injection_parameterized_query.png]]

1. Backend ส่ง Query Template `... WHERE account_id = $1 AND note LIKE $2` ไปให้ Database
2. Database Parse Template นั้น แล้วล็อกโครงสร้างของคำสั่งไว้ว่ามี 2 ช่องสำหรับใส่ค่า
3. Backend ส่งค่า `123` และ `%' OR '1'='1' --%` ตามไปแยกกัน
4. Database เอาค่าไปใส่ในช่องในฐานะข้อความธรรมดา ดังนั้นจึงค้นหา Note ที่มีข้อความ `' OR '1'='1' --` อยู่จริงๆ ซึ่งก็ไม่เจออะไรเลย

เพราะว่า Database Parse คำสั่งเสร็จตั้งแต่ก่อนเห็น Input ไม่ว่า Input จะมี `'` หรือ `--` อยู่กี่ตัว ก็ไม่มีทางเปลี่ยนโครงสร้างของคำสั่งได้อีก

```go
rows, err := db.Query(
	`
	SELECT id, amount, note
	FROM transactions
	WHERE account_id = $1
	AND note LIKE $2
	`,
	accountID, "%"+keyword+"%",
)
```

```ts
const result = await pool.query(
  `
  SELECT id, amount, note 
  FROM transactions 
  WHERE account_id = $1 
  AND note LIKE $2
  `,
  [accountId, `%${keyword}%`],
)
```

> [!Question] ทำไมการ Escape เครื่องหมาย `'` เองถึงไม่พอ?
> เพราะการ Escape ต้องรู้กฎของ Database และ Encoding แต่ละแบบให้ครบทุกกรณี ซึ่งในอดีตก็เคยมีคน Bypass การ Escape ได้จริง เช่น `addslashes()` ของ PHP ที่หลุดเมื่อ Database ใช้ Charset แบบหลาย Byte อย่าง GBK ในขณะที่ Parameterized Query ไม่ต้อง Escape อะไรเลย เพราะ Data ไม่เคยถูกเอาไปต่อเป็น Code ตั้งแต่แรก

### 2. ใช้ ORM ให้ถูกวิธี

ORM ส่วนใหญ่ใช้ Parameterized Query ให้อยู่แล้ว แต่ทุกตัวก็มีทางออกสำหรับเขียน SQL เอง ซึ่งเป็นจุดที่ช่องโหว่มักจะหลุดเข้ามา

| Tool                    | วิธีที่ปลอดภัย                                                                                                                      | วิธีที่มีช่องโหว่                                                                      |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| **GORM** (Go)           | Developer ส่งค่าผ่าน `?` เช่น `db.Where("note LIKE ?", pattern)` แล้ว GORM จะส่งค่านั้นเป็น Parameter ให้                           | Developer ใช้ `fmt.Sprintf` สร้างเงื่อนไขเป็น String ก่อน แล้วค่อยส่งเข้า `db.Where()` |
| **Prisma** (TypeScript) | Developer ใช้ Query API ปกติ เช่น `findMany` หรือใช้ `$queryRaw` แบบ Tagged Template ซึ่ง Prisma จะแปลงทุก `${}` เป็น Parameter ให้ | Developer ใช้ `$queryRawUnsafe` แล้วต่อ Input เข้าไปใน String เอง                      |

### 3. Allowlist สำหรับส่วนที่ใส่ Parameter ไม่ได้

Placeholder อย่าง `$1` ใช้แทนได้เฉพาะ `ค่า` เท่านั้น แต่ใช้แทนชื่อ Column ชื่อ Table หรือคำว่า `ASC` / `DESC` ไม่ได้ ดังนั้นถ้า User ต้องเลือกการเรียงลำดับได้ Backend ควร Map ค่าจาก User ไปเป็นชื่อ Column ที่ Developer กำหนดไว้เอง แล้วใช้ค่า Default กับค่าที่ไม่อยู่ในรายการ

```go
var sortColumns = map[string]string{
	"date":   "created_at",
	"amount": "amount",
}

col, ok := sortColumns[r.URL.Query().Get("sort")]
if !ok {
	col = "created_at"
}

// ถ้า sort ด้วย column ที่ไม่มีใน table เราจะ sort ด้วยค่าใน created_at ให้เอง
query := `
	SELECT id, amount, note
	FROM transactions
	WHERE account_id = $1
	ORDER BY
` + col
```

### 4. Least Privilege และ Defense in Depth

3 ข้อก่อนหน้าคือการปิดช่องโหว่ แต่ระบบจริงมีโค้ดเป็นแสนบรรทัด ดังนั้นเราต้องเตรียมไว้ด้วยว่า ถ้ามีจุดไหนหลุดไป ความเสียหายจะต้องน้อยที่สุด

- **Least Privilege**: DB User ที่ App ใช้ควรมีสิทธิ์เฉพาะที่จำเป็นเท่านั้น เช่น Service ค้นหารายการมีสิทธิ์แค่ `SELECT` ตาราง `transactions` ไม่ใช่ Owner ของทั้ง Database ผลก็คือ ต่อให้ Service นี้โดน Inject ได้ Attacker ก็ยังแก้ยอดเงิน ลบตาราง หรืออ่านตาราง `users` ไม่ได้

- **Validate Type ของ Input**: ถ้า `account_id` ต้องเป็นตัวเลข Handler ก็ควร Parse ค่าเป็น int ตั้งแต่แรก แต่การ Validate ใช้แทน Parameterized Query ไม่ได้ เพราะช่องที่เป็นข้อความอิสระอย่าง Note ยังไงก็ต้องรับ `'` ได้

- **ไม่โชว์ Error ของ Database ให้ Client**: ระบบควรตอบ Error กลางๆ กลับไป แล้วเก็บรายละเอียดไว้ใน Log ฝั่ง Server เพราะ Error ของ SQL บอก Attacker ได้ทั้งชื่อตารางและโครงสร้างของ Query

- **WAF**: WAF (Web Application Firewall) ช่วยกรอง Payload ที่ตรงกับ Pattern ที่รู้จักได้ แต่ Attacker ก็เลี่ยงได้ด้วยการเปลี่ยนรูปแบบของ Payload ดังนั้น WAF เป็นได้แค่ชั้นเสริม ไม่ใช่วิธีป้องกันหลัก

---
