# My AI Engineering Path
<!-- Managed by the ai-engineering-from-scratch learning skills.
     Repo: https://github.com/rohitg00/ai-engineering-from-scratch -->

## Mission
เปลี่ยนสายอาชีพ: อยากย้ายเข้าสู่สายงาน AI engineering. สิ่งที่อยากสร้างเมื่อเรียนจบคือ เทรนโมเดลเอง. เริ่มจากพื้นฐานคณิตศาสตร์ (math).

## Placement
- Date: 2026-11-18
- Score: self-selected
- Entry point: Phase 1: Math Foundations
- Pace: as fast as possible

## Path
| Phase | Name | Status | Est. hours |
|-------|------|--------|------------|
| 0 | Setup & Tooling | Skip | 16 |
| 1 | Math Foundations | Do | 23 |
| 2 | ML Fundamentals | Do | 26 |
| 3 | Deep Learning Core | Do | 15 |
| 4 | Computer Vision | Do | 27 |
| 5 | NLP — Foundations to Advanced | Do | 30 |
| 6 | Speech & Audio | Do | 18 |
| 7 | Transformers Deep Dive | Do | 14 |
| 8 | Generative AI | Do | 14 |
| 9 | Reinforcement Learning | Do | 13 |
| 10 | LLMs from Scratch | Do | 26 |
| 11 | LLM Engineering | Do | 19 |
| 12 | Multimodal AI | Do | 65 |
| 13 | Tools & Protocols | Do | 76 |
| 14 | Agent Engineering | Do | 55 |
| 15 | Autonomous Systems | Do | 20 |
| 16 | Multi-Agent & Swarms | Do | 28 |
| 17 | Infrastructure & Production | Do | 34 |
| 18 | Ethics, Safety & Alignment | Do | 31 |
| 19 | Capstone Projects | Do | 620 |

## Progress log
| Date | Lesson | Quiz | Note |
|------|--------|------|------|
| 2026-11-19 | 01-math-foundations/01-linear-algebra-intuition | 2/3 | ลืมรวมพจน์แรกตอนทำ dot product, สลับเครื่องหมายตอนคูณ matrix, ยังไม่เห็นภาพว่า LoRA ใช้ low-rank อย่างไร |
| 2026-11-19 | 01-math-foundations/02-vectors-matrices-operations | 2/2 | warm-up บทก่อนพลาด dot product (สับสนกับมุม); บทนี้พลาดการจับคู่แถว×คอลัมน์ใน matmul, ขนาดผลคูณ (2×3)@(3×1), และ broadcasting (4,) กับ (4,1); ต้องสอนแยก transpose/determinant ก่อน quiz |
| 2026-11-19 | 01-math-foundations/03-matrix-transformations | 3/3 | warm-up ถูกทั้งสองข้อ; พลาดเครื่องหมายตอนคูณ M@[0,1], สับสน 1×2 กับ 2×1, ไม่เห็นว่า eigenvalue (3 และ 1) และ 0.707 มาจากไหน (det(A−λI)=0 และการปรับความยาวเป็น 1); คำว่า eigendecomposition ยังไม่ได้สอนก่อน quiz จึงอธิบายเสริมก่อนตอบข้อ 3 |
| 2026-11-22 | 01-math-foundations/04-calculus-for-ml | 3/3 | warm-up ถูกทั้งสองข้อ; ขอให้อธิบายกราฟ f(x)=x² และที่มาของ Hessian ให้ละเอียดขึ้น, ถามว่าทำไมไม่เดินไปก้นชามในก้าวเดียว (lr ใหญ่เกินจะเด้ง), สับสนค่า f กับ gradient; ข้อ 3 (central difference) ต้องชี้ย้อนตัวอย่างก่อนตอบ; ผู้เรียนต้องการให้เขียนผลรันโค้ดลงในข้อความและอธิบายละเอียดขึ้น |
| 2026-12-01 | 01-math-foundations/05-chain-rule-and-autodiff | 3/3 | warm-up ถูก 1/2 (ตอบ gradient ว่าเป็น loss/error); ต้องอธิบายซ้ำเรื่องความหมายของ d, ที่มาของ y=(3x+1)² และการแยก g, ช่อง .data กับ .grad, self/other/out ใน __mul__, ลำดับ topological ใน backward; เรียนผ่านหน้าเว็บโต้ตอบ (https://claude.ai/artifact/1pWDmw4WazRowBPcmeQpx1) ช่วยได้; ผู้เรียนชอบให้แทนค่าตัวเลขลงโค้ดทีละบรรทัด |

## Review queue
- 01-math-foundations/01-linear-algebra-intuition: LoRA และ low-rank (ΔW = B×A ลดพารามิเตอร์ 16M เหลือ ~131K)
