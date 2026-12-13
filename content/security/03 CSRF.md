---
title: 03 CSRF
tags:
  - security
  - systemdesign
  - csrf
  - cookie
---

เวลา User Login เข้าเว็บธนาคาร Server จะเก็บ Session ไว้ใน [[04 Cookie|Cookie]] แล้วหลังจากนั้น Browser ก็จะแนบ Cookie นี้ไปกับทุก Request ที่ส่งไปหา Domain ของธนาคารให้เอง User จึงไม่ต้อง Login ใหม่ทุกครั้งที่กดเปลี่ยนหน้า

**ปัญหาคือ** Browser แนบ Cookie ให้ โดยไม่สนว่า Request นั้นถูกสั่งมาจากหน้าเว็บไหน ดังนั้นถ้าเหยื่อที่ Login ค้างไว้ เผลอเปิดหน้าเว็บของ Attacker หน้าเว็บนั้นก็สามารถสั่งให้ Browser ของเหยื่อส่ง Request โอนเงินไปที่ธนาคารได้ แล้ว Server ก็จะเห็นว่า Request นี้มี Cookie ของเหยื่อแนบมาด้วย จึงทำรายการให้ เสมือนว่าเหยื่อกดโอนเอง เราเรียกการโจมตีแบบนี้ว่า **CSRF (Cross-Site Request Forgery)**

CSRF ต่างจาก [[02 XSS|XSS]] ตรงที่ Attacker ไม่ได้รัน Script บนหน้าเว็บของธนาคารเลย และก็ไม่เคยเห็น Cookie ของเหยื่อด้วย แต่ Attacker ยืมมือ Browser ของเหยื่อให้ส่ง Request ไปแทน

![[csrf_overview.png]]

---

## ## 1. CSRF คืออะไร

สมมติว่าหน้าโอนเงินของธนาคารเป็น Form ธรรมดา ซึ่งพอ User กดยืนยัน Browser ก็จะส่ง Request ไป

```http
POST /v1/transfers HTTP/1.1
Host: bank.example
Cookie: session_id=abc123
Content-Type: application/x-www-form-urlencoded

to=111-1-11111-1&amount=500
```

Server ตรวจแค่ว่า `session_id` ถูกต้องมั้ย ถ้าถูกก็โอนเงินจากบัญชีของเจ้าของ Session ไปให้ ทีนี้ Attacker ก็แค่สร้างหน้าเว็บที่มี Form หน้าตาเหมือนกันทุกอย่าง แต่เปลี่ยนเลขบัญชีปลายทางเป็นของตัวเอง แล้วสั่งให้ Form ส่งตัวเองทันทีที่หน้าโหลดเสร็จ

```html
<form action="https://bank.example/v1/transfers" method="POST">
  <input type="hidden" name="to" value="666-6-66666-6" />
  <input type="hidden" name="amount" value="50000" />
</form>
<script>
  document.forms[0].submit()
</script>
```

หลังจากนั้น Attacker ก็ส่งลิงก์ของหน้า Form นี้ให้เหยื่อผ่าน SMS หรือโฆษณา ซึ่งเมื่อเหยื่อเปิดลิงก์ ผลที่เกิดขึ้นคือ

1. Browser ของเหยื่อส่ง Request ไปที่ `bank.example` และเพราะ Request นี้วิ่งไปที่ Domain ของธนาคาร Browser ก็เลยแนบ Cookie `session_id` ของเหยื่อไปให้เองด้วย
2. Server เห็น Session ที่ถูกต้อง จึงโอนเงิน 50,000 บาทไปที่บัญชีของ Attacker `666-6-66666-6`

ในมุมของเหยื่อ จะเห็นแค่หน้าว่างแป๊บเดียว เพราะ Input ทุกช่องเป็น `hidden` และ Form ก็ไม่มีปุ่มให้เห็น หลังจากนั้น Browser ก็จะเปลี่ยนไปที่หน้าตอบกลับของธนาคาร แต่ตอนนั้นเงินก็ถูกโอนไปแล้วนั่นเอง

สังเกตว่า Attacker อ่าน Response ที่ธนาคารตอบกลับมาไม่ได้เลย เพราะ Browser ไม่ยอมให้หน้าเว็บของ Domain หนึ่งอ่านข้อมูลของอีก Domain หนึ่ง (เรียกว่า Same-Origin Policy) แต่สำหรับการโอนเงิน แค่ทำให้ Request ไปถึง Server ได้ก็พอแล้ว

---

## 2. เกิดจากอะไร

ต้นเหตุของ CSRF ก็คือ **Server เชื่อ Request เพียงเพราะมี Cookie ที่ถูกต้องแนบมา โดยไม่ได้เช็คว่า Request นั้นถูกส่งมาจากหน้าเว็บของตัวเองจริงๆ** เพราะ Cookie บอกได้แค่ว่า Browser นี้เป็นของใคร แต่บอกไม่ได้ว่าเจ้าของตั้งใจส่ง Request นี้หรือเปล่า

ตัวอย่าง Code

```go
http.SetCookie(w, &http.Cookie{
	Name:     "session_id",
	Value:    sessionID,
	HttpOnly: true,
	Secure:   true,
	SameSite: http.SameSiteNoneMode,
})

mux.HandleFunc("POST /v1/transfers", func(w http.ResponseWriter, r *http.Request) {
	user := sessionUser(r)
	transfer(user, r.FormValue("to"), r.FormValue("amount"))
})
```

```ts
res.cookie("session_id", sessionId, {
  httpOnly: true,
  secure: true,
  sameSite: "none",
})

app.post("/v1/transfers", (req, res) => {
  const user = sessionUser(req)
  transfer(user, req.body.to, req.body.amount)
  res.sendStatus(200)
})
```

ทั้ง 2 อัน ตั้ง Cookie ให้ส่งข้าม Site ได้ (`SameSite=None`) และ Handler ก็เช็คแค่ Session โดยไม่มีอะไรยืนยันเลยว่า Request มาจากหน้าเว็บของธนาคารเอง

> [!Question] เดี๋ยวนี้ Browser ตั้ง `SameSite=Lax` ให้อัตโนมัติแล้วไม่ใช่เหรอ?
> ใช่ แต่เฉพาะ Chrome และ Edge เท่านั้น ส่วน Firefox และ Safari ไม่ได้ทำแบบนี้ นอกจากนี้ Chrome เองก็ยังยอมแนบ Cookie ที่ไม่ได้ตั้ง `SameSite` ไปกับ POST ข้าม Site ได้ ในช่วง 2 นาทีแรกหลังจากที่ Cookie ถูกสร้าง (เรียกว่า Lax+POST) ซึ่งก็คือช่วงที่ User เพิ่ง Login มาพอดี ดังนั้นเราจึงควรตั้ง `SameSite` เองทุกครั้ง แทนที่จะพึ่งค่า Default ของ Browser

---

## 3. เช็คยังไง

การเช็ค CSRF ทำได้ 3 ทาง ตามช่วงเวลาของการพัฒนา ก็คือ

1. อ่าน Code ก่อน Deploy
2. ลองยิง Request ข้าม Site ทดสอบเองก่อน
3. ดูสัญญาณใน Production

### 1. อ่าน Code (Static Analysis)

จุดที่ต้องดูมีอยู่ 3 จุด ก็คือ...

- Cookie ของ Session ตั้ง `SameSite` ไว้เป็นอะไร
- มี Endpoint ไหนที่เปลี่ยนข้อมูลผ่าน `GET` หรือเปล่า
- Endpoint ที่เปลี่ยนข้อมูลทุกตัวผ่าน Middleware ที่เช็ค CSRF ครบหรือยัง (ใช้ Tool อย่าง **CodeQL** (กฎ `js/missing-token-validation`) หรือ **Semgrep** ช่วยหาได้)

### 2. ลองยิง Request ข้าม Site ทดสอบเอง (Dynamic Testing)

การทดสอบแบบนี้ต้องทำบน Environment ของเราเอง หรือระบบที่ได้รับอนุญาตให้ทดสอบเท่านั้น เช่น staging หรือ dev โดยไล่ทีละขั้นแบบนี้

![[csrf_manual_check.png]]

1. Tester Login เข้าเว็บธนาคารก่อน แล้วเปิด DevTools ที่แท็บ Application → Cookies เพื่อดูว่า Cookie ของ Session ตั้ง `SameSite` ไว้เป็นอะไร ถ้าเป็น `None` หรือว่างไว้ ก็ถือว่าเสี่ยงไว้ก่อน
2. หลังจากนั้น Tester ก็สร้างหน้าเว็บบน Domain อื่น ที่มี Form ส่งตัวเองอัตโนมัติเหมือนตัวอย่างในหัวข้อ 1. (Burp Suite Professional มีเมนู Generate CSRF PoC ไว้สร้างให้) แล้วเปิดหน้านั้นใน Browser เดียวกัน ถ้ารายการโอนสำเร็จ ก็แปลว่ามีช่องโหว่แน่นอน
3. ถ้าระบบมี CSRF Token อยู่แล้ว Tester ก็ต้องลองต่อว่า Server ยังรับ Request อยู่ไหม เมื่อลบ Token ทิ้ง ใช้ Token ของอีก Session หนึ่ง หรือเปลี่ยนจาก `POST` เป็น `GET` เพราะถ้า Server ยังรับ ก็แปลว่าการเช็ค Token ยังมีรูอยู่

### 3. สัญญาณใน Production

- **Request ที่มาจาก Site อื่น**: ทุก Request ที่ส่งจาก Browser สมัยใหม่จะมี Header `Sec-Fetch-Site` บอกว่ามาจาก Site เดียวกันหรือเปล่า (อธิบายในหัวข้อถัดไป) ดังนั้นถ้าเรา Log ค่านี้ไว้ แล้วเห็น `POST /v1/transfers` ที่มีค่าเป็น `cross-site` ก็แปลว่ามีคนพยายามยิง Request ข้าม Site เข้ามา
- **User หลายคนโอนไปบัญชีเดียวกันในเวลาใกล้ๆ กัน**: เพราะ CSRF มักมาเป็นแคมเปญ เช่น ส่ง SMS ลิงก์เดียวกันให้คนจำนวนมาก ผลก็คือบัญชีปลายทางของ Attacker จะได้รับเงินจากหลายบัญชีพร้อมๆ กัน
- **User แจ้งว่าไม่ได้ทำรายการ แต่ Session ดูปกติทุกอย่าง**: เพราะ CSRF ใช้ Browser และ Session ของเหยื่อจริงๆ ดังนั้น IP และอุปกรณ์ที่ทำรายการก็จะเป็นของเหยื่อเอง ซึ่งต่างจากกรณีที่ Session ถูกขโมยไปใช้จากเครื่องอื่น

---

## 4. ป้องกันยังไง

วิธีป้องกันหลักๆ จะมี 4 ชั้น เรียงจากสำคัญที่สุด ก็คือ

1. ตั้ง `SameSite` ให้ Cookie
2. เช็ค `Sec-Fetch-Site` และ `Origin` ที่ Server
3. CSRF Token
4. ลดความเสียหายเมื่อมีจุดที่หลุด

### 1. ตั้ง `SameSite` ให้ Cookie

`SameSite` คือ Attribute ของ Cookie ที่บอก Browser ว่าจะแนบ Cookie นี้ไปกับ Request ที่ถูกสั่งมาจาก Site อื่นหรือไม่ ซึ่งมีให้เลือก 3 ค่า ก็คือ `Strict`, `Lax` และ `None` โดยแต่ละค่าจะแนบ Cookie ไปกับ Request แต่ละแบบไม่เหมือนกัน ตามรูปด้านล่างนี้ (ทดสอบจริงบน Chrome)

![[csrf_same_site.png]]

1. ถ้าหน้าเว็บของ Attacker ส่ง Form แบบ `POST` มาที่ธนาคาร Browser จะแนบเฉพาะ Cookie ที่เป็น `None` เท่านั้น
2. ถ้าหน้าเว็บของ Attacker แอบโหลด `<img>` หรือเรียก `fetch()` มาที่ธนาคาร Browser ก็จะแนบเฉพาะ Cookie ที่เป็น `None` เหมือนกัน
3. แต่ถ้าหน้าเว็บของ Attacker พาเหยื่อเปลี่ยนหน้าไปที่ธนาคารด้วย `GET` เช่น คลิกลิงก์ Browser จะแนบทั้ง `Lax` และ `None` ไปด้วย ซึ่งตรงนี้ก็คือเหตุผลที่ `Lax` ยังยอมให้ User คลิกลิงก์จากที่อื่นเข้ามาแล้วยัง Login อยู่
4. ส่วน Subdomain ของธนาคารเอง เช่น `blog.bank.example` จะนับเป็น Site เดียวกัน ดังนั้น Browser จะแนบ Cookie ทุกตัวไปให้ รวมถึง `Strict` ด้วย

ดังนั้น Cookie ของ Session ควรตั้งเป็น `Lax` เป็นอย่างน้อย และถ้าเป็นหน้าที่ไม่จำเป็นต้องให้ User คลิกลิงก์จากที่อื่นเข้ามาแล้ว Login ค้างอยู่ ก็ตั้งเป็น `Strict` ได้เลย

```go
http.SetCookie(w, &http.Cookie{
	Name:     "session_id",
	Value:    sessionID,
	HttpOnly: true,
	Secure:   true,
	SameSite: http.SameSiteLaxMode,
})
```

```ts
res.cookie("session_id", sessionId, {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
})
```

แต่ `SameSite` อย่างเดียวยังไม่พอ เพราะจากข้อ 3. และ 4. จะเห็นว่า `Lax` ยังแนบ Cookie ไปกับ `GET` ที่มาจาก Site อื่น และ Subdomain ที่โดนยึดก็ยังส่ง Request มาพร้อม Cookie ได้ทุกตัว

### 2. เช็ค `Sec-Fetch-Site` และ `Origin` ที่ Server

ทุก Request ที่ส่งจาก Browser สมัยใหม่ (ตั้งแต่ปี 2023) จะมี Header `Sec-Fetch-Site` ติดมาด้วย ซึ่งบอกว่า Request นี้ถูกสั่งมาจากไหน โดยมีค่าเป็น `same-origin` (หน้าเว็บของเราเอง), `same-site` (Subdomain อื่นของเรา), `cross-site` (เว็บอื่น) หรือ `none` (User พิมพ์ URL เองหรือกด Bookmark) และเพราะ JavaScript แก้ค่าของ Header นี้ไม่ได้ Server จึงเชื่อค่านี้ได้

ดังนั้น Server ก็แค่ปฏิเสธทุก Request ที่เปลี่ยนข้อมูล (`POST`, `PUT`, `DELETE`) ที่ไม่ได้มาจาก `same-origin` หรือ `none` ซึ่งใน Go 1.25 ขึ้นไปมี Middleware นี้มาให้ใน Standard Library แล้ว

```go
handler := http.NewCrossOriginProtection().Handler(mux)
http.ListenAndServe(":8080", handler)
```

ส่วนใน TypeScript ก็เขียน Middleware ที่ทำงานแบบเดียวกันได้ไม่ยาก โดยถ้าไม่มี `Sec-Fetch-Site` (Browser รุ่นเก่า) ก็ให้เทียบ `Origin` กับ `Host` แทน และถ้าไม่มีทั้งคู่ ก็แปลว่าไม่ได้มาจาก Browser เช่น Server เรียกกันเอง จึงปล่อยผ่านได้

```ts
const SAFE_METHODS = ["GET", "HEAD", "OPTIONS"]

app.use((req, res, next) => {
  if (SAFE_METHODS.includes(req.method)) return next()

  const site = req.get("Sec-Fetch-Site")
  if (site === "same-origin" || site === "none") return next()

  if (!site) {
    const origin = req.get("Origin")
    if (!origin || new URL(origin).host === req.get("Host")) return next()
  }

  res.status(403).send("cross-origin request blocked")
})
```

วิธีนี้ปิดช่องโหว่จาก `SameSite` ได้ทั้ง 2 ข้อ เพราะ Request จาก Subdomain จะมีค่าเป็น `same-site` ซึ่งไม่ผ่าน แต่ Middleware ทั้ง 2 ตัวปล่อย `GET` ผ่านเสมอ ดังนั้นเราต้องไม่ใช้ `GET` เปลี่ยนข้อมูลเด็ดขาด (ดูข้อ 4.)

### 3. CSRF Token

CSRF Token คือค่าสุ่มที่ Server สร้างเก็บไว้ใน Session แล้วฝังไว้ใน Form ของหน้าเว็บตัวเอง ทีนี้เมื่อ User กด Submit Server ก็จะเทียบว่า Token ที่ส่งมาตรงกับใน Session หรือเปล่า ซึ่ง Attacker ไม่มีทางรู้ค่านี้ เพราะ Same-Origin Policy ไม่ยอมให้หน้าเว็บของ Attacker อ่าน HTML ของธนาคาร ดังนั้น Form ปลอมของ Attacker จึงไม่มี Token ที่ถูกต้องแนบไปด้วย

```html
<input type="hidden" name="csrf_token" value="{{.CSRFToken}}" />
```

```go
func newCSRFToken() string {
	b := make([]byte, 32)
	rand.Read(b)
	return base64.RawURLEncoding.EncodeToString(b)
}

func validCSRFToken(r *http.Request, s *Session) bool {
	got := r.FormValue("csrf_token")
	return s.CSRFToken != "" &&
		subtle.ConstantTimeCompare([]byte(got), []byte(s.CSRFToken)) == 1
}
```

```ts
const newCsrfToken = () => randomBytes(32).toString("base64url")

function validCsrfToken(got: string | undefined, expected: string | undefined) {
  if (!got || !expected) return false
  const a = Buffer.from(got)
  const b = Buffer.from(expected)
  return a.length === b.length && timingSafeEqual(a, b)
}
```

ทั้ง 2 อัน ต้องเช็คก่อนว่า Token ไม่ใช่ค่าว่าง เพราะถ้า Session ยังไม่มี Token แล้ว Attacker ก็ส่งค่าว่างมา การเทียบก็จะได้ผลว่าตรงกัน และต้องเทียบด้วย Function แบบ Constant Time เพื่อไม่ให้ Attacker เดา Token จากเวลาที่ Server ใช้เทียบได้

ปัจจุบันข้อ 1. กับข้อ 2. ก็กันได้เกือบทุกกรณีแล้ว ดังนั้น CSRF Token จึงเหมาะกับระบบที่ต้องรองรับ Browser รุ่นเก่า หรือระบบที่ต้องการอีกชั้นหนึ่งไว้กันพลาด

> [!Question] ถ้าเว็บมีช่องโหว่ XSS อยู่ CSRF Token ยังช่วยได้ไหม?
> ไม่ได้ เพราะ Script ที่รันผ่าน XSS อยู่บนหน้าเว็บของธนาคารเอง จึงอ่าน Token ใน Form ได้ และ Request ที่ส่งออกไปก็จะมี `Sec-Fetch-Site` เป็น `same-origin` ด้วย ดังนั้นวิธีป้องกัน CSRF ทุกวิธีจะใช้ไม่ได้ทันที ถ้ายังมี [[02 XSS|XSS]] อยู่

### 4. ลดความเสียหายเมื่อมีจุดที่หลุด

- **ห้ามใช้ `GET` เปลี่ยนข้อมูล**: เพราะ `GET` ผ่านทั้ง `SameSite=Lax` และ Middleware ในข้อ 2. ไปได้ ดังนั้นถ้ามี Endpoint อย่าง `GET /v1/transfers?to=...` อยู่ ทุกวิธีที่พูดมาก็จะช่วยอะไรไม่ได้เลย
- **ยืนยันตัวตนซ้ำก่อนทำรายการสำคัญ**: ถ้าการโอนเงินต้องกรอก OTP ที่ส่งไปมือถือก่อน (อ่านเพิ่มเติมได้ใน [[08 MFA|MFA]]) ต่อให้ Request ปลอมไปถึง Server ได้ Attacker ก็ไม่มี OTP ที่จะส่งตามไปยืนยัน รายการก็จะไม่สำเร็จ
