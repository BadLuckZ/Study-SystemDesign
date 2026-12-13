---
title: 03 Web Performance Measuring Tools
tags:
  - web
  - systemdesign
  - frontend
  - web_performance_measuring_tools
  - web_performance
---

ในเรื่องก่อนหน้านี้อย่าง [[02 Web Performance Metrics|Web Performance Metrics]] เรารู้แล้วว่าความเร็วของเว็บวัดด้วย LCP, INP และ CLS ทีนี้คำถามต่อมาก็คือ ตัวเลขพวกนี้เราจะไปดูได้จากที่ไหน

ทวนสั้นๆ

- LCP (Largest Contentful Paint): ระยะเวลาในการใช้แสดง Content หลักใน Web
- INP (Interaction to Next Paint): ระยะเวลาในการตอบสนอง Action ของ User
- CLS (Cumulative Layout Shift): ค่าที่บ่งบอกว่า Content ใน Web อยู่นิ่งๆ ที่เดิมมั้ย เมื่อเวลาผ่านไป

![[web_performance_measuring_tools_overview.png]]

1. ถ้าอยากรู้ว่า **Web Production ช้าไหม** ให้ดู Field Data ซึ่งได้จาก PageSpeed Insights ส่วนบน, Search Console หรือ RUM ที่เราเก็บเอง
2. ถ้าอยากรู้ว่า **Web Production ช้าเพราะอะไร** ให้ใช้เครื่องมือฝั่ง Lab อย่าง Lighthouse และ Chrome DevTools ซึ่งบอกได้ละเอียดว่าเวลาหายไปตรงไหน
3. ถ้าอยากมั่นใจว่า **แก้แล้วตัว Web Production จะไม่กลับมาช้าอีก** ให้ใช้ Lighthouse CI ตรวจทุก Pull Request แล้วกลับไปเช็ค Field Data ซ้ำอีกรอบ

เรามาดูรายละเอียดเพิ่มเติมกัน

## 1. PageSpeed Insights

PageSpeed Insights (PSI) ไว้สำหรับดูบน Production ว่า User จริงๆ เจออะไรไป สามารถใส่ URL ก็ได้รายงานเลย ภายใน PSI จะมีข้อมูล 2 ส่วนจากแหล่งที่ต่างกัน...

![[web_performance_measuring_tools_field_data.png]]

1. **ส่วนบน** มาจาก **CrUX (Chrome User Experience Report)** ซึ่งเป็นข้อมูลที่ Chrome เก็บจาก User จริงย้อนหลัง 28 วัน แล้วสรุปด้วย p75 ส่วนนี้คือตัวเลขที่ Google ใช้ประเมินเว็บจริง ดังนั้นถ้าอยากรู้ว่าผ่าน Core Web Vitals หรือไม่ ให้ดูส่วนนี้

2. **ส่วนล่าง** มาจาก Lighthouse ที่รันแค่ 1 ครั้งจาก Server ของ Google ซึ่งมีไว้ช่วยหาสาเหตุ ไม่ได้มีไว้ตัดสิน เพราะงั้นถ้าส่วนบนผ่านแต่ส่วนล่างได้คะแนนต่ำ ก็แปลว่า User ส่วนใหญ่ยังใช้งานได้ดี แต่หน้าเว็บก็ยังมีจุดให้ปรับอยู่

แต่ CrUX ก็ไม่ได้มีข้อมูลของทุกหน้า เพราะหน้าที่จะมีข้อมูลรายหน้าได้ ต้องเป็นหน้าที่ Search Engine เข้าถึงได้ และต้องมีคนเข้ามากพอ ซึ่งสำหรับเว็บธนาคาร หน้าที่สำคัญที่สุดอย่างหน้าบัญชีหรือหน้าโอนเงินอยู่หลัง Login ทั้งหมด หน้าพวกนี้จึงไม่มีข้อมูลรายหน้าใน CrUX และถูกนับรวมแค่ในตัวเลขของทั้งเว็บ (Origin) เท่านั้น

เพราะงั้นเว็บธนาคารจึงควรเก็บ **RUM (Real User Monitoring)** เอง ด้วยการใช้ Library `web-vitals` ส่งค่ากลับมาที่ Backend ของเรา ตามตัวอย่างในเรื่อง [[02 Web Performance Metrics|Web Performance Metrics]] ซึ่งข้อดีก็คือเราจะได้ข้อมูลครบทุกหน้า และแยกดูตามรุ่นมือถือหรือตาม Feature ได้ แต่ข้อเสียก็คือเราต้องดูแลระบบเก็บข้อมูลเอง และต้องระวังไม่ให้ข้อมูลส่วนตัวของ User ติดไปกับ Metric ด้วย

> [!Question] Search Console ต่างจาก PageSpeed Insights ยังไง?
> ทั้งคู่ใช้ข้อมูลจาก CrUX เหมือนกัน แต่ PageSpeed Insights ให้เราดูได้ทีละ URL ในขณะที่ Search Console จะจัดกลุ่ม URL ที่หน้าตาคล้ายกันให้อัตโนมัติ แล้วบอกว่ากลุ่มไหนมีกี่หน้าที่ไม่ผ่าน ดังนั้น Search Console จึงเหมาะกับการหาว่าควรเริ่มแก้ที่หน้าไหนก่อน

---

## 2. Lighthouse

พอรู้แล้วว่า User มีปัญหา ขั้นต่อไปก็คือหาสาเหตุ ซึ่ง Lighthouse ทำแบบนั้นได้ผ่านการเปิดหน้าเว็บใน Environment ของเรา อาทิ staging แล้ววัดทุกอย่างตั้งแต่เริ่มโหลดจนโหลดเสร็จ

![[web_performance_measuring_tools_lab_data.png]]

1. คะแนน Lighthouse คำนวณจาก 5 Metric โดย TBT (Total Blocking Time) มีน้ำหนัก 30%, LCP กับ CLS ตัวละ 25% และ FCP กับ Speed Index (SI) ตัวละ 10% สังเกตว่าไม่มี INP อยู่ในนี้ เพราะตอนที่ Lighthouse โหลดหน้าไม่มีใครมากดปุ่มจริง Lighthouse จึงใช้ **TBT (Total Blocking Time)** แทน ซึ่งเป็นเวลารวมที่ Main Thread ถูกงานยาวๆ บล็อกไว้ระหว่างโหลดหน้า

> [!Tip] **TBT (Total Blocking Time) คืออะไร?**
> TBT (Total Blocking Time) คือ ตัวที่ Lighthouse ใช้แทน INP ครับ เพราะตอนที่ Lighthouse โหลดหน้าเว็บไม่มีใครมากดปุ่ม มันจึงวัด INP ตรงๆ ไม่ได้ เลยวัดแทนว่าระหว่างโหลดหน้า Main Thread ถูกงานยาวๆ ยึดไว้จนกดอะไรไม่ได้นานแค่ไหน
>
> **วิธีคิด:**
>
> 1. ดูช่วงตั้งแต่ FCP จนหน้าโหลดเสร็จ แล้วหา **Long Task** คืองานบน Main Thread ที่ยาวเกิน 50 ms
> 2. แต่ละงานนับเฉพาะส่วนที่เกิน 50 ms ว่าเป็นเวลาที่ "บล็อก"
> 3. เอาส่วนที่เกินของทุกงานมาบวกกัน
>
> **ตัวอย่าง:** ระหว่างโหลดหน้ามีงาน 3 ก้อนยาว 30 ms, 120 ms และ 250 ms
>
> - 30 ms ไม่เกิน 50 จึงไม่นับ
> - 120 ms นับ 70 ms
> - 250 ms นับ 200 ms
>
> ดังนั้น TBT = 70 + 200 = **270 ms**

2. ค่าเริ่มต้นของ Lighthouse จำลองมือถือที่ช้ากว่าเครื่องของเรามาก คือจำลองเน็ตที่ Round Trip นาน 150 ms และเร็วประมาณ 1.6 Mbps แล้วยังทำให้ CPU ช้าลงอีก 4 เท่า ตัวเลขที่ได้จึงแย่กว่าที่เราเห็นบน MacBook ในออฟฟิศเสมอ ซึ่งก็คือจุดประสงค์ของมัน เพราะ User ส่วนใหญ่ไม่ได้ใช้เครื่องแรงๆ แบบเรา

3. นอกจากคะแนนแล้ว Lighthouse ยังมีรายการ **Insights** ที่บอกว่าควรแก้อะไร ซึ่งในหน้าจำลองนี้ Lighthouse ชี้ว่า CSS กับ Script บล็อกการวาดหน้า, Browser เจอรูปที่เป็น LCP ช้าเกินไป และ Response ไม่ได้ตั้งค่า Cache ไว้ โดยตั้งแต่ Lighthouse 13 เป็นต้นมา Insights ชุดนี้เป็นชุดเดียวกับที่อยู่ใน Chrome DevTools แล้ว เราจึงไม่ต้องจำคำแนะนำ 2 แบบ

4. ถึงแม้โค้ดจะเหมือนเดิมทุกตัวอักษร แต่การรัน 5 รอบในโหมดมือถือก็ได้คะแนนตั้งแต่ 87 ถึง 91 โดยที่ LCP แทบไม่ขยับ ส่วนที่แกว่งจริงคือ TBT ซึ่งมีตั้งแต่ 18 ถึง 182 ms ขึ้นอยู่กับว่า CPU ของเครื่องที่รันว่างแค่ไหนในตอนนั้น ดังนั้นเราไม่ควรสรุปอะไรจากการรันครั้งเดียว แต่ควรรันหลายครั้งแล้วดู **ค่ามัธยฐาน (Median)** เสมอ

และสิ่งที่ต้องระวังที่สุดก็คือ Lighthouse จะหยุดบันทึกหลังจากหน้าโหลดเสร็จไม่นาน สมมติว่า Lighthouse หยุดที่ประมาณ 2.3 วินาที แต่ Banner โปรโมชันมาดันรูปลงตอน 2.5 วินาที ผลก็คือ Lighthouse จะรายงาน CLS เป็น 0 ทุกรอบ ทั้งที่ User จริงเจอหน้าจอเลื่อน เพราะงั้นการที่ Lighthouse ได้คะแนนดีก็ไม่ได้รับประกันว่า User จะไม่เจอปัญหา

### ใช้ Lighthouse ใน CI

ปัญหาที่เจอบ่อยในทีมใหญ่ก็คือ เราแก้จนหน้าเว็บเร็วแล้ว แต่อีก 2 เดือนต่อมามีคนเพิ่ม Library หรือรูปใหญ่ๆ เข้ามา จนหน้าเว็บกลับมาช้าเหมือนเดิมโดยไม่มีใครรู้ตัว วิธีกันก็คือให้ CI วัดให้ทุกครั้งที่มีการแก้โค้ด ด้วยเครื่องมือที่ชื่อว่า **Lighthouse CI**

![[web_performance_measuring_tools_lighthouse_ci.png]]

1. Developer เปิด Pull Request ที่แก้หน้าโอนเงิน
2. CI Build App แล้ว Start Server ขึ้นมาใน Runner
3. คำสั่ง `lhci collect` รัน Lighthouse กับ URL ที่กำหนดไว้ URL ละ 3 ครั้ง
4. คำสั่ง `lhci assert` เอาค่ามัธยฐานของทั้ง 3 ครั้งไปเทียบกับเพดานที่ทีมตั้งไว้
5. ถ้าค่าไหนเกินเพดาน คำสั่งจะจบด้วย Exit Code 1 ผลก็คือ CI Job ล้มเหลว และ PR นั้นจะ Merge ไม่ได้จนกว่าจะแก้ ซึ่งในรูปคือตัวอย่างที่ LCP ได้ 3.08 วินาที เกินเพดาน 2.5 วินาทีไป

ไฟล์ตั้งค่าที่ใช้กับหน้าจำลองหน้าตาแบบนี้

```json
{
  "ci": {
    "collect": {
      "url": ["http://localhost:8080/"],
      "numberOfRuns": 3
    },
    "assert": {
      "assertions": {
        "largest-contentful-paint": [
          "error",
          { "maxNumericValue": 2500, "aggregationMethod": "median" }
        ],
        "cumulative-layout-shift": [
          "error",
          { "maxNumericValue": 0.1, "aggregationMethod": "median" }
        ],
        "total-blocking-time": ["warn", { "maxNumericValue": 200, "aggregationMethod": "median" }]
      }
    }
  }
}
```

อย่างไรก็ตาม Lighthouse CI ก็ยังเป็น Lab Data อยู่ดี มันจึงมีข้อจำกัดเหมือน Lighthouse ทุกอย่าง และตัวเลขก็ขึ้นกับความแรงของเครื่อง CI ด้วย เพราะงั้นเราควรตั้งเพดานเผื่อไว้นิดหน่อย และใช้ `warn` แทน `error` กับ Metric ที่แกว่งง่ายอย่าง TBT

---

## 3. DevTools Performance Panel

Lighthouse ช่วยได้เฉพาะตอนโหลดหน้า แต่ถ้าปัญหาเกิดตอนที่ User กดปุ่ม เราต้องใช้ **Performance Panel ใน Chrome DevTools** ในการหาสาเหตุที่ Web ช้าแทน เพราะพอเปิด Panel นี้ขึ้นมา เราจะเห็น LCP, CLS และ INP ของหน้าที่เรากำลังใช้งานอยู่แบบ Real-time และทุกครั้งที่เรากดอะไร DevTools จะแสดงด้วยว่าการกดครั้งนั้นใช้เวลาไปกับช่วงไหน ซึ่งถ้าเราเชื่อมกับ CrUX ไว้ DevTools ก็จะเอาตัวเลขของ User จริงมาวางเทียบให้ด้วย

สมมติว่าเรากดปุ่ม "โอนเงิน" ใน DevTools โดยตั้งให้ CPU ช้าลง 4 เท่าเหมือน Lighthouse แล้วลองกดในจังหวะที่ต่างกัน

![[web_performance_measuring_tools_devtools_inp.png]]

1. ถ้า User กดตอนที่หน้าเว็บว่าง จะได้ INP 312 ms ซึ่งเกือบทั้งหมดเป็นเวลา Processing ของ `onclick` Handler (308 ms) ดังนั้นจุดที่ต้องแก้ก็คือโค้ดในปุ่มนั้นเอง
2. แต่ถ้า User กดในจังหวะที่ Analytics SDK เพิ่งเริ่มส่งข้อมูลพอดี ซึ่งงานนี้ใช้ Main Thread 200 ms การกดจะต้องรอไปก่อน 198 ms ผลก็คือ INP กลายเป็น 512 ms ซึ่งตกไปอยู่ในระดับ Poor ทั้งที่ปุ่มและโค้ดเป็นตัวเดิมทุกอย่าง (ตัวเลขรวมอาจไม่ตรงกับผลบวกเป๊ะๆ เพราะ Browser ปัดค่า INP ทีละ 8 ms)

จะเห็นว่า INP ขึ้นกับจังหวะที่ User กดด้วย ซึ่ง Lighthouse ที่แค่โหลดหน้ามองไม่เห็นเลย ดังนั้นเวลา Debug เราต้องเปิด DevTools แล้วลองกดเองหลายๆ ครั้ง และถ้าเจอว่าการกดไหนช้า ก็กด Record เพื่อเก็บ **Trace** ซึ่งจะบอกทีละมิลลิวินาทีว่าในช่วงนั้น Main Thread กำลังรัน Script ตัวไหนอยู่

แต่เราไม่สามารถนั่งกดแทน User ทุกคนได้ เพราะงั้นใน RUM เราควรเก็บรายละเอียดของ INP กลับมาด้วย ซึ่ง Library `web-vitals` มีเวอร์ชันที่บอกว่าการกดที่ช้าที่สุดเป็นปุ่มไหน และเวลาหายไปกับช่วงไหน

```ts
import { onINP } from "web-vitals/attribution"

onINP(({ value, attribution }) => {
  const body = JSON.stringify({
    name: "INP",
    value,
    target: attribution.interactionTarget,
    // ปุ่มไหนที่กดแล้วช้า
    inputDelay: attribution.inputDelay,
    // รอ Main Thread ว่างนานแค่ไหน
    processing: attribution.processingDuration,
    // Handler ของเราใช้เวลาเท่าไร
    presentation: attribution.presentationDelay,
    // วาดจอใหม่ใช้เวลาเท่าไร
    page: location.pathname,
  })
  navigator.sendBeacon("/api/vitals", body)
})
```

พอเรามีข้อมูลชุดนี้จาก User จริง เราก็จะรู้ได้ทันทีว่าควรแก้ที่ Handler ของเรา หรือควรไปแก้ Script อื่นที่ชอบยึด Main Thread ไว้

---
