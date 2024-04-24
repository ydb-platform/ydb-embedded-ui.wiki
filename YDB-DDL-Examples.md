### Create ColumnTable

```(sql)
CREATE TABLE `my_column_table` (
  Key Uint64 not null,
  Value String,
  PRIMARY KEY (Key)
)
PARTITION BY HASH(Key)
WITH (
  STORE = COLUMN,
  AUTO_PARTITIONING_MIN_PARTITIONS_COUNT = 10
);
```

### Add Secondary Index 
[docs](https://ydb.tech/docs/yql/reference/syntax/alter_table#secondary-index)

```(sql)
ALTER TABLE `my_table` ADD INDEX `name_index` GLOBAL ON (`name`);
```