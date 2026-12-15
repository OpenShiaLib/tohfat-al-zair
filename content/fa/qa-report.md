# Source QA — tohfat-al-zair (fa)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 109 |
| blocks | 11352 |
| source → extracted chars | 1,381,107 → 1,390,619 (0.0% lost) |
| print page markers | 884 |
| footnote refs / bodies | 2071 / 2069 |

## Blocking (0)

- none

## Warnings (7)

- duplicate chapter title x2: مقدمه تحفة الزائر
- 1 junk paragraph(s) ('-', 'Unknown', ...)
- 167 paragraph(s) shorter than 12 chars — check for fragments
- 28 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست آیات قرآن کریم; فهرست منابع
- 6 footnote reference(s) with no body (first: ch-006: ['3'])
- 4 orphan footnote body(ies) (first: ch-006: ['1'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
