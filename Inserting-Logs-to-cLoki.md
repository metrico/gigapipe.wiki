<img src='https://user-images.githubusercontent.com/1423657/147935343-598c7dfd-1412-4bad-9ac6-636994810443.png' style="margin-left:-10px" width=220><br>

# cLoki Inputs
cLoki supports any Loki Agent using _HTTP/JSON or Protobuf_ inserts through its PUSH API.

![ezgif com-gif-maker (31)](https://user-images.githubusercontent.com/1423657/143876342-85531041-aca5-4892-a218-e8775674867d.gif)


The following clients are natively supported:

- [PaStash](#pastash)
- [Grafana Agent](#grafana-agent)
- [Promtail](https://grafana.com/docs/loki/latest/clients/promtail/)
- [Docker Driver](https://grafana.com/docs/loki/latest/clients/docker-driver/)
- [Fluentd](https://grafana.com/docs/loki/latest/clients/fluentd/)
- [Fluent Bit](https://grafana.com/docs/loki/latest/clients/fluentbit/)
- [Logstash](https://grafana.com/docs/loki/latest/clients/logstash/)
- [Lambda Promtail](https://grafana.com/docs/loki/latest/clients/lambda-promtail/)
- [AWS](https://grafana.com/docs/loki/latest/clients/aws/)
- [Datadog Vector](https://vector.dev/docs/reference/configuration/sinks/loki/)

----------

## paStash
The paStash Agent can be used to easily ship logs to [cLoki](https://github.com/lmangani/cloki/) from a variety of inputs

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

<img src="https://i.imgur.com/yBabF3L.png" />

----------

* Multiple input methods can be used in parallel.

Once ready, save the pastash recipe to your preferred location _(ie: /etc/pastash_loki.json)_

#### Usage
```
./bin/pastash --config_file=/etc/pastash_loki.json
```


### Docker
For those using Docker there's a ready to go container for Loki output
```
pastash:
    image: qxip/pastash-loki
    container_name: pastash
    volumes:
      - ./conf/pastash_loki.json:/pastash.conf
      - /var/log:/var/log:ro
```

Sending docker logs to cLoki is as simple as configuring a logging driver:
```
version: "3.4"

services:
  my-nginx-service:
    image: nginx
    container_name: my-nginx-service
    ports:
      - 8000:80
    environment:
      - FOO=bar
    logging:
      driver: loki
      options:
        loki-url: http://localhost:3100/loki/api/v1/push
        loki-external-labels: job=dockerlogs,owner=ruan,environment=development
```

### Documentation
Please consult the [paStash Wiki](https://github.com/sipcapture/paStash/wiki) for additional documentation and examples

----------

## Grafana Agent
Install [Grafana Agent] using the official documentation.

The agent configuration is stored in `/etc/grafana-agent.yaml`

This example will scrape and send info from all logs in `/var/log` that end in log. They are labeled with `varlogs` as the job and `job_name`
```
loki:
  configs:
  - name: default
    positions:
      filename: /tmp/positions.yaml
    scrape_configs:
      - job_name: varlogs
        static_configs:
          - targets: [localhost]
            labels:
              job: varlogs
              __path__: /var/log/*log
    clients:
      - url: http://cloki.host:3100/loki/api/v1/push
        basic_auth:
          username: <User>
          password: <Password>
```


Here is another example, scraping logs for a minecraft server with logs stored in a subdirectory of the /home directory of a special minecraft user.

```
      - job_name: minecraftlog
        static_configs:
          - targets: [localhost]
            labels:
              job: minecraft
              __path__: /home/MCuser/minecraft/logs/latest.log
```

Anytime you change the agent configuration, you must restart the agent for the new configuration to take effect.

```
sudo systemctl restart grafana-agent.service
```