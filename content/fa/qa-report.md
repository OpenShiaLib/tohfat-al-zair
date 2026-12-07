# Source QA — tohfat-al-zair (fa)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 90 |
| blocks | 11887 |
| source → extracted chars | 1,390,655 → 1,390,758 (-0.007% lost) |
| print page markers | 879 |
| footnote refs / bodies | 2071 / 2070 |

## Blocking (0)

- none

## Warnings (5)

- duplicate chapter title x2: مقدمه تحفة الزائر
- 221 paragraph(s) shorter than 12 chars — check for fragments
- 13 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست آیات قرآن کریم; فهرست منابع
- 1 footnote reference(s) with no body (first: ch-088: ['0'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
