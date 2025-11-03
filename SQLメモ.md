# サンプルSQL

## 同じ行のIDの値(YYYY/MM/DD)を使用してCREATED_AT(Timestamp)を更新する。
```sql
 update mybook set "CREATED_AT" = to_timestamp("ID", 'YYYY/MM/DD');
----------------------------------------
ID	NAME	CREATED_AT
2025/10/02	sato	25-10-02 00:00:00.000000000
2025/10/03	kondo	25-10-03 00:00:00.000000000
2025/10/05	marui	25-10-05 00:00:00.000000000
```

