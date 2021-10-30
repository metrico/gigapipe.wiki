<img src="https://user-images.githubusercontent.com/1423657/139434383-98287329-74ce-4061-aabb-a19e500a986c.png" width=200 />

# cLoki Inputs

cLoki supports any Loki Agent using HTTP/JSON or Protobuf inserts through its PUSH API such as PromTail.

Alternatively, our paStash Agent can be used to easily ship logs to [cLoki](https://github.com/lmangani/cloki/) from a variety of inputs

#### Setup
Install paStash next-gen and the Loki output plugin globally using npm:
```
# npm install -g @pastash/pastash @pastash/output_loki
```

#### Recipes

##### Log Files
In this super simple recipe we'll use the file input and loki output, with an optional wss socket for live logs:
```
input {
  file {
    path => "/var/log/*.log"
  }
}

filter {
  compute_field {
    field => type
    value => "my_logs"
  }
}

output {
  loki {
    host => localhost
    port => 3100
    path => "/loki/api/v1/push"
  }
}
```
###### Example: Clickhouse Logs 
* [Clickhouse Logs](https://github.com/sipcapture/paStash/wiki/Clickhouse-Logs-to-Loki)

----------

##### Real-Time Logs via Secure WebSockets for [streaming clients](https://github.com/lmangani/webrtc-publisher-stats)
```
input {
  ws {
    host => 0.0.0.0
    port => 5654
    ssl => true
    ssl_key => /etc/letsencrypt/live/host.domain.ext/privkey.pem
    ssl_cert => /etc/letsencrypt/live/host.domain.ext/fullchain.pem
  }
}

filter {
  compute_field {
    field => type
    value => "webrtc"
  }
}

output {
  loki {
    host => localhost
    port => 3100
    path => "/loki/api/v1/push"
  }
}
```

----------

##### Prometheus Metrics
Scrape and Parse Prometheus /metrics endpoints as Loki logs:

```bash
# npm install -g @pastash/pastash @pastash/input_prom_scraper
```
```
input {
  prom_scraper {
    url => "http://demo.robustperception.io:9100/metrics"
  }
}

filter {
  compute_field {
    field => emitter
    value => pastash
  }
}

output {
  loki {
    host => localhost
    port => 3100
    path => "/loki/api/v1/push"
  }
}
```
<img src="https://i.imgur.com/yBabF3L.png" />

----------

* Multiple input methods can be used in parallel.

Once ready, save the pastash recipe to your preferred location _(ie: /etc/pastash_loki.json)_

#### Usage
```
./bin/pastash --config_file=/etc/pastash_loki.json
```


## Docker
For those using Docker there's a ready to go container for Loki output
```
pastash:
    image: qxip/pastash-loki
    container_name: pastash
    volumes:
      - ./conf/pastash_loki.json:/pastash.conf
      - /var/log:/var/log:ro
```

## Documentation
Please consult the [paStash Wiki](https://github.com/sipcapture/paStash/wiki) for additional documentation and examples