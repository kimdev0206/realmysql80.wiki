## 1. WHERE 절과 ORDER BY 절이 동시에 같은 인덱스를 이용

```sql
EXPLAIN SELECT
  *
FROM
  tb_test
USE INDEX(ix_col1_col2)
WHERE 
  COL_1 = 596
ORDER BY
  COL_2;
```

```
id|select_type|table  |partitions|type|possible_keys|key         |key_len|ref  |rows|filtered|Extra|
--+-----------+-------+----------+----+-------------+------------+-------+-----+----+--------+-----+
 1|SIMPLE     |tb_test|          |ref |ix_col1_col2 |ix_col1_col2|5      |const|   2|   100.0|     |
```

## 2. WHERE 절만 인덱스를 이용

```sql
EXPLAIN SELECT
  *
FROM
  tb_test
USE INDEX(ix_col1)
WHERE 
  COL_1 = 596
ORDER BY
  COL_2;
```

```
id|select_type|table  |partitions|type|possible_keys|key    |key_len|ref  |rows|filtered|Extra         |
--+-----------+-------+----------+----+-------------+-------+-------+-----+----+--------+--------------+
 1|SIMPLE     |tb_test|          |ref |ix_col1      |ix_col1|5      |const|   2|   100.0|Using filesort|
```

## 3. ORDER BY 절만 인덱스를 이용

```sql
EXPLAIN SELECT
  *
FROM
  tb_test
USE INDEX(ix_col2)
WHERE 
  COL_1 = 596
ORDER BY
  COL_2;
```

```
id|select_type|table  |partitions|type|possible_keys|key|key_len|ref|rows|filtered|Extra                      |
--+-----------+-------+----------+----+-------------+---+-------+---+----+--------+---------------------------+
 1|SIMPLE     |tb_test|          |ALL |             |   |       |   |1000|    0.15|Using where; Using filesort|
```