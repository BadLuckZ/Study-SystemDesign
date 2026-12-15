---
title: 05 SSRF
tags:
  - security
  - systemdesign
  - ssrf
  - cloud
---

---

หลายระบบมี Feature ที่ให้ User ส่ง URL เข้ามา แล้ว Server เป็นคนไปดึงข้อมูลจาก URL นั้นให้ เช่น หน้าตั้งค่าของร้านค้าที่รับชำระเงินผ่านธนาคาร ซึ่งให้ร้านค้าใส่ URL ของโลโก้ร้าน แล้ว Server ก็จะดาวน์โหลดรูปมาเก็บไว้แสดงบนหน้าจ่ายเงิน

**ปัญหาคือ** Server ของเราอยู่ใน Network ภายในของบริษัท ซึ่งเข้าถึงได้หลายอย่างที่คนข้างนอกเข้าไม่ได้ ดังนั้นถ้า Server ยอมยิง Request ไปที่ URL อะไรก็ได้ที่ User ส่งมา Attacker ก็สามารถใช้ Server ของเราเป็นทางผ่านเข้าไปข้างในได้ เราเรียกการโจมตีแบบนี้ว่า **SSRF (Server-Side Request Forgery)**

![[ssrf_overview.png]]

---

## 1. SSRF คืออะไร

สมมติว่าร้านค้าตั้งโลโก้ร้านผ่าน API แบบนี้ แล้วหลังจากนั้นโลโก้ที่ Server ดาวน์โหลดมาก็จะเปิดดูได้ที่ `/logos/{merchantId}`

```http
POST /v1/merchants/88/logo HTTP/1.1
Content-Type: application/json

{ "logoUrl": "https://shop.example/logo.png" }
```

ถ้าร้านค้าปกติใส่ URL ของรูปมา Server ก็จะดาวน์โหลดรูปมาเก็บไว้ตามที่ตั้งใจ แต่ถ้า Attacker สมัครเป็นร้านค้า แล้วใส่ URL ว่า...

```json
{ "logoUrl": "http://169.254.169.254/latest/meta-data/iam/security-credentials/" }
```

ซึ่ง `169.254.169.254` คือ Metadata Service ของ AWS เป็น IP ที่เหมือนกันในทุกเครื่องบน AWS และเรียกได้จากในเครื่อง Server เท่านั้น มีหน้าที่แจก Credentials ชั่วคราวให้ Server เอาไปเรียก AWS API ทีนี้พอ Server ยิงไปที่ URL นี้ ก็จะได้ชื่อ Role ของ Server กลับมา เช่น `merchant-portal-role` แล้ว Attacker ก็แค่ตั้งโลโก้ใหม่อีกรอบโดยต่อชื่อนี้ท้าย URL ก็จะได้ Credentials ออกมาแบบนี้

```json
{
  "AccessKeyId": "ASIA...",
  "SecretAccessKey": "wJalr...",
  "Token": "IQoJb3JpZ2luX2Vj..."
}
```

ผลที่เกิดขึ้นคือ...

1. Server บันทึก Credentials ชุดนี้ไว้เป็นไฟล์โลโก้ของร้าน เพราะ Server ไม่ได้สนใจว่าสิ่งที่ดาวน์โหลดมาเป็นรูปจริงหรือเปล่า
2. Attacker เปิด `/logos/88` ก็ได้ Credentials ไป แล้วเอาไปเรียก AWS API ได้ทุกอย่างที่ Server ตัวนั้นมีสิทธิ์ เช่น อ่านไฟล์ใน S3

### SSRF ต่างจาก CSRF ยังไง

ทั้งคู่คือการหลอกให้คนอื่นส่ง Request แทน Attacker (Request Forgery) แต่ต่างกันตรงที่ใครเป็นคนส่ง

|                           | [[03 CSRF\|CSRF]]                      | SSRF                                      |
| ------------------------- | -------------------------------------- | ----------------------------------------- |
| **ใครเป็นคนส่ง Request**  | Browser ของเหยื่อ                      | Server ของเราเอง                          |
| **Attacker ยืมอะไรไปใช้** | Cookie ของเหยื่อ                       | ตำแหน่งของ Server ที่อยู่ใน Network ภายใน |
| **ปลายทางของ Request**    | เว็บธนาคาร เพื่อทำรายการแทนเหยื่อ      | Service ภายในที่คนข้างนอกเข้าไม่ถึง       |
| **กันที่ไหน**             | เช็คว่า Request มาจากหน้าเว็บของเราเอง | เช็คว่าปลายทางไม่ใช่ IP ภายใน             |

พูดง่ายๆ ก็คือ CSRF หลอก **Browser ของ User** ให้ทำรายการกับธนาคาร ส่วน SSRF หลอก **Server ของธนาคาร** ให้เข้าไปหาของข้างใน

---

## 2. Server ของเราไปถึงอะไรได้บ้าง

ต้นเหตุของ SSRF ก็คือ **Server ยิง Request ไปที่ URL ที่ User เป็นคนกำหนด โดยไม่ได้จำกัดว่าปลายทางไปได้ที่ไหนบ้าง** ซึ่งปัญหาจะหนักแค่ไหน ก็ขึ้นอยู่กับว่าจากในเครื่อง Server มองเห็นอะไรบ้าง ซึ่งในระบบจริงก็มักจะมี...

- **Metadata Service ของ Cloud** ตามตัวอย่างในหัวข้อ 1.
- **Service บนเครื่อง Server เอง** เช่น หน้า Debug ที่เปิดไว้แค่ `127.0.0.1` เพราะคิดว่าคนข้างนอกเข้าไม่ได้ แต่ SSRF ทำให้ Request เกิดขึ้นจากในเครื่องนั้นเอง
- **Service ภายในที่ไม่มี Login** เพราะทีมคิดว่าเข้าได้จากใน Network เท่านั้น แต่ Request จาก Server ของเราก็คือ Request จากใน Network เหมือนกัน

Attacker ไม่จำเป็นต้องรู้ IP ของ Service พวกนั้นมาก่อน เพราะ IP ภายในของทุกบริษัทจะอยู่ในไม่กี่ช่วงเท่านั้น เช่น `10.x.x.x` หรือ `192.168.x.x` ดังนั้น Attacker ก็แค่ตั้งโลโก้เป็น `http://10.0.0.1:8080/`, `http://10.0.0.2:8080/` ไล่ไปเรื่อยๆ แล้วดูว่า Server ตอบกลับมาต่างกันยังไง เช่น ถ้าได้ Error ว่า `connection refused` ทันที ก็แปลว่ามีเครื่องอยู่แต่ Port ปิด ส่วนถ้ารอจน Timeout ก็มักจะแปลว่าไม่มีเครื่องอยู่ และถ้าตอบกลับมาสำเร็จ ก็แปลว่าเจอ Service แล้ว ซึ่งก็คือการใช้ Server ของเราสแกน Network ภายในแทน Attacker นั่นเอง

ตัวอย่าง Code

```go
mux.HandleFunc("POST /v1/merchants/{id}/logo", func(w http.ResponseWriter, r *http.Request) {
	var body struct {
		LogoURL string `json:"logoUrl"`
	}
	json.NewDecoder(r.Body).Decode(&body)

	resp, err := http.Get(body.LogoURL)
	if err != nil {
		http.Error(w, err.Error(), http.StatusBadRequest)
		return
	}
	defer resp.Body.Close()
	saveLogo(r.PathValue("id"), resp.Body)
})
```

```ts
app.post("/v1/merchants/:id/logo", async (req, res) => {
  const resp = await fetch(req.body.logoUrl)
  await saveLogo(req.params.id, await resp.arrayBuffer())
  res.sendStatus(204)
})
```

ทั้ง 2 อัน เอา URL จาก User ไปยิงตรงๆ และตัว Go ยังส่ง `err.Error()` ดิบๆ กลับไปให้ User ด้วย ซึ่งก็คือ Error ที่ Attacker ใช้แยกว่า IP ไหนมีเครื่องอยู่ตามที่อธิบายไปข้างบน

---

## 3. ทำไมกรอง URL แล้วยังโดน

พอรู้ว่ามีปัญหา สิ่งแรกที่ Developer ส่วนใหญ่ทำก็คือ เขียนตัวกรองว่าถ้า Host ของ URL เป็นที่อยู่ภายใน ก็ปฏิเสธไปเลย

```go
func isBlocked(raw string) bool {
	u, err := url.Parse(raw)
	if err != nil {
		return true
	}
	host := u.Hostname()
	return host == "localhost" || strings.HasPrefix(host, "127.") || strings.HasPrefix(host, "10.") || host == "169.254.169.254"
}
```

```ts
function isBlocked(raw: string) {
  const host = new URL(raw).hostname
  return (
    host === "localhost" ||
    host.startsWith("127.") ||
    host.startsWith("10.") ||
    host === "169.254.169.254"
  )
}
```

ทีนี้เราลองยิง URL 8 แบบ ที่ทุกแบบชี้ไปที่ Service ตัวเดียวกันบน `127.0.0.1` ผ่านตัวกรองนี้จริงๆ ผลที่ได้เป็นแบบนี้

![[ssrf_filter_bypass.png]]

1. **เขียน IP ในรูปแบบอื่น** เช่น `2130706433` ซึ่งก็คือ `127.0.0.1` ในรูปเลขฐานสิบ ถึงฝั่ง Go จะแปลงชื่อนี้เป็น IP ไม่ได้ แต่ฝั่ง TypeScript `new URL()` แปลงกลับเป็น `127.0.0.1` ได้

2. **IPv4 ที่เขียนในรูป IPv6** เช่น `[::ffff:127.0.0.1]` ซึ่งไม่ได้ขึ้นต้นด้วย `127.` จึงผ่านตัวกรองทั้ง 2 ภาษา และฝั่ง Go ก็ดึงข้อมูลออกมาได้จริง

3. **Domain ที่ชี้ไป IP ภายใน และ Redirect** กลุ่มนี้หลุดทั้ง 2 ภาษา เพราะ Attacker ตั้ง Domain ของตัวเองให้ชี้ไปที่ `127.0.0.1` หรือใช้ URL ที่ดูปกติ แต่ตอบกลับมาเป็น `302` ให้ไปที่ IP ภายในต่อ ซึ่งตัวกรองเห็นแค่ชื่อ Domain เท่านั้น

สรุปก็คือ ตัวกรองเช็คจากข้อความใน URL แต่ Request จริงไปตาม IP ที่เชื่อมต่อจริง ซึ่ง 2 อย่างนี้ไม่จำเป็นต้องตรงกันเลย และต่อให้เราแปลง Domain เป็น IP แล้วเช็คก่อนยิงก็ยังไม่พอ เพราะ Attacker ตั้ง DNS ให้ตอบ IP ปกติตอนที่เราเช็ค แล้วตอบเป็น IP ภายในตอนที่เรายิงจริงได้ (เรียกว่า DNS Rebinding)

---

## 4. แก้ยังไง

วิธีที่ปลอดภัยที่สุดคือไม่ให้ Server ไปดึงอะไรจาก URL ของ User เลย เช่น ให้ร้านค้าอัปโหลดไฟล์โลโก้ขึ้นมาตรงๆ แทน แต่ถ้าจำเป็นต้องรับ URL จริงๆ อย่าง [[15 Webhook|Webhook]] ก็ต้องย้ายการเช็คจากข้อความใน URL ไปเป็น **IP ที่กำลังจะเชื่อมต่อจริง** และเช็คใหม่ทุกครั้งที่เปิด Connection

![[ssrf_connect_check.png]]

1. ถ้า Server เช็คแค่ครั้งเดียวตอนรับ URL เข้ามา DNS Rebinding หรือ Redirect ก็จะพา Request ไปที่ IP ภายในได้หลังจากที่เช็คผ่านไปแล้ว

2. แต่ถ้า Server เช็ค IP ทุกครั้งที่กำลังจะเปิด Connection ไม่ว่าจะ Redirect ไปกี่ทอด IP สุดท้ายก็จะถูกเช็คก่อนที่ Request จะออกไปเสมอ

ใน Go เราทำแบบนี้ได้ด้วย `Control` ของ `net.Dialer` ซึ่งจะถูกเรียกทุกครั้งก่อนเปิด Connection รวมถึงตอน Redirect ด้วย

```go
func safeControl(network, address string, _ syscall.RawConn) error {
	host, _, err := net.SplitHostPort(address)
	if err != nil {
		return err
	}
	ip, err := netip.ParseAddr(host)
	if err != nil {
		return err
	}
	ip = ip.Unmap()
	if ip.IsLoopback() || ip.IsPrivate() || ip.IsLinkLocalUnicast() || ip.IsUnspecified() {
		return fmt.Errorf("blocked address %s", ip)
	}
	return nil
}

var safeClient = &http.Client{
	Timeout: 10 * time.Second,
	Transport: &http.Transport{
		DialContext: (&net.Dialer{Control: safeControl}).DialContext,
	},
}
```

ซึ่ง `ip.Unmap()` ก็คือการแปลง `::ffff:127.0.0.1` กลับเป็น `127.0.0.1` ก่อนเช็ค และพอลอง URL ทั้ง 8 แบบในหัวข้อ 3. กับ `safeClient` ตัวนี้ ทุกแบบก็ถูกบล็อกหมด

ส่วนใน TypeScript วิธีที่อ่านง่ายที่สุดคือ แปลง Domain เป็น IP เอง เช็ค IP นั้น แล้วเชื่อมต่อไปที่ IP นั้นโดยตรง ทำให้ DNS ไม่มีโอกาสเปลี่ยนคำตอบระหว่างทาง และ `https.get` ก็ไม่ Follow Redirect ให้เองอยู่แล้ว

```ts
const blocked = new BlockList()
blocked.addSubnet("127.0.0.0", 8)
blocked.addSubnet("10.0.0.0", 8)
blocked.addSubnet("172.16.0.0", 12)
blocked.addSubnet("192.168.0.0", 16)
blocked.addSubnet("169.254.0.0", 16)
blocked.addAddress("::1", "ipv6")
blocked.addSubnet("fc00::", 7, "ipv6")
blocked.addSubnet("fe80::", 10, "ipv6")

async function safeGet(rawUrl: string): Promise<IncomingMessage> {
  const url = new URL(rawUrl)
  if (url.protocol !== "https:") throw new Error("https only")

  const { address } = await lookup(url.hostname.replace(/^\[|\]$/g, ""))
  if (blocked.check(address, isIPv6(address) ? "ipv6" : "ipv4")) {
    throw new Error(`blocked address ${address}`)
  }

  return new Promise((resolve, reject) => {
    get(
      {
        host: address,
        port: url.port || 443,
        path: url.pathname + url.search,
        servername: url.hostname,
        headers: { host: url.host },
      },
      resolve,
    ).on("error", reject)
  })
}
```

ซึ่งต้องระบุประเภทของ IP (`ipv4` หรือ `ipv6`) ตอนเช็คทุกครั้ง เพราะถ้าไม่ระบุ `BlockList` จะเช็คแบบ IPv4 อย่างเดียว แล้วปล่อย `::1` ผ่านไป ส่วน `servername` กับ `host` คือการบอก Server ปลายทางว่าเราจะคุยกับ Domain ไหน เพราะเราเชื่อมต่อด้วย IP ตรงๆ แล้ว

นอกจาก Code แล้ว ก็ควรมีอีกชั้นที่ไม่ต้องพึ่ง Developer ว่าจะใช้ `safeClient` ครบทุกที่หรือเปล่า ก็คือ...

- **Proxy ขาออก**: ให้ Server ออก Internet ได้ผ่าน Proxy เท่านั้น แล้วให้ Proxy ปฏิเสธทุก Request ที่ไปที่ IP ภายใน
- **IMDSv2**: Metadata Service ของ AWS รุ่นใหม่ต้องขอ Token ด้วย `PUT` ก่อน ซึ่ง SSRF ส่วนใหญ่ทำได้แค่ `GET` ดังนั้น Attacker ก็จะดึง Credentials ไม่ได้
- **ให้สิทธิ์ Server น้อยที่สุด**: ต่อให้ Credentials หลุดไป ถ้า Role ของ Server อ่านได้แค่ Bucket โลโก้ ความเสียหายก็จะจำกัดอยู่แค่นั้น

---
