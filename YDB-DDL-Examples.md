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


### Create Changefeed (CDC Stream)
[docs](https://ydb.tech/docs/yql/reference/syntax/alter_table#changefeed)
```(sql)
ALTER TABLE `my-table` ADD CHANGEFEED `my_cdc` WITH (
    FORMAT = 'JSON',
    MODE = 'UPDATES'
);
```
