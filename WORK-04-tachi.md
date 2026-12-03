# WORK-04 — โจทย์ #5: Tachi ($1,750)

> ไฟล์นี้คือจุดตั้งต้นสำหรับเอเจนต์ตัวอื่นที่เข้ามาช่วยวิเคราะห์งาน/แผน
> อ่านไฟล์นี้ก่อน แล้ววิเคราะห์ หาจุดบอด เสนอทิศทาง — วิเคราะห์อย่างเดียว ห้ามเขียนโค้ด ห้ามแก้ไฟล์อื่น
> สถานะ: ผ่าผ่านแล้ว 21:44 น. 3 ธ.ค. 2026 — ยังไม่ใช่ทิศทางหลัก (ข้อ 1 Smartest DeFi Agent ล็อกเป็นหลักอยู่, ดู WORK-01)

## 1. โจทย์

- งาน: **ETHGlobal Agentic Markets** (ออนไลน์, 3–10 ธ.ค. 2026)
- โจทย์: **Tachi — $1,750** (น้อยสุดใน 5 ข้อ; สัดส่วนรางวัลย่อยยังไม่ได้เช็ก — หน้า Prizes ของงานนี้เปิดไม่ได้ 403)
- เดดไลน์ส่งงาน: **7 ธ.ค. 2026 00:00 น. (เวลาไทย)** — ส่งอะไรก็ได้ก่อนเดดไลน์ ไม่งั้นเสียมัดจำ 0.0025 ETH (~143 บาท)

## 2. มันบอกอะไร (what the prize says)

- Tachi ทำให้ **BTC ธรรมดาเขียนโปรแกรมได้สำหรับเอเจนต์ — ไม่ต้อง bridge ไม่ต้อง wrap** — deploy บน **Bitcoin Signet** แล้วสร้าง agent-to-agent payments, agent marketplace หรือ guarded DeFi
- ใช้ทักษะ Solidity ได้เลย — deploy สัญญา EVM บน Bitcoin (Signet) ผ่าน Tachi EVM SDK + starter template (โชว์ที่ Devcon มาแล้ว: เดิน ERC-20 บน Signet)
- Tachi คือ "Bitcoin's Agentic Execution Layer" — ให้สถาบันกับเอเจนต์รัน smart contract และทำ yield บน self-custodial Bitcoin
- เทคโนโลยีหลัก: TAURUS signature scheme (self-custody แบบกระจายความไว้ใจ), SatVM modular runtime (EVM/Wasm/Script บน Bitcoin), Hash Accumulated Txn Proofs (ใบเสร็จตรวจสอบได้ทุกธุรกรรม)

## 3. มันต้องการอะไร (เกณฑ์)

- deploy บน **Bitcoin Signet** (testnet ของ Bitcoin)
- สร้างอย่างใดอย่างหนึ่ง: จ่ายเงินเอเจนต์ต่อเอเจนต์ / ตลาดเอเจนต์ / DeFi แบบมี guard
- SDK มีให้แล้ว: TypeScript `@tachibtc/tachi-sdk-ts` (TAURUS Vault Core, TAURUS Wallet Aggregator, DAEMON RPC) + Go SDK (DAEMON RPC)
- เกณฑ์ย่อย/สัดส่วนเงินรางวัล: **ยังไม่ได้เช็ก** (หน้า Prizes ของงานนี้เปิดไม่ได้ 403) — กติกาส่งงานมาตรฐานที่ใช้ทุกข้อ: repo สาธารณะ + README + วิดีโอเดโม

## 4. เราต้องทำอะไร (checklist)

- [ ] เรียนรู้สแต็กใหม่: Tachi SDK + DAEMON RPC + Signet (ขอ Signet BTC ฟรีจาก faucet)
- [ ] deploy สัญญา EVM บน Signet ผ่าน Tachi + สร้าง flow จ่ายเงินเอเจนต์ต่อเอเจนต์ (หรือตลาดเอเจนต์ / guarded DeFi)
- [ ] repo สาธารณะ + README + วิดีโอเดโม 2-4 นาที (ภาษาอังกฤษ)
- [ ] ส่งก่อน 7 ธ.ค. 00:00 น. (ไม่งั้นเสียมัดจำ)
- [ ] (ค้าง) เช็กสัดส่วนเงินรางวัล + เกณฑ์ย่อยจากหน้า Prizes ของงานนี้ — เปิดไม่ได้จากตรงนี้ ต้องเช็กผ่าน dashboard หรือเบราว์เซอร์บนเครื่อง Windows

## 5. ใช้เงินจริงไหม — ไม่ต้อง

- กติกาข้อ 5 ให้ deploy บน **Bitcoin Signet** ซึ่งเป็น testnet — ขอ Signet BTC ฟรีจาก faucet
- ไม่ต้องใช้ BTC จริง ไม่ต้องใช้เงินจริง

## 6. ของเดิมที่มีอยู่ (ลิงก์)

### เกี่ยวกับ Tachi โดยตรง
- Tachi Website: https://www.tachibtc.com/
- Tachi SDK Docs: https://docs.tachibtc.com/
- Tachi X: https://x.com/tachi_btc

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

- รางวัลข้อนี้น้อยสุด: $1,750 เทียบ $7,000
- สแต็กใหม่หมด (Bitcoin Signet + Tachi) — ไม่มีของเดิมใช้ได้เลย ไม่เหมือนข้อ 1
- ข้อดี: ใช้ Solidity ได้ (ไม่ต้องเรียนภาษาใหม่), Signet = testnet ไม่ใช้เงินจริง, เป็นเชนที่คนแข่งน้อย (Bitcoin ไม่ใช่สนาม EVM ทั่วไป)
- ข้อเสีย: สแต็กใหม่เอี่ยม — บริษัทเพิ่ง pre-seed $1M (ที่ปรึกษาวิทยาศาสตร์คือ David Chaum) — docs อาจไม่สมบูรณ์ ติดขัดแล้วหาคนช่วยยาก
- สถานะ: ตัวเลือกน่าสนใจแต่เสี่ยง — ถ้าข้อ 1 เดินแล้วเวลาพอ ค่อยพิจารณาเป็นรางวัลเสริม (ส่งงานเดียวเลือกได้สูงสุด 3 รางวัล)

## 8. งานที่ยังเปิดอยู่ (รอตัดสินใจ)

- [ ] ทิศทางหลักยังเป็นข้อ 1 — ข้อนี้เป็นตัวเลือกเสริมเท่านั้น
- [ ] สัดส่วนเงินรางวัล + เกณฑ์ย่อยของข้อนี้ยังไม่ได้เช็ก (หน้า Prizes เปิดไม่ได้ 403)
- [ ] ยังไม่ได้ลอง Tachi SDK / ยังไม่รู้ว่า docs สมบูรณ์พอให้สร้างใน 3 วันหรือเปล่า
- [ ] ยังไม่ได้ขอ Signet BTC จาก faucet

## 9. งานของเอเจนต์ที่เข้ามาอ่านไฟล์นี้

วิเคราะห์แผน/โจทย์นี้ หาจุดบอด เสนอทิศทาง — วิเคราะห์อย่างเดียว ห้ามเขียนโค้ด ห้ามแก้ไฟล์
ตอบเป็นภาษาไทย ตรงๆ ไม่ต้องอวย: (1) จุดบอดที่เจอ (2) ถ้าจะทำข้อนี้ ควรทำอะไรให้ชนะทั้งที่รางวัลน้อย (3) อะไรที่ต้องตัดสินใจก่อนเริ่มสร้าง
