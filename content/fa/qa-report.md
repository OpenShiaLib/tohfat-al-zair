# Source QA — tohfat-al-zair (fa)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 109 |
| blocks | 10809 |
| source → extracted chars | 1,381,107 → 1,390,619 (0.0% lost) |
| print page markers | 884 |
| footnote refs / bodies | 2071 / 2065 |

## Blocking (0)

- none

## Warnings (5)

- duplicate chapter title x2: مقدمه تحفة الزائر
- 167 paragraph(s) shorter than 12 chars — check for fragments
- 28 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست آیات قرآن کریم; فهرست منابع
- 6 footnote reference(s) with no body (first: ch-006: ['3'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
