<img src="https://user-images.githubusercontent.com/1423657/139434383-98287329-74ce-4061-aabb-a19e500a986c.png" width=200 />

## Installation
This wiki page will help new users install and activate their clickhouse-powered `cLoki` as a service

### READY
The following requirements must be in place before proceeding:
- `clickhouse-server` server w/ authentication
- `nodejs` 14.x or 16.x w/ `npm` installed

### SET
Install `cloki` and `pm2` using `npm`
```bash
sudo npm install -g cloki pm2
```

Start `cloki` with `pm2` and connect using your `clickhouse-server` instance details *(ip/hostname and authentication)*
```bash
cd $(dirname $(readlink -f `which cloki`)) \
  && CLICKHOUSE_SERVER="localhost" CLICKHOUSE_AUTH="default:password" CLICKHOUSE_DB="cloki" \
  pm2 start cloki --name "cloki"
```

Check the status of your service
```bash
pm2 status cloki
```

No errors? Great! Save your service and enable it for startup
```bash
pm2 save
pm2 startup
```

### Test
Your `cloki` instance should now be running, ready to write/read logs or access any clickhouse table for metrics

- Connect cLoki to Grafana using the native [Loki Datasource](https://grafana.com/docs/loki/latest/getting-started/grafana/)
- Insert logs using [pastash](https://github.com/sipcapture/paStash/wiki/Example:-Loki)
- Start using [LogQL](https://github.com/lmangani/cLoki/wiki/LogQL-for-Beginners)
- Generate [Timeseries from any table](https://github.com/lmangani/cLoki#timeseries)


---------

### PM2 Ecosystem
multiple instances of cloki can be managed using pm2 ecosystem files _(in separate directories)_

```
module.exports = {
  apps : [{
    name   : "cloki_custom",
    script : " cd $(dirname $(readlink -f `which cloki`)) && ./cloki.js",
    env: {
      "UUID": "cloki_custom",
      "CLICKHOUSE_SERVER": "localhost",
      "CLICKHOUSE_PORT": 8123,
      "CLICKHOUSE_AUTH": "default:password",
      "CLICKHOUSE_DB": "cloki_custom",
      "CLOKI_USER": "demo",
      "CLOKI_PASSWORD": "demo",
      "LABELS_DAYS": 7,
      "SAMPLES_DAYS": 7,
      "PORT": 3200,
      "DEBUG": false
    }
  }]
}
```


