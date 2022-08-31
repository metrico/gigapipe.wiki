<img src='https://user-images.githubusercontent.com/1423657/173144443-fc7ba783-d5bf-47f9-bf59-707693da5ed1.png' style="margin-left:-10px" width=220>

[![Codefresh build status]( https://g.codefresh.io/api/badges/pipeline/lmangani/lmangani%2FcLoki%2FcLoki?branch=master&key=eyJhbGciOiJIUzI1NiJ9.NTkxMzIxNGZlNjQxOWIwMDA2OWY1ZjU4.s1Y7vvE73ZWAIGYb4YCkATleW61RZ8sKypOc8Vae1c0&type=cf-1)]( https://g.codefresh.io/pipelines/cLoki/builds?repoOwner=lmangani&repoName=cLoki&serviceName=lmangani%2FcLoki&filter=trigger:build~Build;branch:master;pipeline:5cdf4a833a13130275ac87a8~cLoki)
![CodeQL](https://github.com/metrico/qryn/workflows/CodeQL/badge.svg)

# [qryn](https://qryn.dev)
###### _(/ˈkwɪr..ɪŋ/, pronounced querying)_

**qryn** is a flexible [Loki](https://github.com/grafana/loki), [Tempo](https://github.com/grafana/tempo) and Prometheus compatible **LogQL API** built on top of [ClickHouse](https://clickhouse.yandex/)<br/>
- Built in [Explore UI](https://github.com/metrico/cloki-view) and [LogQL CLI](https://github.com/lmangani/vLogQL) for querying data
- Native support [Grafana](http://docs.grafana.org/features/explore/) and any [LogQL](https://grafana.com/docs/loki/latest/logql/) clients for [querying](https://github.com/lmangani/qryn/wiki/LogQL-for-Beginners), [processing](https://github.com/lmangani/qryn/wiki/LogQL-Supported-Queries), [ingesting](https://github.com/lmangani/qryn/wiki/Inserting-Logs-to-cLoki), [tracing](https://github.com/lmangani/qryn/wiki/Tempo-Tracing) and [alerting](https://github.com/lmangani/qryn/wiki/Ruler---Alerts)

## [Documentation](https://qryn.dev)
Looking for documentation and examples? Proceed to [qryn.dev](https://qryn.dev)

### Wiki Documentation

* [ Installation & Usage ](https://github.com/lmangani/qryn/wiki/Installation-&-Usage)
* [ Inserting Logs ](https://github.com/lmangani/qryn/wiki/Inserting-Logs-to-cLoki)
* [ Inserting Tracing Spans ](https://github.com/lmangani/qryn/wiki/Tempo-Tracing)
* [ Supported Queries ](https://github.com/lmangani/qryn/wiki/LogQL-Supported-Queries)
* [ Alerting Rules ](https://github.com/lmangani/qryn/wiki/Ruler---Alerts)
* [ Release Changelog ](https://github.com/lmangani/qryn/wiki/Changelog)

### Advanced Topics
* [ Clickhouse Schema ](https://github.com/lmangani/qryn/wiki/ClickHouse-Schema)
* [ Clickhouse Table Queries ](https://github.com/lmangani/qryn/wiki/ClickHouse-Metrics)
* [ Telegraf Input ](https://github.com/lmangani/qryn/wiki/Telegraf-HTTP-Input)
* [ Plugins ](https://github.com/lmangani/qryn/wiki/LogQL-Plugins)

### Examples
* [ qryn w/ S3/MINIO](https://github.com/metrico/cloki-docker-s3)
* [ qryn w/ K8s ](https://github.com/metrico/cloki-k8s)
* [ qryn Canary ](https://github.com/metrico/cloki-docker-canary)

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=metrico/qryn&type=Timeline)](https://star-history.com/#metrico/qryn&Timeline)

### Developers: Join us!
Are you a Go/NodeJS developer with a passion for ClickHouse and LogQL/MetricsQL/PromQL? [Join us, we're hiring!](mailto:info@qxip.net)

### Acknowledgements
* qryn is not affiliated or endorsed by Grafana Labs or ClickHouse Inc. All rights belong to their respective owners.
* qryn is a 100% clear-room api implementation and does not fork, use or derivate from Grafana Loki code or concepts.
* Grafana®, Loki™ and Tempo® are a Trademark of Raintank, Grafana Labs. ClickHouse® is a trademark of ClickHouse Inc. Prometheus is a trademark of The Linux Foundation.
* qryn was formerly known as cLoki 
