---
title: 04 N Plus One Query
tags:
  - web
  - systemdesign
  - n_plus_one_query
  - backend
---

ในเรื่อง [[01 Database Indexing|Database Indexing]] เราทำให้ Query 1 ตัวเร็วขึ้นด้วย Index ไปแล้ว ทีนี้ลองนึกถึงหน้า "ประวัติการโอน" ของ App ธนาคาร ซึ่งต้องแสดงรายการโอนล่าสุด 20 รายการ พร้อมชื่อและธนาคารของผู้รับในแต่ละรายการ

**ปัญหา** คือถึงทุก Query ในหน้านี้จะใช้ Index แล้วก็ตาม แต่หน้านี้ก็ยังช้าได้ ถ้า Code ของเราส่ง Query ไปหา Database ทีละรายการ แทนที่จะส่งแบบตู้มเดียว แล้ว Query หาของแค่รอบเดียว ซึ่งปัญหานี้มีชื่อเรียกว่า **N+1 Query** คือเรา Query 1 ครั้งเพื่อเอารายการทั้งหมด แล้วก็ Query เพิ่มอีก N ครั้งเพื่อเอาข้อมูลของแต่ละรายการ

![[n_plus_one_query_overview.png]]

1. ฝั่งซ้ายคือแบบ N+1 ซึ่ง Go API ดึงรายการโอน 20 รายการก่อน แล้วค่อยวนลูปถามชื่อผู้รับทีละคน ผลก็คือ App ต้องคุยกับ Database ทั้งหมด 21 รอบ
2. ฝั่งขวาคือแบบ JOIN ซึ่ง Go API ขอข้อมูลทั้งรายการโอนและชื่อผู้รับใน Query เดียว App จึงคุยกับ Database แค่รอบเดียว

---

## 1. N+1 เกิดขึ้นได้ยังไง

N+1 เป็นปัญหาที่เจอบ่อยมาก เพราะ Code ที่ทำให้เกิดปัญหานี้มันดูปกติทุกอย่าง ไม่ได้ Error แต่อย่างใด

![[n_plus_one_query_hidden.png]]

1. Code ดึงรายการโอนมาก่อน แล้ววนลูปเรียกฟังก์ชันหาชื่อบัญชีทีละรายการ ซึ่งพอมองแค่โค้ด เราจะไม่เห็นเลยว่าในลูปมีการคุยกับ Database อยู่ และถ้าเราใช้ ORM ปัญหานี้จะยิ่งมองไม่เห็น เพราะแค่เขียน `t.Recipient.Name` ORM ก็จะไป Query ให้เองแบบเงียบๆ ซึ่งเรียกว่า **Lazy Loading**
2. ในขณะที่ฝั่ง Database ได้รับ Query หน้าตาเหมือนกันเรียงกันมา 20 ตัว ต่างกันแค่ `id` ที่ส่งมา
3. แต่ละ Query ใช้เวลาแค่ประมาณ 0.05 ms เพราะมี Primary Key Index อยู่แล้ว ดังนั้นถ้าเราตั้ง Slow Query Log ไว้ที่ 100 ms ก็จะไม่มี Query ไหนติดมาเลย เพราะไม่มี Query ตัวไหนช้า แต่หน้าเว็บช้าเพราะมีจำนวน Query เยอะเกินไป

โค้ด Go ที่ทำให้เกิด N+1 จะมีหน้าตาประมาณนี้

```go
// 1 Query: ดึงรายการโอนล่าสุด
rows, err := db.QueryContext(ctx, `
	SELECT id, to_account, amount
	FROM transfers
	WHERE from_account = $1
	ORDER BY created_at DESC
	LIMIT 20`, accountID)
if err != nil {
	return nil, err
}
defer rows.Close()

var list []Transfer
for rows.Next() {
	var t Transfer
	if err := rows.Scan(&t.ID, &t.ToAccount, &t.Amount); err != nil {
		return nil, err
	}
	list = append(list, t)
}

// N Query: ถามชื่อผู้รับทีละรายการ
for i := range list {
	err := db.QueryRowContext(ctx,
		`SELECT name FROM accounts WHERE id = $1`,
		list[i].ToAccount,
	).Scan(&list[i].RecipientName)
	if err != nil {
		return nil, err
	}
}
```

---

## 2. ทำไมบนเครื่องเราถึงไม่เห็นปัญหา

ทุกครั้งที่ App ส่ง Query ไปหา Database ข้อมูลต้องวิ่งไปกลับผ่าน Network 1 รอบ ซึ่งเวลาที่ใช้ไปกลับนี้เรียกว่า **Round Trip Time (RTT)** และ N+1 ก็ทำให้เราต้องจ่ายค่า RTT นี้ N+1 ครั้ง ลองนึกภาพโค้ดเดียวกันที่ดึงรายการโอน 200 รายการ โดยที่ App กับ Database อยู่ห่างกัน 3 แบบ

![[n_plus_one_query_benchmark.png]]

1. บนเครื่องของเรา Database อยู่ในเครื่องเดียวกับ App ดังนั้น RTT แทบเป็นศูนย์ ผลก็คือ N+1 ใช้ 18 ms ซึ่งช้ากว่า JOIN ประมาณ 25 เท่า แต่ก็ยังเร็วพอที่เราจะไม่รู้สึกอะไร และ Test ทุกตัวก็ผ่านหมด
2. พอขึ้น Production ที่ Database อยู่อีกเครื่องใน Data Center เดียวกัน ซึ่งมี RTT ประมาณ 1 ms ตัวเลขของ N+1 ก็กระโดดไปเป็น 253 ms ในขณะที่ JOIN ยังใช้แค่ 2.4 ms
3. ถ้า Database อยู่คนละ Region เช่น ตอนที่ระบบต้องสลับไปใช้ Database สำรองที่อยู่อีกที่ ซึ่ง RTT ประมาณ 5 ms หน้านี้ก็จะใช้เวลาเกิน 1 วินาทีเพียงเพราะ Query ล้วนๆ

สรุปง่ายๆ ก็คือ เวลาที่ N+1 ใช้จะประมาณ (N + 1) × RTT ดังนั้นปัญหานี้จะแย่ลงทั้งเมื่อข้อมูลมีจำนวนมากขึ้น และเมื่อ Database อยู่ไกลขึ้น ส่วนกรณีที่ดึงแค่ 20 รายการ N+1 ก็ยังใช้ 27 ms เทียบกับ JOIN ที่ใช้ 1.6 ms ที่ RTT 1 ms

> [!Question] แล้วเราจะรู้ได้ยังไงว่าระบบของเรามี N+1?
> เราต้องดูที่ **จำนวน Query ต่อ 1 Request** แทน ซึ่งทำได้หลายทาง เช่น ให้ Middleware นับจำนวน Query แล้ว Log ไว้ทุก Request หรือดูใน Trace ของเครื่องมือ APM ที่จะเห็น Query หน้าตาเหมือนกันเรียงยาวเป็นแถว หรือดู `pg_stat_statements` ของ PostgreSQL ที่บอกว่า Query แต่ละแบบถูกเรียกไปกี่ครั้ง ถ้าเห็น Query แบบ `WHERE id = $1` ถูกเรียกมากกว่าจำนวน Request หลายสิบเท่า ก็น่าจะมี N+1 ซ่อนอยู่

---

## 3. แก้ยังไง

วิธีแก้ N+1 มีหลักการเดียว คือเปลี่ยนจากถามทีละรายการ เป็นถามทีเดียวให้ได้ข้อมูลทั้งหมด ซึ่งทำได้ 2 แบบ

![[n_plus_one_query_fixes.png]]

1. **JOIN** คือให้ Database รวมข้อมูลจาก 2 ตารางมาให้ใน Query เดียว ซึ่งเร็วที่สุดเพราะคุยกับ Database แค่รอบเดียว และเหมาะมากกับความสัมพันธ์แบบหลายต่อหนึ่ง เช่น รายการโอนหลายรายการชี้ไปที่ผู้รับคนเดียว แต่ถ้าเราจะ JOIN ข้อมูลแบบหนึ่งต่อหลายรายการ เช่น ดึงบัญชีพร้อมรายการโอนทั้งหมดของบัญชีนั้น ข้อมูลของบัญชีจะถูกส่งซ้ำมาในทุกแถว และถ้า JOIN หลายตารางแบบนี้ซ้อนกัน จำนวนแถวก็จะคูณกันจนใหญ่มาก

2. **Batch ด้วย `IN` หรือ `ANY`** คือเราดึงรายการโอนมาก่อน แล้วเก็บ `id` ของผู้รับทั้งหมดไว้ หลังจากนั้นก็ส่ง Query อีกแค่ 1 ครั้งเพื่อเอาชื่อของทุกคนพร้อมกัน แล้วค่อยจับคู่กันใน Go ด้วย Map วิธีนี้คุยกับ Database 2 รอบเสมอ ไม่ว่า N จะเป็นเท่าไร และยังเป็นวิธีที่ ORM ส่วนใหญ่ใช้ เช่น `Preload` ใน GORM หรือ `include` ใน Prisma

Code แบบ Batch ใน Go หน้าตาประมาณนี้

```go
type Transfer struct {
    ID     int64
    Amount float64
    ToID   int64
    // id ของบัญชีผู้รับ
    ToName string
    // ชื่อผู้รับ
}

// +1 Query: ดึงรายการโอนล่าสุด และเก็บ id ของผู้รับไว้
rows, err := db.QueryContext(ctx, `
	SELECT id, to_account, amount
	FROM transfers
	WHERE from_account = $1
	ORDER BY created_at DESC
	LIMIT 20`, accountID)
if err != nil {
	return nil, err
}
defer rows.Close()

var list []Transfer
ids := make([]int64, 0, 20)
for rows.Next() {
	var t Transfer
	if err := rows.Scan(&t.ID, &t.ToAccount, &t.Amount); err != nil {
		return nil, err
	}
	list = append(list, t)
	ids = append(ids, t.ToAccount)
}

// +1 Query: ถามชื่อของผู้รับทุกคนพร้อมกัน
nameRows, err := db.QueryContext(ctx,
	`SELECT id, name FROM accounts WHERE id = ANY($1)`, ids)
if err != nil {
	return nil, err
}
defer nameRows.Close()

names := make(map[int64]string, len(ids))
for nameRows.Next() {
	var id int64
	var name string
	if err := nameRows.Scan(&id, &name); err != nil {
		return nil, err
	}
	names[id] = name
}

// จับคู่ชื่อกลับเข้าไปในรายการโอน
for i := range list {
	list[i].RecipientName = names[list[i].ToAccount]
}
```

แล้วเราควรเลือกแบบไหน ตารางนี้น่าจะช่วยได้

| สถานการณ์                                                         | ควรใช้ | เหตุผล                                                                             |
| ----------------------------------------------------------------- | ------ | ---------------------------------------------------------------------------------- |
| ข้อมูลอยู่ใน Database เดียวกัน และเป็นความสัมพันธ์แบบหลายต่อหนึ่ง | JOIN   | เร็วที่สุดเพราะคุยกับ Database รอบเดียว และไม่มีข้อมูลซ้ำ                          |
| ต้องโหลดข้อมูลแบบหนึ่งต่อหลายรายการหลายชุดพร้อมกัน                | Batch  | ถ้าใช้ JOIN จำนวนแถวจะคูณกัน แต่ Batch แยกโหลดทีละชุดได้โดยไม่ซ้ำ                  |
| ข้อมูลประกอบอยู่คนละ Service หรือคนละ Database                    | Batch  | เราใช้ JOIN ข้าม Service ไม่ได้ แต่เราเรียก API แบบส่ง `id` หลายตัวในครั้งเดียวได้ |

ส่วนข้อควรระวังของวิธี Batch ก็คือ ถ้ารายการ `id` มีจำนวนเยอะมาก ระดับหลักหมื่น มันจะทำให้ Query ที่ส่งไปใหญ่มาก และ Database ใช้เวลาวางแผนนาน เพราะงั้นเราควรแบ่งส่งทีละก้อน เช่น ก้อนละ 1,000 ตัว และนอกจากนี้ การเอา Cache มาวางหน้า Database ก็ไม่ได้แก้ N+1 จริงๆ เพราะ App ยังต้องคุยกับ Cache อีก N รอบอยู่ดี แค่แต่ละรอบเร็วขึ้นเท่านั้น

N+1 ไม่ได้เกิดแค่ระหว่าง Backend กับ Database แต่ยังเกิดได้ระหว่าง Frontend กับ API ด้วย เช่น หน้าเว็บที่โหลดรายการบัญชีมาก่อน แล้วค่อยยิง API ขอยอดเงินทีละบัญชี ซึ่งเราจะมาดูกันในเรื่องถัดไป

---
