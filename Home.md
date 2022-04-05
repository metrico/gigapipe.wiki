<img src='https://user-images.githubusercontent.com/1423657/147935343-598c7dfd-1412-4bad-9ac6-636994810443.png' style="margin-left:-10px" width=220>

[![Codefresh build status]( https://g.codefresh.io/api/badges/pipeline/lmangani/lmangani%2FcLoki%2FcLoki?branch=master&key=eyJhbGciOiJIUzI1NiJ9.NTkxMzIxNGZlNjQxOWIwMDA2OWY1ZjU4.s1Y7vvE73ZWAIGYb4YCkATleW61RZ8sKypOc8Vae1c0&type=cf-1)]( https://g.codefresh.io/pipelines/cLoki/builds?repoOwner=lmangani&repoName=cLoki&serviceName=lmangani%2FcLoki&filter=trigger:build~Build;branch:master;pipeline:5cdf4a833a13130275ac87a8~cLoki)
![CodeQL](https://github.com/lmangani/cLoki/workflows/CodeQL/badge.svg)

# cLoki

### like Loki, but for ClickHouse

**cLoki** is a flexible [Loki](https://github.com/grafana/loki) & [Tempo](https://github.com/grafana/tempo) compatible **LogQL API** built on top of [ClickHouse](https://clickhouse.yandex/)<br/>
- Built in [Explore UI](https://github.com/metrico/cloki-view) and [LogQL CLI](https://github.com/lmangani/vLogQL) for querying data
- Native support [Grafana](http://docs.grafana.org/features/explore/) and any [LogQL](https://grafana.com/docs/loki/latest/logql/) clients for [querying](https://github.com/lmangani/cLoki/wiki/LogQL-for-Beginners), [processing](https://github.com/lmangani/cLoki/wiki/LogQL-Supported-Queries), [ingesting](https://github.com/lmangani/cLoki/wiki/Inserting-Logs-to-cLoki), [tracing](https://github.com/lmangani/cLoki/wiki/Tempo-Tracing) and [alerting](https://github.com/lmangani/cLoki/wiki/Ruler---Alerts)


### Documentation

* [ Installation & Usage ](https://github.com/lmangani/cLoki/wiki/Installation-&-Usage)
* [ Inserting Logs ](https://github.com/lmangani/cLoki/wiki/Inserting-Logs-to-cLoki)
* [ Inserting Tracing Spans ](https://github.com/lmangani/cLoki/wiki/Tempo-Tracing)
* [ Supported Queries ](https://github.com/lmangani/cLoki/wiki/LogQL-Supported-Queries)
* [ Alerting Rules ](https://github.com/lmangani/cLoki/wiki/Ruler---Alerts)
* [ Release Changelog ](https://github.com/lmangani/cLoki/wiki/Changelog)

### Advanced Topics
* [ Clickhouse Schema ](https://github.com/lmangani/cLoki/wiki/ClickHouse-Schema)
* [ Clickhouse Table Queries ](https://github.com/lmangani/cLoki/wiki/ClickHouse-Metrics)
* [ Telegraf Input ](https://github.com/lmangani/cLoki/wiki/Telegraf-HTTP-Input)
* [ Plugins ](https://github.com/lmangani/cLoki/wiki/LogQL-Plugins)

### Examples
* [ cLoki w/ S3/MINIO](https://github.com/metrico/cloki-docker-s3)
* [ cLoki w/ K8s ](https://github.com/metrico/cloki-k8s)
* [ cLoki Canary ](https://github.com/metrico/cloki-docker-canary)


### Developers: Join us!
Are you a Go/NodeJS developer with a passion for ClickHouse and LogQL/MetricsQL/PromQL? [Join us, we're hiring!](mailto:info@qxip.net)