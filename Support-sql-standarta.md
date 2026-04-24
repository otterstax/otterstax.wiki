# SQL standards feature matrix
 
Coverage: **SQL-92 → SQL:2023** core features, tracked across **PostgreSQL 17**, **MySQL 8**, **MariaDB 11**, **ClickHouse 24**, **otterbrix**, and **Otterstax**.
 
## Legend
 
| Symbol | Meaning |
|---|---|
| ✅ | full support |
| 🟡 | partial / non-standard syntax |
| ❌ | missing |
| ❔ | unverified |
 
## Sections
 
1. Foundation (SQL-92 · SQL:1999)
2. Analytical (SQL:2003 · SQL:2008)
3. Temporal (SQL:2011)
4. JSON & row pattern matching (SQL:2016)
5. Arrays & graphs (SQL:2019 · SQL:2023)
6. Federation (SQL/MED, part 9)
---
 
## 1. Foundation (SQL-92 · SQL:1999)
 
| Feature | PG 17 | MySQL 8 | MariaDB 11 | CH 24 | otterbrix | Otterstax |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **1.1 Standard JOIN syntax** | | | | | | |
| INNER JOIN / CROSS JOIN | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| LEFT OUTER JOIN | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| RIGHT OUTER JOIN | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| FULL OUTER JOIN | ✅ | ❌ | ❌ | ✅ | ❔ | ❔ |
| NATURAL JOIN | ✅ | ✅ | ✅ | ❌ | ❔ | ❔ |
| JOIN USING (col) | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| Chained / nested joins | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| **1.2 CHECK constraints** | | | | | | |
| Column-level CHECK | ✅ | ✅ | ✅ | 🟡 | ❔ | ❔ |
| Table-level named CHECK | ✅ | ✅ | ✅ | 🟡 | ❔ | ❔ |
| NOT VALID / deferred add | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| CREATE ASSERTION | ❌ | ❌ | ❌ | ❌ | ❔ | ❔ |
| **1.3 FOREIGN KEY** | | | | | | |
| REFERENCES (basic) | ✅ | ✅ | ✅ | ❌ | ❔ | ❔ |
| ON DELETE CASCADE | ✅ | ✅ | ✅ | ❌ | ❔ | ❔ |
| ON DELETE SET NULL | ✅ | ✅ | ✅ | ❌ | ❔ | ❔ |
| ON DELETE SET DEFAULT | ✅ | 🟡 | 🟡 | ❌ | ❔ | ❔ |
| ON DELETE RESTRICT / NO ACTION | ✅ | ✅ | ✅ | ❌ | ❔ | ❔ |
| ON UPDATE actions | ✅ | ✅ | ✅ | ❌ | ❔ | ❔ |
| MATCH FULL | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| MATCH PARTIAL | ❌ | ❌ | ❌ | ❌ | ❔ | ❔ |
| DEFERRABLE INITIALLY DEFERRED | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| **1.4 Set operations** | | | | | | |
| INTERSECT | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| INTERSECT ALL | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| EXCEPT | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| EXCEPT ALL | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| Set-op precedence (INTERSECT binds tighter) | ✅ | ✅ | ✅ | 🟡 | ❔ | ❔ |
| **1.5 INFORMATION_SCHEMA** | | | | | | |
| TABLES / COLUMNS / VIEWS | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| TABLE_CONSTRAINTS + KEY_COLUMN_USAGE | ✅ | ✅ | ✅ | 🟡 | ❔ | ❔ |
| REFERENTIAL_CONSTRAINTS | ✅ | ✅ | ✅ | ❌ | ❔ | ❔ |
| CHECK_CONSTRAINTS | ✅ | ✅ | ✅ | 🟡 | ❔ | ❔ |
| ROUTINES / PARAMETERS | ✅ | ✅ | ✅ | ❌ | ❔ | ❔ |
| SCHEMATA / DOMAINS | ✅ | 🟡 | 🟡 | 🟡 | ❔ | ❔ |
| **1.6 Recursive CTE** | | | | | | |
| WITH RECURSIVE (basic) | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| Multiple CTEs in one WITH | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| SEARCH BREADTH / DEPTH FIRST | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| CYCLE … SET … USING | ✅ | ❌ | ✅ | ❌ | ❔ | ❔ |
| Mutual recursion | ✅ | ❌ | ❌ | 🟡 | ❔ | ❔ |
| **1.7 Triggers** | | | | | | |
| BEFORE ROW | ✅ | ✅ | ✅ | ❌ | ❔ | ❔ |
| AFTER ROW | ✅ | ✅ | ✅ | ❌ | ❔ | ❔ |
| BEFORE / AFTER STATEMENT | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| INSTEAD OF (on views) | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| WHEN (…) guard | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| Transition tables (OLD / NEW TABLE) | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| Multiple triggers per event | ✅ | ✅ | ✅ | ❌ | ❔ | ❔ |
| **1.8 User-defined types** | | | | | | |
| CREATE DOMAIN | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| Composite (ROW) type | ✅ | ❌ | ❌ | 🟡 | ❔ | ❔ |
| ENUM as reusable type | ✅ | 🟡 | 🟡 | 🟡 | ❔ | ❔ |
| Distinct (named) type | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| **1.9 Procedures / functions (PSM)** | | | | | | |
| CREATE FUNCTION (LANGUAGE SQL) | ✅ | ✅ | ✅ | 🟡 | ❔ | ❔ |
| CREATE PROCEDURE | ✅ | ✅ | ✅ | ❌ | ❔ | ❔ |
| Transaction control in procedure | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| IN / OUT / INOUT params | ✅ | ✅ | ✅ | ❌ | ❔ | ❔ |
| External procedural language | ✅ | ❌ | ❌ | 🟡 | ❔ | ❔ |
| RETURNS TABLE / set-returning | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
 
---
 
## 2. Analytical (SQL:2003 · SQL:2008)
 
| Feature | PG 17 | MySQL 8 | MariaDB 11 | CH 24 | otterbrix | Otterstax |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **2.1 Window functions** | | | | | | |
| OVER (PARTITION BY … ORDER BY …) | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| ROWS frame | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| RANGE frame with numeric offset | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| GROUPS frame | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| EXCLUDE CURRENT ROW / TIES / GROUP | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| Named WINDOW clause | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| FILTER (WHERE …) on aggregate | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| LEAD / LAG | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| FIRST_VALUE / LAST_VALUE / NTH_VALUE | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| RANK / DENSE_RANK / ROW_NUMBER / NTILE | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| PERCENT_RANK / CUME_DIST | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| **2.2 GROUPING SETS** | | | | | | |
| GROUPING SETS ((…), (…)) | ✅ | ❌ | ❌ | ✅ | ❔ | ❔ |
| GROUPING(col) function | ✅ | 🟡 | 🟡 | 🟡 | ❔ | ❔ |
| GROUPING_ID(a, b, c) | ❌ | ❌ | ❌ | ❌ | ❔ | ❔ |
| **2.3 ROLLUP / CUBE** | | | | | | |
| ROLLUP (a, b) standard syntax | ✅ | 🟡 | 🟡 | ✅ | ❔ | ❔ |
| CUBE (a, b) | ✅ | ❌ | ❌ | ✅ | ❔ | ❔ |
| Composite / nested grouping | ✅ | ❌ | ❌ | 🟡 | ❔ | ❔ |
| **2.4 MERGE** | | | | | | |
| WHEN MATCHED THEN UPDATE | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| WHEN MATCHED THEN DELETE | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| WHEN NOT MATCHED THEN INSERT | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| WHEN NOT MATCHED BY SOURCE | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| Multiple conditional WHEN clauses | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| RETURNING from MERGE | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| **2.5 LATERAL** | | | | | | |
| Correlated LATERAL (SELECT …) | ✅ | ✅ | ❌ | ❌ | ❔ | ❔ |
| CROSS JOIN LATERAL | ✅ | ✅ | ❌ | ❌ | ❔ | ❔ |
| LEFT JOIN LATERAL … ON TRUE | ✅ | ✅ | ❌ | ❌ | ❔ | ❔ |
| LATERAL with set-returning function | ✅ | 🟡 | ❌ | 🟡 | ❔ | ❔ |
| **2.6 FETCH / OFFSET** | | | | | | |
| OFFSET n ROWS | ✅ | ❌ | ❌ | 🟡 | ❔ | ❔ |
| FETCH FIRST n ROWS ONLY | ✅ | ❌ | ❌ | 🟡 | ❔ | ❔ |
| FETCH FIRST n ROWS WITH TIES | ✅ | ❌ | ❌ | 🟡 | ❔ | ❔ |
| FETCH FIRST n PERCENT | ❌ | ❌ | ❌ | ❌ | ❔ | ❔ |
| LIMIT (non-standard) | ✅ | ✅ | ✅ | ✅ | ❔ | ❔ |
| **2.7 SEQUENCE / IDENTITY** | | | | | | |
| CREATE SEQUENCE | ✅ | ❌ | ✅ | ❌ | ❔ | ❔ |
| NEXT VALUE FOR seq (standard keyword) | 🟡 | ❌ | ✅ | ❌ | ❔ | ❔ |
| GENERATED ALWAYS AS IDENTITY | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| GENERATED BY DEFAULT AS IDENTITY | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| CURRVAL / lastval equivalent | ✅ | 🟡 | 🟡 | ❌ | ❔ | ❔ |
| AUTO_INCREMENT (non-standard) | ❌ | ✅ | ✅ | ❌ | ❔ | ❔ |
| **2.8 WITHIN GROUP / ordered aggregates** | | | | | | |
| PERCENTILE_CONT WITHIN GROUP | ✅ | ❌ | 🟡 | 🟡 | ❔ | ❔ |
| PERCENTILE_DISC WITHIN GROUP | ✅ | ❌ | 🟡 | 🟡 | ❔ | ❔ |
| MODE() WITHIN GROUP | ✅ | ❌ | ❌ | 🟡 | ❔ | ❔ |
| Ordered string aggregation (LISTAGG) | 🟡 | 🟡 | 🟡 | 🟡 | ❔ | ❔ |
 
---
 
## 3. Temporal (SQL:2011)
 
| Feature | PG 17 | MySQL 8 | MariaDB 11 | CH 24 | otterbrix | Otterstax |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **3.1 System-versioned tables** | | | | | | |
| WITH SYSTEM VERSIONING table option | ❌ | ❌ | ✅ | ❌ | ❔ | ❔ |
| Automatic history storage | ❌ | ❌ | ✅ | ❌ | ❔ | ❔ |
| System time columns (ROW START / ROW END) | ❌ | ❌ | ✅ | ❌ | ❔ | ❔ |
| PERIOD FOR SYSTEM_TIME | ❌ | ❌ | ✅ | ❌ | ❔ | ❔ |
| **3.2 Application-time periods** | | | | | | |
| PERIOD FOR \<name\> (start, end) | ❌ | ❌ | ✅ | ❌ | ❔ | ❔ |
| App-time PRIMARY KEY WITHOUT OVERLAPS | ❌ | ❌ | 🟡 | ❌ | ❔ | ❔ |
| App-time FOREIGN KEY PERIOD | ❌ | ❌ | ❌ | ❌ | ❔ | ❔ |
| OVERLAPS predicate | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| **3.3 Temporal queries** | | | | | | |
| FOR SYSTEM_TIME AS OF | ❌ | ❌ | ✅ | ❌ | ❔ | ❔ |
| FOR SYSTEM_TIME FROM … TO | ❌ | ❌ | ✅ | ❌ | ❔ | ❔ |
| FOR SYSTEM_TIME BETWEEN … AND | ❌ | ❌ | ✅ | ❌ | ❔ | ❔ |
| FOR SYSTEM_TIME ALL | ❌ | ❌ | ✅ | ❌ | ❔ | ❔ |
| FOR PERIOD OF \<app_period\> AS OF | ❌ | ❌ | ✅ | ❌ | ❔ | ❔ |
| **3.4 Temporal modifications** | | | | | | |
| FOR PORTION OF \<period\> UPDATE | ❌ | ❌ | ✅ | ❌ | ❔ | ❔ |
| FOR PORTION OF \<period\> DELETE | ❌ | ❌ | ✅ | ❌ | ❔ | ❔ |
| Automatic history row on DML | ❌ | ❌ | ✅ | ❌ | ❔ | ❔ |
 
---
 
## 4. JSON & row pattern matching (SQL:2016)
 
| Feature | PG 17 | MySQL 8 | MariaDB 11 | CH 24 | otterbrix | Otterstax |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **4.1 Native JSON type** | | | | | | |
| JSON column type | ✅ | ✅ | 🟡 | ✅ | ❔ | ❔ |
| Binary storage (JSONB-like) | ✅ | ✅ | ❌ | 🟡 | ❔ | ❔ |
| Validation at insert | ✅ | ✅ | 🟡 | 🟡 | ❔ | ❔ |
| JSON comparison operators | ✅ | 🟡 | 🟡 | 🟡 | ❔ | ❔ |
| Indexing (GIN / functional) | ✅ | 🟡 | 🟡 | 🟡 | ❔ | ❔ |
| **4.2 SQL/JSON path expressions** | | | | | | |
| JSON_QUERY | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| JSON_VALUE | ✅ | ✅ | ✅ | 🟡 | ❔ | ❔ |
| JSON_EXISTS | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| lax vs strict path modes | ✅ | 🟡 | 🟡 | ❌ | ❔ | ❔ |
| Path filter expressions (`? @ vars`) | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| **4.3 JSON_TABLE** | | | | | | |
| Basic JSON_TABLE | ✅ | ✅ | ❌ | ❌ | ❔ | ❔ |
| NESTED PATH | ✅ | ✅ | ❌ | ❌ | ❔ | ❔ |
| FOR ORDINALITY | ✅ | ✅ | ❌ | ❌ | ❔ | ❔ |
| ON EMPTY / ON ERROR clauses | ✅ | ✅ | ❌ | ❌ | ❔ | ❔ |
| **4.4 JSON_OBJECT / JSON_ARRAY** | | | | | | |
| JSON_OBJECT(key : value, …) standard | ✅ | 🟡 | 🟡 | 🟡 | ❔ | ❔ |
| JSON_ARRAY(…) | ✅ | ✅ | ✅ | 🟡 | ❔ | ❔ |
| JSON_OBJECTAGG (aggregate) | ✅ | ✅ | ✅ | 🟡 | ❔ | ❔ |
| JSON_ARRAYAGG (aggregate) | ✅ | ✅ | ✅ | 🟡 | ❔ | ❔ |
| **4.5 MATCH_RECOGNIZE** | | | | | | |
| PATTERN / MEASURES clause | ❌ | ❌ | ❌ | ❌ | ❔ | ❔ |
| ONE / ALL ROWS PER MATCH | ❌ | ❌ | ❌ | ❌ | ❔ | ❔ |
| AFTER MATCH SKIP | ❌ | ❌ | ❌ | ❌ | ❔ | ❔ |
| **4.6 Polymorphic table functions** | | | | | | |
| CREATE POLYMORPHIC TABLE FUNCTION | 🟡 | ❌ | ❌ | ❌ | ❔ | ❔ |
| PASS_THROUGH columns | ❌ | ❌ | ❌ | ❌ | ❔ | ❔ |
 
---
 
## 5. Arrays & graphs (SQL:2019 · SQL:2023)
 
| Feature | PG 17 | MySQL 8 | MariaDB 11 | CH 24 | otterbrix | Otterstax |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **5.1 Array / collection types** | | | | | | |
| Array type (one-dimensional) | ✅ | ❌ | ❌ | ✅ | ❔ | ❔ |
| Nested arrays (array of arrays) | 🟡 | ❌ | ❌ | ✅ | ❔ | ❔ |
| MULTISET (SQL:1999) | ❌ | ❌ | ❌ | ❌ | ❔ | ❔ |
| ARRAY literal constructor | ✅ | ❌ | ❌ | ✅ | ❔ | ❔ |
| **5.2 Array operations** | | | | | | |
| UNNEST | ✅ | ❌ | ❌ | 🟡 | ❔ | ❔ |
| UNNEST WITH ORDINALITY | ✅ | ❌ | ❌ | 🟡 | ❔ | ❔ |
| Array element access (arr[i]) | ✅ | ❌ | ❌ | ✅ | ❔ | ❔ |
| Array slicing / cardinality | ✅ | ❌ | ❌ | ✅ | ❔ | ❔ |
| ARRAY_AGG | ✅ | ❌ | ❌ | 🟡 | ❔ | ❔ |
| **5.3 Multi-dimensional arrays (SQL/MDA, SQL:2019)** | | | | | | |
| MDA declaration | 🟡 | ❌ | ❌ | 🟡 | ❔ | ❔ |
| MDA subscripting | 🟡 | ❌ | ❌ | 🟡 | ❔ | ❔ |
| MDA aggregation | 🟡 | ❌ | ❌ | 🟡 | ❔ | ❔ |
| **5.4 Property graphs (SQL/PGQ, SQL:2023)** | | | | | | |
| CREATE PROPERTY GRAPH | ❌ | ❌ | ❌ | ❌ | ❔ | ❔ |
| GRAPH_TABLE query | ❌ | ❌ | ❌ | ❌ | ❔ | ❔ |
| MATCH … WHERE pattern | ❌ | ❌ | ❌ | ❌ | ❔ | ❔ |
| Path patterns (vertex-edge-vertex) | ❌ | ❌ | ❌ | ❌ | ❔ | ❔ |
| Shortest path | ❌ | ❌ | ❌ | ❌ | ❔ | ❔ |
| Label expressions | ❌ | ❌ | ❌ | ❌ | ❔ | ❔ |
 
---
 
## 6. Federation (SQL/MED, part 9)
 
| Feature | PG 17 | MySQL 8 | MariaDB 11 | CH 24 | otterbrix | Otterstax |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **6.1 SQL/MED core** | | | | | | |
| CREATE FOREIGN DATA WRAPPER | ✅ | ❌ | 🟡 | ❌ | ❔ | ❔ |
| CREATE SERVER | ✅ | 🟡 | 🟡 | 🟡 | ❔ | ❔ |
| CREATE USER MAPPING | ✅ | 🟡 | ❌ | ❌ | ❔ | ❔ |
| CREATE FOREIGN TABLE | ✅ | ❌ | 🟡 | 🟡 | ❔ | ❔ |
| IMPORT FOREIGN SCHEMA | ✅ | ❌ | ❌ | 🟡 | ❔ | ❔ |
| **6.2 Query capabilities** | | | | | | |
| Cross-engine SELECT | ✅ | 🟡 | 🟡 | ✅ | ❔ | ❔ |
| Cross-engine JOIN | ✅ | 🟡 | 🟡 | ✅ | ❔ | ❔ |
| Cross-engine INSERT / UPDATE / DELETE | ✅ | 🟡 | 🟡 | 🟡 | ❔ | ❔ |
| Cross-engine two-phase commit | 🟡 | ❌ | ❌ | ❌ | ❔ | ❔ |
| **6.3 Optimization** | | | | | | |
| Predicate pushdown | ✅ | 🟡 | 🟡 | 🟡 | ❔ | ❔ |
| Projection pushdown | ✅ | 🟡 | 🟡 | 🟡 | ❔ | ❔ |
| Aggregate pushdown | ✅ | ❌ | ❌ | 🟡 | ❔ | ❔ |
| Join pushdown | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| Sort pushdown | ✅ | 🟡 | 🟡 | 🟡 | ❔ | ❔ |
 
---
 
## Notes
 
- **PG** is the OSS reference for standard compliance, with two notable exceptions: `SEQUENCE` (MariaDB adopted the standard `NEXT VALUE FOR` keyword more directly) and SQL:2011 temporal (MariaDB is the only OSS engine here with native system-versioning).
- **MySQL / MariaDB** diverge most on recursive CTE extensions (`CYCLE`), set operation `ALL` variants, and stored-procedure dialects (MariaDB Oracle mode adds PL/SQL-compatible syntax).
- **ClickHouse** treats relational SQL as a subset of a columnar/analytic engine: FKs, triggers, MERGE, LATERAL, SEQUENCE, and temporal are all outside its model. In exchange it has strong arrays, recursive CTE (24.3+), full window functions (21.x+), and built-in cross-engine table engines that substitute for SQL/MED.
- **JSON_TABLE** appeared in PG 17 and MySQL 8.0; MariaDB and ClickHouse have not implemented it.
- **MATCH_RECOGNIZE** and full **SQL/PGQ** are effectively Oracle-only outside the scope of this matrix.
- **otterbrix** column kept at `❔` — fill against parser / test suite. Known a-priori constraints (no `EXPLAIN`, no `INTERVAL`, subqueries only in `FROM`, restricted `HAVING`) narrow several cells but do not determine them outright; confirm against the grammar.
- Total rows: **167** across six sections, six database columns.