# Source QA — tohfat-al-zair (fa)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 109 |
| blocks | 8316 |
| source → extracted chars | 1,195,105 → 1,195,465 (0.0% lost) |
| print page markers | 884 |
| footnote refs / bodies | 2071 / 2070 |

## Blocking (0)

- none

## Warnings (5)

- duplicate chapter title x2: مقدمه تحفة الزائر
- 178 paragraph(s) shorter than 12 chars — check for fragments
- 27 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست آیات قرآن کریم; فهرست منابع
- 1 footnote reference(s) with no body (first: ch-101: ['0'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
