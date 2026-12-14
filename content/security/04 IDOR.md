---
title: 04 IDOR
tags:
  - security
  - systemdesign
  - idor
  - access_token
  - access_control
---

เวลา User เปิดดูรายการเดินบัญชี App ธนาคารจะเรียก API อย่าง `GET /v1/accounts/1001/statement` โดย `1001` ก็คือเลขบัญชีของ User เอง และแนบ [[01 Access Token|Access Token]] ไปด้วย เพื่อบอก Server ว่าคนที่เรียกคือใคร

**ปัญหาคือ** ถ้า Server เช็คแค่ว่า Token ถูกต้อง แต่ไม่ได้เช็คว่าบัญชี `1001` เป็นของ User คนนี้จริงหรือเปล่า Attacker ที่มีบัญชีของตัวเองอยู่แล้ว ก็แค่เปลี่ยนเลขใน URL เป็น `1002`, `1003` ไปเรื่อยๆ ก็จะดูรายการเดินบัญชีของคนอื่นได้ทั้งหมด เราเรียกช่องโหว่แบบนี้ว่า **IDOR (Insecure Direct Object Reference)**

![[idor_overview.png]]

---

## 1. IDOR คืออะไร

สมมติว่าสมชาย (User 42) มีบัญชี `1001` ส่วนสมหญิง (User 77) มีบัญชี `1002` ปกติแล้วสมชายจะเรียก API แบบนี้

```http
GET /v1/accounts/1001/statement HTTP/1.1
Authorization: Bearer <Token ของสมชาย>
```

แต่ถ้าสมชายลองเปลี่ยนเลขใน URL เป็นบัญชีของสมหญิง ในขณะที่ยังใช้ Token ของตัวเองอยู่

```http
GET /v1/accounts/1002/statement HTTP/1.1
Authorization: Bearer <Token ของสมชาย>
```

ผลที่เกิดขึ้นคือ...

1. Server ตรวจ Token แล้วพบว่าถูกต้อง จึงถือว่า Request นี้ผ่าน ซึ่ง Token บอก Server ได้ว่าคนเรียกคือสมชาย แต่ Server ไม่ได้เอาข้อมูลนี้ไปเทียบกับเจ้าของบัญชี `1002` เลย
2. Server ดึงรายการของบัญชี `1002` ออกมาตามเลขใน URL แล้วส่งกลับไปให้สมชายทันที โดยไม่ได้ถามเลยว่าบัญชีนี้เป็นของใคร

และถ้าสมชายเขียน Script วนเปลี่ยนเลขตั้งแต่ `1000` ถึง `9999` ข้อมูลของลูกค้าทั้งธนาคารก็จะหลุดออกไปภายในไม่กี่นาที

---

## 2. เกิดจากอะไร

ต้นเหตุของ IDOR ก็คือ **Server เช็คแค่ว่า User เป็นใคร (Authentication) แต่ไม่ได้เช็คว่า User คนนั้นมีสิทธิ์กับข้อมูลชิ้นนี้หรือเปล่า (Authorization)** และในขณะเดียวกัน Server ก็เชื่อ ID ที่ Client ส่งมา ทั้งที่ Client จะแก้ค่านั้นเป็นอะไรก็ได้

ตัวอย่าง Code

```go
mux.HandleFunc("GET /v1/accounts/{id}/statement", func(w http.ResponseWriter, r *http.Request) {
	rows, err := db.Query(
		`
		SELECT id, amount, note
		FROM transactions
		WHERE account_id = $1
		`,
		r.PathValue("id"),
	)
	// ...
})
```

```ts
app.get("/v1/accounts/:id/statement", requireAuth, async (req, res) => {
  const result = await pool.query(
    `
    SELECT id, amount, note
    FROM transactions
    WHERE account_id = $1
    `,
    [req.params.id],
  )
  res.json(result.rows)
})
```

ทั้ง 2 อัน ผ่าน Middleware ที่เช็ค Login แล้ว และยังใช้ Parameterized Query ถูกต้องตาม [[01 SQL Injection|SQL Injection]] ด้วย แต่กลับไม่มีบรรทัดไหนเลยที่ถามว่า `account_id` นี้เป็นของ User ที่ Login อยู่หรือเปล่า

---

## 3. เช็คยังไง

การเช็ค IDOR ทำได้ 3 ทาง ตามช่วงเวลาของการพัฒนา ก็คือ

1. อ่าน Code ก่อน Deploy
2. ลองยิง API ด้วย User 2 คนทดสอบเองก่อน
3. ดูสัญญาณใน Production

### 1. อ่าน Code (Static Analysis)

จุดที่ต้องดูก็คือทุก Handler ที่รับ ID มาจาก Client ไม่ว่าจะอยู่ใน Path, Query String หรือ Body ว่ามีการเช็คความเป็นเจ้าของกับ User ที่ Login อยู่หรือเปล่า แต่เรื่องนี้ Tool อัตโนมัติอย่าง Semgrep หรือ CodeQL ช่วยได้น้อยมาก เพราะ Tool ไม่รู้ว่าข้อมูลชิ้นไหนควรเป็นของใคร ดังนั้นวิธีที่ได้ผลที่สุดในขั้นนี้จึงเป็น Code Review ที่มี Checklist ข้อนี้อยู่ด้วย

### 2. ลองยิง API ด้วย User 2 คนทดสอบเอง (Dynamic Testing)

การทดสอบแบบนี้ต้องทำบน Environment ของเราเอง หรือระบบที่ได้รับอนุญาตให้ทดสอบเท่านั้น เช่น staging หรือ dev โดยไล่ทีละขั้นแบบนี้

![[idor_manual_check.png]]

1. Tester เตรียม User ทดสอบ 2 คนก่อน คือ A และ B โดยแต่ละคนมีบัญชีของตัวเอง
2. หลังจากนั้น Tester ก็ Login เป็น A แล้วเรียก API ของบัญชี B โดยเปลี่ยน ID ในทุกที่ที่ ID อยู่ ทั้ง Path, Query String และ Body และต้องลองทั้งการอ่าน (`GET`) และการเขียน (`POST`, `PUT`, `DELETE`)
3. ถ้า Server ตอบ `200` พร้อมข้อมูลของ B หรือทำรายการให้สำเร็จ ก็แปลว่ามีช่องโหว่ ส่วนที่ถูกต้องคือ Server ต้องตอบ `404` เหมือนกับตอนที่บัญชีนั้นไม่มีอยู่จริง

ถ้า API มีจำนวนมาก Tester ก็สามารถใช้ Extension **Autorize** ของ Burp Suite ช่วยได้ โดย Autorize จะยิง Request ทุกตัวของ A ซ้ำอีกรอบด้วย Token ของ B ให้อัตโนมัติ แล้วเทียบให้ดูว่า Response ไหนไม่ควรผ่านแต่กลับผ่าน

### 3. สัญญาณใน Production

- **`404` จาก User คนเดียวเยอะผิดปกติ**: เพราะ User ปกติจะเปิดแค่บัญชีของตัวเอง ซึ่งไม่ควรเจอ `404` เลย ดังนั้นถ้า Token เดียวได้ `404` หลายร้อยครั้ง ก็แปลว่ามีคนกำลังไล่เดาเลขอยู่
- **ID ที่เรียงกันใน Log**: ถ้าเห็น Token เดียวเรียก `1001`, `1002`, `1003` ไปเรื่อยๆ ในเวลาไม่กี่วินาที ก็แทบจะเป็น Script แน่นอน
- **จำนวนบัญชีที่ User หนึ่งคนเข้าถึง**: User ปกติมีบัญชีแค่ไม่กี่บัญชี ดังนั้นถ้ามี User คนไหนเข้าถึงบัญชีที่ต่างกันเกินเกณฑ์ที่ตั้งไว้ เช่น เกิน 10 บัญชีในหนึ่งชั่วโมง ระบบก็ควรแจ้งเตือนทีม Security

---

## 4. ป้องกันยังไง

วิธีป้องกันหลักๆ จะมี 4 ชั้น เรียงจากสำคัญที่สุด ก็คือ

1. เช็คความเป็นเจ้าของในทุก Request
2. รวมการเช็คสิทธิ์ไว้ที่เดียว
3. ไม่รับ ID ที่ Server รู้อยู่แล้วจาก Client
4. ลดความเสียหายเมื่อมีจุดที่หลุด

### 1. เช็คความเป็นเจ้าของในทุก Request

วิธีนี้แก้ที่ต้นเหตุโดยตรง คือ... ก่อนจะดึงข้อมูลหรือทำรายการใดๆ Server ต้องเช็คก่อนว่า Object ที่ถูกขอเป็นของ User ที่ Login อยู่จริง โดยต้องเอา User ID มาจาก Token ที่ Server ตรวจแล้วเท่านั้น ไม่ใช่จากค่าที่ Client ส่งมา

![[idor_ownership_check.png]]

1. Server ตรวจ Token แล้วได้ User ID เป็น `42`
2. Server ถาม Database ว่ามีบัญชี `1002` ที่ `owner_id = 42` หรือเปล่า ซึ่งคำตอบคือไม่มี เพราะบัญชีนี้เป็นของ User `77`
3. Server จึงตอบ `404` กลับไป โดยไม่ได้ดึงรายการเดินบัญชีของ `1002` ออกมาเลย

```go
func ownsAccount(ctx context.Context, userID int64, accountID string) bool {
	var exists bool
	err := db.QueryRowContext(ctx,
		`
		SELECT EXISTS (
			SELECT 1
			FROM accounts
			WHERE id = $1
			AND owner_id = $2
		)
		`,
		accountID, userID,
	).Scan(&exists)
	return err == nil && exists
}
```

```ts
async function ownsAccount(userId: number, accountId: string) {
  const result = await pool.query(
    `
    SELECT 1
    FROM accounts
    WHERE id = $1
    AND owner_id = $2
    `,
    [accountId, userId],
  )
  return result.rowCount === 1
}
```

สังเกตว่าเราตอบ `404` แทน `403` ด้วย เพราะถ้าตอบ `403` Attacker ก็จะแยกได้ว่าเลขไหนมีบัญชีอยู่จริง แต่ไม่ใช่ของตัวเอง ซึ่งก็เป็นข้อมูลที่ช่วยให้ Attacker เดาต่อได้ง่ายขึ้น

### 2. รวมการเช็คสิทธิ์ไว้ที่เดียว

ถ้า Developer ต้องเขียน `ownsAccount` เองในทุก Handler ก็น่าจะไม่ไหว ดังนั้นวิธีที่ดีกว่าคือการทำเป็น Middleware ครอบทุก Route ที่มี `{id}` ของบัญชีอยู่ แล้วให้ Middleware ตอบ `404` ไว้ก่อนเสมอ ถ้าเช็คแล้วไม่ผ่าน (เรียกว่า Deny by Default)

```go
func requireAccountOwner(next http.HandlerFunc) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		if !ownsAccount(r.Context(), currentUserID(r), r.PathValue("id")) {
			http.NotFound(w, r)
			return
		}
		next(w, r)
	}
}

mux.HandleFunc("GET /v1/accounts/{id}/statement", requireAccountOwner(getStatement))
mux.HandleFunc("POST /v1/accounts/{id}/transfers", requireAccountOwner(createTransfer))
```

```ts
async function requireAccountOwner(req: Request, res: Response, next: NextFunction) {
  if (!(await ownsAccount(res.locals.userId, req.params.id))) {
    return void res.sendStatus(404)
  }
  next()
}

app.get("/v1/accounts/:id/statement", requireAuth, requireAccountOwner, getStatement)
app.post("/v1/accounts/:id/transfers", requireAuth, requireAccountOwner, createTransfer)
```

แต่ Middleware นี้เช็คแค่ ID ที่อยู่ใน Path เท่านั้น ดังนั้นถ้า API ไหนรับ ID มาใน Body เช่น API โอนเงินที่รับบัญชีต้นทางมาเป็น `{ "fromAccount": "1002" }` Handler ก็ยังต้องเรียก `ownsAccount` กับค่านั้นเองอยู่ดี ไม่อย่างนั้นสมชายก็จะโอนเงินออกจากบัญชีของสมหญิงได้

### 3. ไม่รับ ID ที่ Server รู้อยู่แล้วจาก Client

ข้อมูลบางอย่าง Server รู้อยู่แล้วจาก Token ว่าเป็นของใคร เช่น โปรไฟล์ของ User เอง ดังนั้นแทนที่จะออกแบบ API เป็น `GET /v1/users/42/profile` ซึ่งเปิดโอกาสให้ใครเปลี่ยน `42` ก็ได้ เราก็ออกแบบเป็น `GET /v1/me/profile` แล้วให้ Server ดึง User ID จาก Token เอง ผลก็คือ Client ไม่มี ID ให้แก้ตั้งแต่แรก ช่องโหว่แบบนี้จึงหายไปทั้งก้อน

### 4. ลดความเสียหายเมื่อมีจุดที่หลุด

- **ใช้ ID ที่เดาไม่ได้**: ถ้าเลขบัญชีภายในระบบเป็น UUID แทนเลขเรียง Attacker ก็จะวน Script เดาเลขแบบ `1001`, `1002` ไม่ได้ (อ่านเพิ่มเติมได้ใน [[02 Unique ID Generator|Unique ID Generator]])
- **เขียน Test ข้าม User ไว้ใน CI**: เช่น Test ที่ Login เป็น A แล้วเรียกทุก Endpoint ด้วย ID ของ B แล้ว Assert ว่าต้องได้ `404` ทุกตัว ดังนั้นถ้ามี Endpoint ใหม่ที่ลืมเช็คสิทธิ์ Test ก็จะพังก่อนขึ้น Production
- **Rate Limit และแจ้งเตือน**: ถ้า Token เดียวได้ `404` เกินจำนวนที่กำหนด ระบบก็ควรบล็อกชั่วคราวและแจ้งทีม Security ตามสัญญาณในหัวข้อ 3.

> [!Question] ถ้าเปลี่ยน ID เป็น UUID แล้ว ยังต้องเช็คความเป็นเจ้าของอยู่ไหม?
> ยังต้องเช็คเหมือนเดิม เพราะ UUID แค่ทำให้เดายากขึ้น แต่ไม่ได้ทำให้ Attacker ไม่มีทางรู้ ID เช่น ID อาจหลุดไปกับ URL ที่ User แชร์, อยู่ใน Log หรืออยู่ใน Response ของ API อื่น อย่างรายชื่อผู้รับโอน ซึ่งพอ Attacker ได้ ID มาแล้ว ถ้า Server ไม่เช็คความเป็นเจ้าของ ก็จะเข้าถึงได้เหมือนเดิม

---
