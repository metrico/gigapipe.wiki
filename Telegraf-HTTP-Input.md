**cloki** features basic supports for ingesting bulk metrics from Telegraf HTTP output plugin:

#### Telegraf Configuration
```
[[outputs.http]]
  url = "http://cloki:3100/telegraf"
  data_format = "json"
  method = "POST"
```

#### Query Metrics
Logs and Metrics are stored in the same table. 

The following query defaults to the cloki metrics and automatically uses fingerprints and metrics response:
```
sum by (cpu) (rate(value[60]))
```
<img src="https://user-images.githubusercontent.com/1423657/100233935-aba85600-2f2a-11eb-94db-312069296e16.png" width=800>


The following ` | ts` pipe is available to parse regular tag values to fingerprint statistics:
```
{cpu="cpu0"} | ts
```

<img src="https://user-images.githubusercontent.com/1423657/99987967-5d237c00-2db1-11eb-998c-04ec6deae971.gif" width=800>

