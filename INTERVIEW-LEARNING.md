# Interview Practice
<!-- Managed by the interview-prep skill. Append only: add rows, never edit them.
     Repo: https://github.com/rohitg00/ai-engineering-from-scratch -->

## Profile
| Id | Date | Role | Level | Session | Supersedes | Note |
|----|------|------|-------|---------|------------|------|
| P-0001 | 2026-12-15 | applied-ai-engineer | 2 | 3 | | internal move from Android; role trains models; one day to prepare; math-classical-ml and deep-learning cards |

## Attempts
| Id | Date | Item | Mode | Level | Grade | Hints | Gaps | Supersedes | Note |
|----|------|------|------|-------|-------|-------|------|------------|------|
| A-0001 | 2026-12-15 | math-classical-ml/reverse-mode-one-pass | question | 2 | partial | 0 | G-0001, G-0002 | | reverse ได้ gradient ทุก weight รอบเดียว; บอกว่า forward แม่นยำกว่า |
| A-0002 | 2026-12-15 | math-classical-ml/reverse-mode-one-pass#f1 | question | 2 | partial | 1 | G-0003 | | ตอบ "ไม่รู้" ก่อน; หลังคำใบ้ตอบได้ว่า t.grad เป็น 0 ถ้าเรียกผิดลำดับ x.grad ผิด แต่ยังไม่ได้พูดกฎทั่วไป |
| A-0003 | 2026-12-15 | math-classical-ml/reverse-mode-one-pass#f2 | question | 3 | working | 0 | none | | ตอบ 1,000,000 รอบ ตัวเลขถูก ยังไม่ได้อธิบายว่าเป็นหนึ่งรอบต่อ input หนึ่งตัว |
| A-0004 | 2026-12-15 | math-classical-ml/reverse-mode-one-pass#f3 | question | 3 | missed | 0 | G-0004 | | ตอบว่าไม่รู้ |
| A-0005 | 2026-12-15 | math-classical-ml/scaler-fit-before-split | question | 2 | missed | 0 | G-0005, G-0006 | | ตอบว่าให้น้ำหนัก training set เยอะไปจน overfit |
| A-0006 | 2026-12-15 | math-classical-ml/scaler-fit-before-split#f1 | question | 2 | missed | 0 | G-0007 | | ตอบว่าไม่รู้ |
| A-0007 | 2026-12-15 | math-classical-ml/scaler-fit-before-split#f2 | question | 2 | working | 1 | none | | เลือกวิธีที่ทำให้โมเดลตรงกับผล test มากที่สุด (ยังไม่พูดว่า test กลายเป็น validation ชุดที่สอง) |
| A-0008 | 2026-12-15 | math-classical-ml/scaler-fit-before-split#f3 | question | 3 | missed | 0 | G-0008 | | ตอบว่าไม่รู้ |
| A-0009 | 2026-12-15 | deep-learning/stacked-linear-layers-collapse | question | 1 | missed | 1 | G-0009 | | ตอบว่าไม่รู้ แม้หลังคำใบ้ให้แทนค่าสมการสองชั้น |

## Gaps
| Id | Date | Item | Gap | Targets | Status | Due | Supersedes |
|----|------|------|-----|---------|--------|-----|------------|
| G-0001 | 2026-12-15 | math-classical-ml/reverse-mode-one-pass | why one scalar loss with millions of inputs favours reverse, and when forward wins (few inputs, many outputs) | phases/01-math-foundations/05-chain-rule-and-autodiff | open | 2026-12-16 | |
| G-0002 | 2026-12-15 | math-classical-ml/reverse-mode-one-pass | both modes are equally exact, the difference is cost | phases/01-math-foundations/05-chain-rule-and-autodiff | open | 2026-12-16 | |
| G-0003 | 2026-12-15 | math-classical-ml/reverse-mode-one-pass#f1 | a node must receive the full gradient from every consumer before it passes gradient to its children (rule, not just one example) | phases/01-math-foundations/05-chain-rule-and-autodiff | open | 2026-12-16 | |
| G-0004 | 2026-12-15 | math-classical-ml/reverse-mode-one-pass#f3 | what a dual number is and how it carries a derivative | phases/01-math-foundations/05-chain-rule-and-autodiff | open | 2026-12-16 | |
| G-0005 | 2026-12-15 | math-classical-ml/scaler-fit-before-split | name the fault as data leakage: a scaler fit on all rows carries test statistics into training | phases/02-ml-fundamentals/09-model-evaluation | open | 2026-12-16 | |
| G-0006 | 2026-12-15 | math-classical-ml/scaler-fit-before-split | split first, fit every preprocessing step on training rows only, then apply it to validation and test | phases/02-ml-fundamentals/09-model-evaluation | open | 2026-12-16 | |
| G-0007 | 2026-12-15 | math-classical-ml/scaler-fit-before-split#f1 | the same leak inside k-fold: a transform fit on all rows before the folds leaks across every fold, so fit it inside each training fold | phases/02-ml-fundamentals/09-model-evaluation | open | 2026-12-16 | |
| G-0008 | 2026-12-15 | math-classical-ml/scaler-fit-before-split#f3 | with a time axis, split by time so the model never trains on rows after the ones it predicts | phases/02-ml-fundamentals/09-model-evaluation | open | 2026-12-16 | |
| G-0009 | 2026-12-15 | deep-learning/stacked-linear-layers-collapse | stacked linear layers compose into one linear layer, so depth without an activation adds no capacity | phases/03-deep-learning-core/04-activation-functions | open | 2026-12-16 | |
