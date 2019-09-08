### Loki Keyspace
```
CREATE KEYSPACE IF NOT EXISTS loki WITH replication = {'class': 'SimpleStrategy', 'replication_factor': '1'}  AND durable_writes = true;
```

### Database Schema
```sql
CREATE TABLE time_series (
    fingerprint bigint,
    labels varchar,    
    name varchar,
    PRIMARY KEY (name, labels)
)
WITH CLUSTERING ORDER BY (labels ASC)
        AND bloom_filter_fp_chance = 0.01
        AND caching = {'keys':'ALL', 'rows_per_partition':'NONE'}
        AND comment = 'timeseries'
        AND gc_grace_seconds = 60
        AND compaction = {'compaction_window_size': '120','compaction_window_unit': 'MINUTES', 'class': 'org.apache.cassandra.db.compaction.TimeWindowCompactionStrategy' };

CREATE TABLE samples (
    shardid date,    
    uuid timeuuid,
    fingerprint bigint,
    value float,
    string varchar,
    PRIMARY KEY (shardid, uuid)
) WITH CLUSTERING ORDER BY (uuid ASC)
    AND bloom_filter_fp_chance = 0.01
    AND caching = {'keys':'ALL', 'rows_per_partition':'NONE'}
    AND comment = 'samples'
    AND gc_grace_seconds = 345600
    AND compaction = {'compaction_window_size': '120','compaction_window_unit': 'MINUTES', 'class': 'org.apache.cassandra.db.compaction.TimeWindowCompactionStrategy' };


CREATE INDEX samples_fingerprint ON loki.samples (fingerprint);

```

INSERT

```
insert into time_series(name, labels, fingerprint) VALUES ('side','{"__name__":"side","foo":ar"","TnMFeLL7eU1Xbx02":"JTwtk7BMr0WK27Bw"}',377426);
insert into time_series(name, labels, fingerprint) VALUES ('side','{"__name__":"side","foo":ar"","1vmeFtcafWhSFNLl":"Tqnj1KUjQX9PjPHs"}',677544);
insert into time_series(name, labels, fingerprint) VALUES ('side','{"__name__":"side","foo":ar"","Cq3uqHeqdtgfNVIB":"AOM1qzazkj659nqX"}',1657813);
insert into time_series(name, labels, fingerprint) VALUES ('side','{"__name__":"side","foo":ar"","vRfU3gTmxA13hOwo":"0JUkJLzqCP1dmtGZ"}',2829541);
insert into time_series(name, labels, fingerprint) VALUES ('side','{"__name__":"side","foo":ar"","99LjqgLYKIaKTQ0z":"DiCB0FdKbRH4J9JX"}',3154186);
insert into time_series(name, labels, fingerprint) VALUES ('side','{"__name__":"side","foo":ar"","UPJPsQliJgQX0wmM":"qlBskt3zZhkBIewq"}',3194976);


insert into samples(shardid, uuid, fingerprint, string, value) VALUES (toDate(NOW()), now(), 377426, 'fffffaaabbbbbb',0);
insert into samples(shardid, uuid, fingerprint, string, value) VALUES (toDate(NOW()), now(), 677544, 'fffffaaabbbbbb',0);
insert into samples(shardid, uuid, fingerprint, string, value) VALUES (toDate(NOW()), now(), 1657813, 'fffffaaabbbbbb',0);
insert into samples(shardid, uuid, fingerprint, string, value) VALUES (toDate(NOW()), now(), 2829541, 'fffffaaabbbbbb',0);
insert into samples(shardid, uuid, fingerprint, string, value) VALUES (toDate(NOW()), now(), 3194976, 'fffffaaabbbbbb',0);


```

Select:

```
cqlsh:loki> select * from samples;

 shardid    | uuid                                 | fingerprint | string         | value
------------+--------------------------------------+-------------+----------------+-------
 2019-09-08 | fb37e691-d242-11e9-8664-b74cfc9ea5ad |      377426 | fffffaaabbbbbb |     0
 2019-09-08 | 15ddf3e1-d243-11e9-8664-b74cfc9ea5ad |      377426 | fffffaaabbbbbb |     0
 2019-09-08 | 15dfa191-d243-11e9-8664-b74cfc9ea5ad |      677544 | fffffaaabbbbbb |     0
 2019-09-08 | 15e14f41-d243-11e9-8664-b74cfc9ea5ad |     1657813 | fffffaaabbbbbb |     0
 2019-09-08 | 15e287c1-d243-11e9-8664-b74cfc9ea5ad |     2829541 | fffffaaabbbbbb |     0
 2019-09-08 | 16a11cd1-d243-11e9-8664-b74cfc9ea5ad |     3194976 | fffffaaabbbbbb |     0




cqlsh:loki> select * from time_series where name = 'side';

 name | labels                                                               | fingerprint
------+----------------------------------------------------------------------+-------------
 side | {"__name__":"side","foo":ar"","1vmeFtcafWhSFNLl":"Tqnj1KUjQX9PjPHs"} |      677544
 side | {"__name__":"side","foo":ar"","99LjqgLYKIaKTQ0z":"DiCB0FdKbRH4J9JX"} |     3154186
 side | {"__name__":"side","foo":ar"","Cq3uqHeqdtgfNVIB":"AOM1qzazkj659nqX"} |     1657813
 side | {"__name__":"side","foo":ar"","TnMFeLL7eU1Xbx02":"JTwtk7BMr0WK27Bw"} |      377426
 side | {"__name__":"side","foo":ar"","UPJPsQliJgQX0wmM":"qlBskt3zZhkBIewq"} |     3194976
 side | {"__name__":"side","foo":ar"","vRfU3gTmxA13hOwo":"0JUkJLzqCP1dmtGZ"} |     2829541

(6 rows)


```

SELECT DESTINCT

```
cqlsh:loki> select fingerprint from time_series;

 fingerprint
-------------
      677544
     3154186
     1657813
      377426
     3194976
     2829541

```

SELECT from samples

```
cqlsh:loki> SELECT fingerprint, toUnixTimestamp(uuid) as timestamp_ms, string FROM loki.samples WHERE shardid='2019-09-08' AND uuid > minTimeuuid(156795001000) and uuid < maxTimeuuid(1567950210000) and fingerprint IN (377426);

 fingerprint | timestamp_ms  | string
-------------+---------------+----------------
      377426 | 1567949513185 | fffffaaabbbbbb


```

OR using NOW()

```
cqlsh:loki> SELECT fingerprint, toUnixTimestamp(uuid) as timestamp_ms, string FROM loki.samples WHERE shardid='2019-09-08' AND uuid > minTimeuuid(156795001000) and uuid < NOW() and fingerprint IN (377426);

 fingerprint | timestamp_ms  | string
-------------+---------------+----------------
      377426 | 1567949513185 | fffffaaabbbbbb

(1 rows)


```
