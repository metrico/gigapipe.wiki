## ClickHouse Metrics

cLoki provides a simplified query model for querying any data in clickhouse, generating metrics and tags dynamically.

###### Query Options
| parameter  | description  |
|---|---|
|db       | clickhouse database name  |
|table    | clickhouse table name |
|tag      | column(s) for tags, comma separated | 
|metric   | function for metric values |
|where    | where condition (optional) |
|interval | interval in seconds (optional) |

#### Example
<pre>
clickhouse({ 
  db="<b>my_database</b>", 
  table="<b>my_table</b>", 
  tag="<b>source_ip</b>", 
  metric="<b>avg(mos)</b>", 
  where="<b>mos > 0</b>", 
  interval="<b>60</b>" 
})
</pre>

##### Clickhouse Query
<pre>
SELECT <b>source_ip</b>, groupArray((t, c)) AS groupArr 
FROM (
  SELECT (intDiv(toUInt32(record_datetime), <b>60</b>) * 60) * 1000 AS t, <b>source_ip, avg(mos)</b> c 
  FROM <b>my_database.my_table</b> 
  PREWHERE record_datetime BETWEEN 1610533076 AND 1610536677 AND <b>mos > 0</b> 
  GROUP BY t, source_ip ORDER BY t, source_ip
) 
GROUP BY source_ip ORDER BY source_ip
</pre>


![cloki](https://user-images.githubusercontent.com/1423657/104443022-26d6d180-5596-11eb-907a-9925a43e9a32.png)


