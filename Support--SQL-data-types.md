## Legend
 
| Symbol | Meaning |
|---|---|
| ✅ | native type with standard keyword and semantics |
| 🟡 | equivalent type under a different name, or standard keyword with quirks |
| 🟠 | half done |
| 🟣 | planned |
| ❌ | no equivalent |
| ❔ | research |

 
## Sections
 
1. Exact numeric (SQL-92 · SQL:1999)
2. Approximate numeric
3. Character
4. Binary
5. Boolean & bit
6. Date / time / interval (SQL-92 · SQL:1999)
7. Collection & structured (SQL:1999)
8. Semi-structured & specialized
---
 
## 1. Exact numeric (SQL-92 · SQL:1999)
 
| Type | PG 17 | MySQL 8 | MariaDB 11 | CH 24 | otterbrix | Otterstax |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **1.1 Integer** | | | | | | |
| SMALLINT (16-bit) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| INTEGER / INT (32-bit) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| BIGINT (64-bit) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| INT128 (non-standard) | ❌ | ❌ | ❌ | ✅ | 🟠 | 🟠 |
| INT256 (non-standard) | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |
| UNSIGNED modifier (non-standard) | ❌ | ✅ | ✅ | ✅ | ❔ | ❔ |
| **1.2 Fixed-point** | | | | | | |
| DECIMAL(p, s) | ✅ | ✅ | ✅ | ✅ | 🟠 | 🟠 |
| NUMERIC(p, s) | ✅ | ✅ | ✅ | 🟡 | 🟠 | 🟠 |
 
---
 
## 2. Approximate numeric
 
| Type | PG 17 | MySQL 8 | MariaDB 11 | CH 24 | otterbrix | Otterstax |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| REAL (single precision) | ✅ | 🟡 | 🟡 | ✅ | 🟣 | 🟣 |
| DOUBLE PRECISION | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| FLOAT(p) | ✅ | ✅ | ✅ | 🟡 | ✅ | ✅ |
 
---
 
## 3. Character
 
| Type | PG 17 | MySQL 8 | MariaDB 11 | CH 24 | otterbrix | Otterstax |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **3.1 Standard character** | | | | | | |
| CHAR(n) | ✅ | ✅ | ✅ | 🟡 | 🟡 | 🟡 |
| VARCHAR(n) / CHARACTER VARYING(n) | ✅ | ✅ | ✅ | 🟡 | 🟡 | 🟡 |
| NCHAR(n) / NVARCHAR(n) | 🟡 | ✅ | ✅ | 🟡 | 🟡 | 🟡 |
| CHARACTER LARGE OBJECT (CLOB) | ❌ | ❌ | ❌ | ❌ | ❔ | ❔ |
| **3.2 Non-standard common** | | | | | | |
| TEXT (unlimited) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Length enforcement on (VAR)CHAR(n) | ✅ | ✅ | ✅ | ❌ | 🟣 | 🟣 |
 
---
 
## 4. Binary
 
| Type | PG 17 | MySQL 8 | MariaDB 11 | CH 24 | otterbrix | Otterstax |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| BINARY(n) | ❌ | ✅ | ✅ | 🟡 | 🟡 | 🟡 |
| VARBINARY(n) | ❌ | ✅ | ✅ | 🟡 | 🟡 | 🟡 |
| BINARY LARGE OBJECT (BLOB) | ❌ | ✅ | ✅ | 🟡 | ✅ | ✅ |
| BYTEA (non-standard) | ✅ | ❌ | ❌ | 🟡 | ❔ | ❔ |
 
---
 
## 5. Boolean & bit
 
| Type | PG 17 | MySQL 8 | MariaDB 11 | CH 24 | otterbrix | Otterstax |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| BOOLEAN (SQL:1999) | ✅ | 🟡 | 🟡 | ✅ | ✅ | ✅ |
| BIT(n) | ✅ | ✅ | ✅ | ❌ | 🟣 | 🟣 |
| BIT VARYING(n) | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
 
---
 
## 6. Date / time / interval (SQL-92 · SQL:1999)
 
| Type | PG 17 | MySQL 8 | MariaDB 11 | CH 24 | otterbrix | Otterstax |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **6.1 Date & time** | | | | | | |
| DATE | ✅ | ✅ | ✅ | ✅ | 🟡 | 🟡 |
| TIME \[WITHOUT TIME ZONE\] | ✅ | ✅ | ✅ | ❌ | 🟡 | 🟡 |
| TIME WITH TIME ZONE | ✅ | ❌ | ❌ | ❌ | 🟡 | 🟡 |
| TIMESTAMP \[WITHOUT TIME ZONE\] | ✅ | 🟡 | 🟡 | ✅ | 🟡 | 🟡 |
| TIMESTAMP WITH TIME ZONE | ✅ | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 |
| Sub-second precision (p) | ✅ | ✅ | ✅ | ✅ | 🟡 | 🟡 |
| **6.2 Interval** | | | | | | |
| INTERVAL YEAR TO MONTH | 🟡 | ❌ | ❌ | ❌ | 🟡 | 🟡 |
| INTERVAL DAY TO SECOND | 🟡 | ❌ | ❌ | ❌ | 🟡 | 🟡 |
| INTERVAL as expression (non-type) | ✅ | ✅ | ✅ | ✅ | 🟡 | 🟡 |
 
---
 
## 7. Collection & structured (SQL:1999)
 
| Type | PG 17 | MySQL 8 | MariaDB 11 | CH 24 | otterbrix | Otterstax |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| ROW type / composite | ✅ | ❌ | ❌ | 🟡 | ✅ | ✅ |
| ARRAY | ✅ | ❌ | ❌ | ✅ | 🟡 | 🟡 |
| MULTISET | ❌ | ❌ | ❌ | ❌ | ❔ | ❔ |
| Map / dictionary (non-standard) | 🟡 | ❌ | ❌ | ✅ | 🟣 | 🟣 |
| REF type | ❌ | ❌ | ❌ | ❌ | ❔ | ❔ |
 
---
 
## 8. Semi-structured & specialized
 
| Type | PG 17 | MySQL 8 | MariaDB 11 | CH 24 | otterbrix | Otterstax |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **8.1 Semi-structured** | | | | | | |
| JSON (SQL:2016) | ✅ | ✅ | 🟡 | ✅ | 🟡 | 🟡 |
| Binary JSON (JSONB-like) | ✅ | ✅ | ❌ | 🟡 | 🟡 | 🟡 |
| XML (SQL:2003) | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| **8.2 Identifiers & network** | | | | | | |
| UUID | ✅ | 🟡 | ✅ | ✅ | 🟣 | 🟡 |
| INET / IPv4 / IPv6 | ✅ | ❌ | ✅ | ✅ | 🟣 | 🟣 |
| CIDR | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| MAC address | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| **8.3 Enum & domain** | | | | | | |
| ENUM as reusable type | ✅ | 🟡 | 🟡 | 🟡 | ✅ | ✅ |
| DOMAIN (constrained type) | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| Distinct (named) type | ✅ | ❌ | ❌ | ❌ | ❔ | ❔ |
| **8.4 Geometry (non-standard)** | | | | | | |
| Point / Polygon / LineString | ✅ | ✅ | ✅ | ✅ | 🟣 | 🟣 |
| Spatial indexing | 🟡 | ✅ | ✅ | 🟡 | 🟣 | 🟣 |