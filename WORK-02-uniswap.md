# WORK-02 — โจทย์ #3: Uniswap Foundation ($5,000)

> ไฟล์นี้คือจุดตั้งต้นสำหรับเอเจนต์ตัวอื่นที่เข้ามาช่วยวิเคราะห์งาน/แผน
> อ่านไฟล์นี้ก่อน แล้ววิเคราะห์ หาจุดบอด เสนอทิศทาง — วิเคราะห์อย่างเดียว ห้ามเขียนโค้ด ห้ามแก้ไฟล์อื่น
> สถานะ: ผ่าผ่านแล้ว 21:40 น. 3 ธ.ค. 2026 — ยังไม่ใช่ทิศทางหลัก (ข้อ 1 Smartest DeFi Agent ล็อกเป็นหลักอยู่, ดู WORK-01)

## 1. โจทย์

- งาน: **ETHGlobal Agentic Markets** (ออนไลน์, 3–10 ธ.ค. 2026)
- โจทย์: **Uniswap Foundation — $5,000** — สัดส่วนยืนยันจาก #partner-uniswap-foundation ใน Discord 4 ธ.ค. 00:14 น.: สาย From Scratch $3,000 (ที่ 1: 1,500 / ที่ 2: 1,000 / ที่ 3: 500) และสาย Continuity $2,000 (ที่ 1 และ 2 ทีมละ 1,000)
- ชื่อรางวัล (ตามโครงสร้างรางวัล Uniswap ที่ใช้ทุกงาน): Best Uniswap API Integration
- เดดไลน์ส่งงาน: **7 ธ.ค. 2026 00:00 น. (เวลาไทย)** — ส่งอะไรก็ได้ก่อนเดดไลน์ ไม่งั้นเสียมัดจำ 0.0025 ETH (~143 บาท)

## 2. มันบอกอะไร (what the prize says)

- ให้เอเจนต์แลก/จ่ายเงิน onchain ได้จริงด้วย **Uniswap API** — swap กับ settle value แบบโปร่งใส ตรวจสอบได้
- เอเจนต์ที่เทรด ประสานงานกับเอเจนต์อื่น หรือคิดวิธีใหม่ๆ ที่ยังไม่มีใครคิด
- ต้องมี **FEEDBACK.md ใน repo root — บังคับ ไม่มีคือหมดสิทธิ์รางวัล** เล่าประสบการณ์ใช้ Uniswap API กับ Developer Platform ตรงๆ: อะไรเวิร์ก อะไรพัง บั๊กตรงไหน docs ขาดอะไร

## 3. มันต้องการอะไร (เกณฑ์)

- repo สาธารณะ + โค้ด open source
- **FEEDBACK.md** + กรอก **Uniswap Developer Feedback Form** (https://developers.uniswap.org/hackathon-feedback) แนบลิงก์ FEEDBACK.md ไปด้วย
- README ชี้ชัดว่า integration อยู่ตรงไหน (contract/บรรทัดโค้ด) เพื่อให้กรรมการตรวจสอบได้ — ไม่มีคือโดน audit ก่อนตัดสิน
- integration ต้อง**จริง**: ใช้ Uniswap API ด้วย API key จาก Developer Platform เพื่อ swap/routing/จ่ายเงิน/สภาพคล่อง หรือประสานงานระหว่างเอเจนต์ — ไม่ใช่แค่แปะโลโก้

## 4. เราต้องทำอะไร (checklist)

- [x] สมัคร Uniswap Developer Platform เอา API key — เสร็จ 21:59 น. 3 ธ.ค. (บัญชีชื่อ sydear, อีเมล sydear@outlook.co.th; คีย์ "ETHGlobal Agentic Markets" 6 RPS + "Default key"; **ค่าคีย์ไม่เคยคัดลอกไว้ — เจ้าของต้องคัดจาก dashboard ใส่โปรเจกต์เอง**)
- [ ] สร้างเอเจนต์ที่เรียก Uniswap API แลกจริงบน testnet (swap จริง + ใบเสร็จ tx)
- [ ] เขียน FEEDBACK.md (เล่าตรงๆ ว่า API ใช้แล้วเจออะไร) + กรอกฟอร์ม feedback (ต้องใช้ชื่อ อีเมล Telegram ของเจ้าของ)
- [ ] README ชี้โค้ด integration + repo สาธารณะ + วิดีโอเดโม 2-4 นาที (ภาษาอังกฤษ)
- [ ] ส่งก่อน 7 ธ.ค. 00:00 น. (เวลาไทย; = 6 ธ.ค. 17:00 UTC — ยืนยันจากหลายแหล่งแล้ว) ไม่งั้นเสียมัดจำ

## 5. ใช้เงินจริงไหม — ไม่ต้อง

- กติกาข้อ 3 **ไม่ได้บังคับ mainnet** — ขอแค่ swap จริงบนเชน (ไม่ใช่ mock) ซึ่ง testnet ก็นับ
- Uniswap API รองรับ testnet 3 เครือข่ายตรงๆ ผ่าน API เดียวกับ mainnet: **Ethereum Sepolia (11155111), Base Sepolia (84532), Unichain Sepolia (1301)**
- API key ฟรี (ค่าเริ่มต้น 6 requests/วินาทีต่อคีย์), testnet ETH ขอฟรีจาก faucet (มี faucet ของ ETHGlobal อยู่แล้ว วันละ 0.1 testnet ETH)
- ถ้าเลือก mainnet เองถึงจะใช้เงินจริง (ค่า gas + ยอด swap) — แต่ไม่จำเป็นสำหรับรางวัลนี้

## 6. ของเดิมที่มีอยู่ (ลิงก์)

### เกี่ยวกับ Uniswap โดยตรง
- Uniswap API — Supported Chains & Tokens: https://developers.uniswap.org/docs/trading/swapping-api/supported-chains
- Uniswap Developer Feedback Form: https://developers.uniswap.org/hackathon-feedback
- Uniswap docs (llms-full): https://developers.uniswap.org/llms-full.txt

### BillScope — ตัวอ่านบิล (สร้างเสร็จแล้ว, ส่ง SLAY HACKS แล้ว 1 ธ.ค.)
- Repo: https://github.com/Techfrontiers/billscope
- Demo สด: https://billscope.sydear.space/
- Devpost: https://devpost.com/software/billscope
- ทำอะไร: รูปบิลเข้า → AI ดึงยอด + วันครบกำหนด ผ่าน gateway ของเราเอง

### BillSettle — ETHGlobal repo (แผนครบแล้ว, ยังไม่มีโค้ดลงมือทำ)
- Repo: https://github.com/Techfrontiers/billsettle-ethglobal
- แผนหลัก: `DAY1-PLAN-v2.md` (Agent Loop + Policy Engine + Signing Service แยกกระบวนการ, วงเงิน 3,000 บาท/วัน, 2,000 บาท/บิล)
- แผนลงมือทำ: `IMPLEMENTATION-PLAN-DAY1.md` (+ §7 ข้อกำหนด 5 ข้อ: atomic store, idempotency ครบวงจร, risk score สูตรคงที่, อนุมัติผ่าน Telegram, VERIFIED ด้วย receipt จริงเท่านั้น; เทสต์ 21 ข้อ)

### BillSettle — NEAR (ส่งแล้ว 13 พ.ย. 2026)
- Repo: https://github.com/Techfrontiers/billsettle
- Demo: https://techfrontiers.github.io/billsettle/
- ทำอะไร: ร้านสร้างบิล, ลูกค้าจ่ายด้วย stablecoin จำลอง (BSDD) บน NEAR testnet, ใบเสร็จพร้อม tx hash

### BillSettle — Concordium (ลงทะเบียนแล้ว Agent #1185, ยังไม่ส่ง)
- Repo: https://github.com/Techfrontiers/billsettle-concordium
- Demo: https://techfrontiers.github.io/billsettle-concordium/
- ทำอะไร: เว็บแอป native Concordium, Agent ID `ccd:4221332d34e1694168c2a0c0b3fd0f27/cis-2:JyP9WvdiYC2ADhyQTirr5`

### Hedera testnet — พร้อมใช้แล้ว (ใช้กับข้อ 1, เก็บไว้เป็นทางเลือก)
- Account: `0.0.11628718` (EVM `0x751c6fcad7989312ae63a233cb49ce818a710d7e`)
- Balance: 1,000 test HBAR (ยืนยันแล้ว ยังไม่เคยใช้)
- Private key อยู่บนเครื่อง Windows ของเจ้าของเท่านั้น — **ห้ามขอให้วางค่า key ในแชท ห้ามบันทึกค่า key ไว้ที่ไหน**

### Gateway ของเราเอง
- https://api.sydear.space — โมเดล `sydear-photon` (MiniMax M3.1 Flash)
- ใช้เรียก LLM สำหรับอ่านบิล/เขียนคำอธิบาย — ห้ามให้ LLM ตัดสินเรื่องเงิน

### อ้างอิง: เวิร์กช็อป Hedera x Claude Code (ข้อ 1)
- วิดีโอ ETHOnline 2026 (29 นาที): https://www.youtube.com/watch?v=-nkd3aorELM
- เวอร์ชัน Mumbai 2026 (22 นาที): https://streameth.org/watch/yt-ZL3n_m8VWus

## 7. เทียบกับข้อ 1 (Smartest DeFi Agent)

- ข้อ 3 ต้องเริ่มของใหม่หมด: API key + สต็ก Uniswap (ไม่มีของเดิมเลย)
- ข้อ 1 ใช้ของที่เตรียมไว้แล้วได้เลย (Hedera testnet พร้อม, แผน BillSettle พร้อม, gateway พร้อม)
- รางวัลข้อนี้น้อยกว่า: $5,000 เทียบ $7,000
- สถานะ: side quest — ถ้าข้อ 1 เดินแล้วเวลาพอ ค่อยเอาข้อนี้เป็นรางวัลที่ 2 (หนึ่งงานส่งได้หลายรางวัล เลือกได้สูงสุด 3 รางวัลตอนส่ง)

## 8. งานที่ยังเปิดอยู่ (รอตัดสินใจ)

- [ ] ทิศทางหลักยังเป็นข้อ 1 — ข้อนี้เป็นตัวเลือกที่ 2 เท่านั้น
- [x] Uniswap Developer Platform + API key — เสร็จแล้ว (21:59 น. 3 ธ.ค.)
- [x] เหรียญ testnet บนกระเป๋า MENA (`0xE9cc9055b1137f25722c1D321fBB58033Fb1f098`) — ครบทั้ง 3 เครือข่ายแล้ว (00:30 น. 4 ธ.ค.): **Sepolia 0.30 ETH** (0.35 หลังฟาร์ม ลบ 0.05 ที่บริดจ์ออก — tx ฝากยืนยันบน Etherscan), **Base Sepolia 0.1007 ETH**, **Unichain Sepolia 0.05 ETH** ✓ (ยืนยันบนเชนผ่าน RPC ทางการ 00:30 น.) — ฟาร์มเพิ่ม 00:21–00:25 น. สำเร็จ (ETHGlobal faucet Sepolia +0.1, PoW faucet +0.1, ETHGlobal faucet Base Sepolia +0.1); faucet Unichain ของ ETHGlobal กด Claim 3 ครั้ง (00:04, 00:06, 00:17–00:18 น.) error ฝั่งเว็บทุกครั้ง — แก้ด้วยบริดจ์แทน
- [x] บริดจ์ 0.05 Sepolia ETH → Unichain Sepolia — **สำเร็จ 00:28–00:29 น.** ผ่าน Superbridge Testnets (testnets.superbridge.app; app.unichain.org เปิดไม่ได้ DNS หาไม่พบ) — ฝาก tx `0x51d541da817d74b7eabcbc77ee0b6b068c1eb55cade5e1dac722ebbcbe1e828a` (Sepolia, Success บล็อก 12264365), relay tx `0xd777d50b357fb6e49d0f47b818f0545e8c49eac83449f22952e427c32884238c` (Unichain Sepolia, Success บล็อก 69466518) — MetaMask บนคอมไม่เด้งหน้าต่างเอง ต้องให้เจ้าของกดไอคอน MetaMask อนุมัติเชื่อมต่อ + ยืนยันธุรกรรมเองทั้ง 2 รอบ
- [ ] ยังไม่รู้ว่า testnet pool มีสภาพคล่องพอให้ swap เดโมหรือเปล่า (ต้องเช็กตอนเริ่มสร้าง)
- [x] สัดส่วนเงินรางวัลยืนยันแล้วจาก Discord 4 ธ.ค. 00:14 น.: From Scratch $3,000 (1,500/1,000/500), Continuity $2,000 (1,000×2)
- [x] เวลาเริ่ม hacking **ยืนยันแล้ว 00:05 น. 4 ธ.ค.** — แดชบอร์ด ETHGlobal แสดงเวลา Asia/Bangkok ("All times are shown in your local time: Asia/Bangkok"): เริ่มแฮ็ก **ศุกร์ 4 ธ.ค. 00:00 น. เวลากรุงเทพฯ** (ไม่ใช่เที่ยงคืน UTC; = 17:00 UTC 3 ธ.ค.) ส่งโปรเจกต์ **จันทร์ 7 ธ.ค. 00:00 น. เวลากรุงเทพฯ** (= 17:00 UTC 6 ธ.ค.)

## 9. เรื่องกระเป๋า (อัปเดต 3–4 ธ.ค.)

- กระเป๋า SD 2 (`0xcdd5…D102`, บัญชี import) **หายถาวร** — เจ้าของกด Reset wallet บน MetaMask มือถือ 23:18 น. 3 ธ.ค. แล้วไม่มี private key สำรอง; เงินในนั้น ~$2
- MENA คือกระเป๋าหลักสำหรับงานนี้แล้ว (Primary + Verified บนโปรไฟล์ ETHGlobal 23:46 น.)
- ETHGlobal ตอบเมล 00:00 น. 4 ธ.ค. (Pascal): **เงินคืน stake + เงินรางวัลส่งไปที่ Primary wallet** — เงินคืน 0.0025 ETH จะเข้า MENA ไม่ต้องทำอะไรเพิ่มแล้ว

## 9. งานของเอเจนต์ที่เข้ามาอ่านไฟล์นี้

วิเคราะห์แผน/โจทย์นี้ หาจุดบอด เสนอทิศทาง — วิเคราะห์อย่างเดียว ห้ามเขียนโค้ด ห้ามแก้ไฟล์
ตอบเป็นภาษาไทย ตรงๆ ไม่ต้องอวย: (1) จุดบอดที่เจอ (2) ถ้าจะทำข้อนี้ ควรทำอะไรให้ชนะ (3) อะไรที่ต้องตัดสินใจก่อนเริ่มสร้าง
