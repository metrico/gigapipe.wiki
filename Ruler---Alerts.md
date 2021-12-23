<img src="https://user-images.githubusercontent.com/1423657/139434383-98287329-74ce-4061-aabb-a19e500a986c.png" width=200 />

## cLoki Ruler / Alert Manager
cLoki implements an [alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) compatible API to support [Grafana Advanced Alerting](https://grafana.com/docs/grafana/latest/alerting/unified-alerting/alerting-rules/create-cortex-loki-managed-rule/)

The ruler API uses the concept of a "namespace" when creating rule groups. This is a stand-in for the name of the rule file in Prometheus. Rule groups must be named uniquely within a namespace.

## API Endpoints
The following endpoints are exposed by the cLoki ruler:

```
GET /api/prom/rules
GET /api/prom/rules/{namespace}
GET /api/prom/rules/{namespace}/{groupName}
POST /api/prom/rules/{namespace}
DELETE /api/prom/rules/{namespace}/{groupName}
DELETE /api/prom/rules/{namespace}
```

