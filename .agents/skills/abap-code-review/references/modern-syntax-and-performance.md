# Modern Syntax & Performance

## Modern Syntax
- **Inline Declarations**: Use `DATA(...)` and `FIELD-SYMBOL(...)` to declare variables at the point of use.
- **Constructor Expressions**: Use `VALUE`, `NEW`, `EXACT`, `REF`, `CONV`, `COND`, and `SWITCH` to reduce boilerplate code.
- **Table Expressions**: Use `itab[ ... ]` instead of `READ TABLE`. Always catch `CX_SY_ITAB_LINE_NOT_FOUND` or use `VALUE #( itab[ ... ] OPTIONAL )`.
- **String Templates**: Use `|...|` instead of `CONCATENATE`.

## Performance Optimization
- **Golden Rules of OpenSQL**:
  - Keep the result set small (use `WHERE` clauses effectively).
  - Minimize the amount of data transferred (select only required columns, avoid `SELECT *`).
  - Minimize the number of database accesses (use `JOIN` or `FOR ALL ENTRIES` instead of `SELECT` in a `LOOP`).
- **FOR ALL ENTRIES**: Always check if the driving table is not initial before executing a `SELECT ... FOR ALL ENTRIES`. Otherwise, it fetches the entire table.
- **Buffering**: Use SAP table buffering for configuration and customizing tables.
- **Memory Management**: Clear internal tables (`CLEAR`, `FREE`) when no longer needed in long-running background jobs to prevent memory leaks.
