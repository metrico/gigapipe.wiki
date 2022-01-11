<img src='https://user-images.githubusercontent.com/1423657/147935343-598c7dfd-1412-4bad-9ac6-636994810443.png' style="margin-left:-10px" width=220><br>

## ClickHouse Metrics (CliQL)

cLoki provides a simplified query model for generating metrics and tags dynamically out of clickhouse tables.

This approach requires no preparation and poses no discrimination as of how data is inserted into clickhouse.

Grafana handles cLoki endpoints as native loki datasources, so no additional plugins are required either.


###### Query Options
The `clickhouse` cLoki macro accepts the following parameters:


| parameter  | description  |
|---|---|
|db       | clickhouse database name  |
|table    | clickhouse table name |
|tag      | column*(s)* for tags, comma separated | 
|metric   | function for metric values |
|where    | where condition *(optional)* |
|interval | interval in seconds *(optional)* |
|timefield|	time/date field name (optional)|

#### Example
In this example, we'll query database **my_database** and table **my_table** to extract the average value of column **mos** as metric, and **source_ip** as one of many possible grouping tags. We can optionally specify a `WHERE` clause and specify the interval for our response resolution.  

<pre>
clickhouse({ 
  db="<b>my_database</b>", 
  table="<b>my_table</b>", 
  tag="<b>source_ip</b>", 
  metric="<b>avg(mos)</b>", 
  where="<b>mos > 0</b>", 
  interval="<b>60</b>" 
  timefield="<b>record_datetime</b>"
})
</pre>

##### Clickhouse Query
The cloki subset query is translated into a native clickhouse query using the relative parameters and time boundaries.

<pre>
SELECT <b>source_ip</b>, groupArray((t, c)) AS groupArr 
FROM (
  SELECT (intDiv(toUInt32(record_datetime), <b>60</b>) * 60) * 1000 AS t, <b>source_ip, avg(mos)</b> c 
  FROM <b>my_database.my_table</b> 
  PREWHERE <b>record_datetime</b> BETWEEN 1610533076 AND 1610536677 AND <b>mos > 0</b> 
  GROUP BY t, source_ip ORDER BY t, source_ip
) 
GROUP BY source_ip ORDER BY source_ip
</pre>

The results are formatted emulating the loki matrix format for tagged timeseries:

![cloki](https://user-images.githubusercontent.com/1423657/104443022-26d6d180-5596-11eb-907a-9925a43e9a32.png)

##### Single Point Query

When dealing with tables with no timestamp or timefield columns, use the following reference for single point queries:

<pre>
clickhouse({ 
  db="<b>system</b>", 
  table="<b>disks</b>", 
  tag="<b>name</b>", 
  metric="avg((total_space-free_space)/total_space*100)", 
  where="((total_space-free_space)/total_space*100) < 50", 
  timefield="<b>false</b>"
})
</pre>

<img src="https://user-images.githubusercontent.com/1423657/147689245-8ebe63af-da25-4ffa-9748-f78d1337357c.png" width=600>


#### Timeseries
Convert columns to tagged timeseries using the emulated loki 2.0 query format
```
<aggr-op> by (<labels,>) (<function>(<metric>[range_in_seconds])) from <database>.<table> where <optional condition>
```

###### Examples
<pre>
<b>avg</b> by (<b>source_ip</b>) (rate(<b>mos</b>[<b>60</b>])) from <b>my_database.my_table</b>
</pre>
<pre>
<b>sum</b> by (<b>ruri_user, from_user</b>) (rate(<b>duration</b>[<b>300</b>])) from <b>my_database.my_table</b> where <b>duration > 10</b>
</pre>


### Alerting
cLoki supports Alert Manager and Grafana Alerting APIs for transpiled `clickhouse` queries

![image](https://user-images.githubusercontent.com/1423657/147671576-d4a21814-e2bf-46a6-bfb3-99489d92658c.png)

![image](https://user-images.githubusercontent.com/1423657/147824177-2ace7bf5-c40e-429b-a81d-0be0b28e7bb7.png)
