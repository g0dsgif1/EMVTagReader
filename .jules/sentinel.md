## 2025-05-17 - [CRITICAL] SQL Injection and Logic Bugs in DbHelperAlpha

**Vulnerability:** SQL Injection via raw string concatenation in `InsertUserInfo` and `InsertTAGInfo`.
**Learning:** The database utility was not only insecure but also completely non-functional due to incorrect table names, missing commas in `CREATE TABLE`, and incorrect database object usage for tag info. This shows a complete lack of basic SQL and logic verification.
**Prevention:** Always use `ContentValues` and `SQLiteDatabase.insert()` instead of raw `execSQL()` with concatenated strings for database operations. Always verify SQL syntax and table name consistency during development.
