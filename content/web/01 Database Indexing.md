---
title: 01 Database Indexing
tags:
  - systemdesign
  - web
  - database_indexing
  - backend
---

หน้าแรกของ App ธนาคารแทบทุก App จะโชว์รายการเดินบัญชีล่าสุด ซึ่ง Backend ก็แค่ Query 20 แถวล่าสุดของบัญชีนั้นจากตาราง `transactions` ใน [[01 Database|Database]]

**ปัญหาคือ**ตารางนี้มันจะมีข้อมูลเพิ่มขึ้นในทุกๆ วัน ในตัวอย่างนี้ตารางมี 5.2 ล้านแถว (528 MB) และถ้าไม่มีวิธีการใดๆ เลย Database จะต้องอ่านทั้งตารางทุกครั้งเพื่อหา 20 แถวนั้น ผลก็คือ Query ใช้เวลา 202 ms ต่อครั้ง ทั้งที่ทำให้เหลือ 0.02 ms ได้ ซึ่งเร็วขึ้นเกือบหมื่นเท่าด้วยคำสั่งเดียว คือการใช้ **Index**

**Index** ก็เหมือนสารบัญท้ายหนังสือ ที่เรียงคำไว้แล้วพร้อมบอกเลขหน้า เราจึงไม่ต้องเปิดอ่านหนังสือทีละหน้าเพื่อหาคำเดียว

![[database_indexing_overview.png]]

1. ไม่มี Index: Database ทำ **Sequential Scan** คืออ่านทุก Page ของตาราง (~67,600 Page ซึ่งแต่ละ Page มีขนาด 8 KB) แล้วทิ้งแถวที่ไม่ใช่บัญชีนี้ไปเกือบหมด
2. มี Index: Database ทำ **Index Scan** คือเดินลง Index ไปเจอตำแหน่งของบัญชีนี้ แล้วอ่านแค่ Page ที่มี 20 แถวนั้นจริงๆ (23 Page)

---

## 1. Index ทำงานยังไง

Index ที่ Database ใช้เป็นค่าเริ่มต้นแทบทุกตัว (PostgreSQL, MySQL, Oracle) คือ **B-tree** ซึ่งเก็บ Key ไว้เรียงลำดับเป็นต้นไม้ที่เตี้ยมากๆ

สมมติว่าเราจะหาข้อมูลของ account ที่ 7 กัน

![[database_index_btree.png]]

1. **Root**: Database เริ่มที่ Root แล้วดูว่า 7 อยู่ในช่วงไหน ในตัวอย่างคือช่วงที่น้อยกว่า 50,000
2. **Branch**: หลังจากนั้นก็ลงไปที่ Branch ที่ครอบคลุมช่วง 1-9 ซึ่งตัดช่วงอื่นทิ้งไปได้ทั้งหมด
3. **Leaf**: ที่ชั้นล่างสุด Key ถูกเก็บเรียงกันพร้อม Pointer ชี้ไปหาแถวจริง และเพราะ Leaf แต่ละอันต่อกันเป็นสาย Database จึงอ่าน "20 แถวถัดไป" ได้ด้วยการเดินไปทางขวาเรื่อยๆ
4. **Table (Heap)**: สุดท้าย Database ตาม Pointer ไปหยิบแถวเต็มๆ จากตาราง

ความดีงามของ B-tree คือแต่ละ Node สามารถจุ Key ได้หลายร้อยตัว ดังนั้นต่อให้มีหลายล้านแถว ต้นไม้ก็ยังลึกแค่ 3-4 ชั้น เพราะงั้นการหา Key 1 ตัวจึงอ่านแค่ไม่กี่ Page เสมอ

วิธีดูว่า Query ใช้ Index หรือไม่ ก็คือใส่ `EXPLAIN ANALYZE` ไว้หน้า Query แล้วดูบรรทัดที่บอกวิธีอ่าน

```sql
CREATE INDEX idx_tx_account_time
ON transactions (account_id, created_at DESC);

EXPLAIN (ANALYZE, BUFFERS) SELECT *
FROM transactions
WHERE account_id = 7
ORDER BY created_at DESC
LIMIT 20;
```

```txt
Limit (actual time=0.007..0.013 rows=20 loops=1)
  Buffers: shared hit=23
  --> Index Scan using idx_tx_account_time on transactions
        Index Cond: (account_id = 7)
Execution Time: 0.022 ms
```

ถ้าเจอ `Seq Scan` บนตารางใหญ่ แปลว่า Query นั้นยังอ่านทั้งตารางอยู่ และ `Buffers` คือจำนวน Page ที่อ่าน ซึ่งเป็นตัวเลขที่ควรดูคู่กับเวลา เพราะเวลาจะแกว่งตาม Cache แต่จำนวน Page ไม่แกว่ง

---

## 2. ออกแบบ Index ให้ตรงกับ Query

การมี Index อย่างเดียวยังไม่พอ เพราะ Index จะช่วยได้แค่ Query ที่ "ถามตรงกับลำดับที่ Index เรียงไว้" มาดูทีละแบบ

![[database_indexing_composite.png]]

1. **Index `(account_id)` คอลัมน์เดียว**: Database หาแถวของบัญชีที่ 7 เจอเร็ว แต่แถวพวกนั้นไม่ได้เรียงตามเวลา ดังนั้นสำหรับบัญชีบริษัทที่มี 200,000 รายการ Database ต้องดึงมาทั้ง 200,000 แถวแล้วค่อยเรียงเพื่อเอา 20 อันบนสุด ซึ่งใช้ 37 ms
2. **Composite Index `(account_id, created_at DESC)`**: Index นี้เรียงตาม `account_id` ก่อน แล้วในแต่ละบัญชีก็เรียงจากใหม่ไปเก่าอีกที เพราะงั้น Database จึงอ่าน 20 อันแรกแล้วหยุดได้เลยโดยไม่ต้องเรียงใหม่ ผลก็คือเหลือ 0.02 ms
3. **ใช้ Index เดียวกันแต่ Query แค่ `created_at`**: รายการของวันที่ 1 พ.ย. กระจายอยู่ในทุกบัญชีทั่วทั้ง Index ทำให้ Database ใช้ Index นี้ไม่ได้ จึงกลับไปทำ Seq Scan (223 ms) กฎนี้เรียกว่า **Leftmost Prefix** คือ Composite Index จะช่วยได้ดีก็ต่อเมื่อ Query มีเงื่อนไขของคอลัมน์ซ้ายสุดด้วย
4. **Covering Index ด้วย `INCLUDE (amount)`**: ถ้าเราจะหายอดรวมของบัญชีที่ 7 ทั้งเดือนตุลาคม (18,581 แถว) ปกติ Database ต้องกลับไปอ่าน `amount` จากตารางทีละแถว แต่ถ้าเก็บ `amount` ไว้ใน Index ด้วย Database ก็ตอบได้จาก Index อย่างเดียว ซึ่งเรียกว่า **Index Only Scan** ผลคือเวลาลดจาก 11 ms เหลือ 4.2 ms

```sql
CREATE INDEX idx_tx_account_time_cov
ON transactions (account_id, created_at DESC) INCLUDE (amount);
```

หลักง่ายๆ ในการเรียงคอลัมน์ของ Composite Index ก็คือ คอลัมน์ที่ Query ด้วย `=` ให้อยู่ซ้าย หลังจากนั้นค่อยตามด้วยคอลัมน์ที่ใช้ช่วง (`>=`, `<`) หรือใช้ `ORDER BY`

### Index ที่มีอยู่แต่ไม่ถูกใช้

นอกจาก Leftmost Prefix แล้ว ยังมีอีกหลายกรณีที่เราสร้าง Index ไว้แล้วแต่ Database ไม่ยอมใช้

| เขียน Query แบบนี้                                                                | ทำไม Index ไม่ช่วย                                                                         | แก้ยังไง                                                                                   |
| --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `WHERE DATE(created_at) = '2026-11-30'`                                           | Index เก็บค่า `created_at` ไว้ ไม่ได้เก็บผลของ `DATE()`                                    | เขียนเป็นช่วงแทน คือ `created_at >= '2026-11-30' AND created_at < '2026-12-01'`            |
| `WHERE description LIKE '%PAYROLL%'`                                              | B-tree เรียงจากตัวอักษรตัวแรก จึงหาคำที่อยู่กลางข้อความไม่ได้                              | ใช้ Full-text Search หรือ Trigram Index (`pg_trgm`)                                        |
| `WHERE type = 'payment'`                                                          | คอลัมน์มีแค่ 4 ค่า แต่ละค่าจึงมีเป็นล้านแถว ซึ่งอ่านทั้งตารางยังเร็วกว่า                   | ไม่ต้องทำ Index ให้คอลัมน์ที่ค่าซ้ำกันเยอะแบบนี้ หรือใช้เป็นคอลัมน์ที่ 2 ของ Composite แทน |
| `WHERE account_no = 1234567890` แต่ `account_no` เป็น `VARCHAR` (เจอบ่อยใน MySQL) | Database ต้องแปลงค่าในคอลัมน์ทุกแถวเป็นตัวเลขก่อนเทียบ ซึ่งก็เหมือนครอบคอลัมน์ด้วยฟังก์ชัน | ส่ง Parameter ให้ Type ตรงกับคอลัมน์ เช่น `'1234567890'`                                   |

> [!Question] ทำไม Database ถึงเลือก Seq Scan ทั้งที่มี Index?
> เพราะ Query Planner จะประเมินต้นทุนของทุกวิธีจากสถิติของตาราง แล้วเลือกวิธีที่ถูกที่สุด ถ้า Query จะได้แถวกลับมาเป็นสัดส่วนเยอะของตาราง การกระโดดอ่านทีละแถวผ่าน Index จะแพงกว่าอ่านทั้งตารางรวดเดียว ดังนั้นการที่ Planner ไม่ใช้ Index ก็ไม่ได้แปลว่าผิดเสมอไป และวิธีเช็คก็คือดูจาก `EXPLAIN ANALYZE` ไม่ใช่เดาเอา

---

## 3. Trade-off

ถ้า Index ทำให้อ่านเร็วขนาดนี้ ทำไมไม่ใส่ทุกคอลัมน์ไปเลย คำตอบก็คือทุก Index มีต้นทุนฝั่ง **การเขียน** และ **พื้นที่**

![[database_index_tradeoff.png]]

1. **ทุก `INSERT` ต้องอัปเดตทุก Index**: การโอนเงิน 1 ครั้งไม่ได้เขียนแค่แถวในตาราง แต่ต้องไปแทรก Key ลงในทุก Index ที่ตารางนั้นมีด้วย และการ `UPDATE` คอลัมน์ที่อยู่ใน Index ก็เช่นกัน
2. **เขียนช้าลงชัดเจน**: ในการทดลอง Insert 1 ล้านแถว ตารางที่มีแค่ Primary Key ใช้ 1.9 วินาที แต่ตารางที่มี Primary Key + Index อีก 4 ตัวใช้ 12.3 วินาที หรือช้าลงประมาณ 6.4 เท่า
3. **กินพื้นที่มากกว่าตารางได้**: ข้อมูล 1 ล้านแถวเดียวกัน ตารางใช้ 101 MB แต่ Index ทั้ง 5 ตัวรวมกันใช้ 151 MB และ Index ที่ใหญ่ขึ้นก็แย่งพื้นที่ใน RAM ที่ Database ใช้ Cache ไปด้วย

เพราะงั้นระบบอย่าง Core Banking ที่มีการเขียนตลอดเวลา จึงควรสร้าง Index ตาม Query ที่ใช้บ่อยจริงเท่านั้น และคอยลบ Index ที่ไม่มีใครใช้ ซึ่งใน PostgreSQL ดูได้จาก `pg_stat_user_indexes` ว่า Index ไหนมี `idx_scan = 0`

> [!Tip] การสร้าง Index สร้างยังไงดี?
> เราควรสร้าง Index บน Production ที่มีคนใช้อยู่ คำสั่ง `CREATE INDEX` ปกติจะล็อกตารางไม่ให้เขียนจนกว่าจะสร้างเสร็จ ซึ่งสำหรับตารางใหญ่อาจใช้เวลาหลายนาที ดังนั้นบน Production ให้ใช้ `CREATE INDEX CONCURRENTLY` ซึ่งช้ากว่าแต่ไม่บล็อกการโอนเงินของ User

---

### แหล่งข้อมูล

- [Indexes](https://www.postgresql.org/docs/current/indexes.html), [Multicolumn Indexes](https://www.postgresql.org/docs/current/indexes-multicolumn.html), [Index-Only Scans and Covering Indexes](https://www.postgresql.org/docs/current/indexes-index-only-scans.html) - PostgreSQL Docs
- [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) - PostgreSQL Docs
- [CREATE INDEX (CONCURRENTLY)](https://www.postgresql.org/docs/current/sql-createindex.html) - PostgreSQL Docs
- [PostgreSQL 18 Release Notes](https://www.postgresql.org/docs/18/release-18.html) - Skip Scan และ `uuidv7()`
- [PostgreSQL 19 Released!](https://www.postgresql.org/about/news/postgresql-19-released-3449/) - PostgreSQL News (2026-11-19)
- [Use The Index, Luke](https://use-the-index-luke.com/) - Markus Winand
- [PostgreSQL 18 on Amazon Aurora and Amazon RDS: performance enhancements](https://aws.amazon.com/blogs/database/postgresql-18-on-amazon-aurora-and-amazon-rds-performance-enhancements/) - AWS Database Blog
- [UUIDv7 Comes to PostgreSQL 18](https://www.thenile.dev/blog/uuidv7) - Nile

---
