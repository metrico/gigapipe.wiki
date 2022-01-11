<img src='https://user-images.githubusercontent.com/1423657/147935343-598c7dfd-1412-4bad-9ac6-636994810443.png' style="margin-left:-10px" width=220><br>

## CLOKI HTTP API

cLoki API Functions are loosely implemented as documented by the Loki API reference.

#### LogQL
* [x] /loki/api/v1/push
* [x] /loki/api/v1/query
* [x] /loki/api/v1/query_range
* [x] /loki/api/v1/label
* [x] /loki/api/v1/label/_name_/values
* [x] /loki/api/v1/tail
* [x] /hello 
* [x] /ready
#### Alertmanager
* [x] /api/prom/rules 
* [x] /api/prom/rules/{namespace}
* [x] /api/prom/rules/{namespace}/{groupName}
* [x] /api/prom/rules/{namespace}
* [x] /api/prom/rules/{namespace}/{groupName}
* [x] /api/prom/rules/{namespace}
#### Tempo _(experimental)_
* [x] /tempo/api/push
* [x] /api/v2/spans
* [x] /api/traces/{traceId}
* [x] /api/search/tags
* [x] /api/search/tag/{tags}/values


### API Examples

###### INSERT Labels & Logs

```console
curl -i -XPOST -H "Content-Type: application/json" http://localhost:3100/loki/api/v1/push \
     --data '{"streams":[{"labels":"{\"__name__\":\"up\"}","entries":[{"timestamp":"2021-12-26T16:00:06.944Z", "line":"zzz"}]}]}'
```

###### QUERY Logs

```console
curl -G -s localhost:3100/loki/api/v1/query_range --data-urlencode 'query={__name__="up"}'
```

```json
{
    "streams": [
        {
            "labels": "{\"__name__\":\"up\"}",
            "entries": [
                {
                    "timestamp":"1545840006944",
                    "line":"zzz"
                },
                {
                    "timestamp":"1545840006944",
                    "line":"zzz"
                },
                {
                    "timestamp":"1545840006944",
                    "line":"zzz"
                }
            ]
        }
    ]
}
```

###### QUERY Labels

```console
# curl localhost:3100/loki/api/v1/label
```

```json
{"status": "success", "data":["__name__"]}
```

###### QUERY Label Values

```console
# curl 'localhost:3100/loki/api/v1/label/__name__/values'
```

```json
{"status": "success", "data":["up"]}
```


----------

### API Experimental


###### INSERT Labels & Metrics _(experimental)_

Both below variations are accepted to insert labeled `metrics`, or a `hybrid` of metrics and logs.

```console
curl -i -XPOST -H "Content-Type: application/json" http://localhost:3100/loki/api/v1/push \
     --data '{"streams":[{"labels":"{\"__name__\":\"metric\"}","entries":[{"timestamp":"2021-12-26T16:00:06.944Z", "value":100}]}]}'
```

```console
curl -i -XPOST -H "Content-Type: application/json" http://localhost:3100/loki/api/v1/push \
     --data '{"streams":[{"labels":"{\"__name__\":\"hybrid\"}","entries":[{"timestamp":"2021-12-26T16:00:06.944Z", "line":"zzz", "value":100}]}]}'
```

```json
{
    "streams": [
        {
            "labels": "{\"__name__\":\"up\"}",
            "entries": [
                {
                    "timestamp":"1545840006944",
                    "line":"zzz"
                },
                {
                    "timestamp":"1545840006945",
                    "value": 100
                },
                {
                    "timestamp": "1545840006946",
                    "line":"zzz",
                    "value": 100
                }
            ]
        }
    ]
}
```