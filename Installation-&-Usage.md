<img src="https://user-images.githubusercontent.com/1423657/139434383-98287329-74ce-4061-aabb-a19e500a986c.png" width=200 />

## Installation
This wiki page will help new users install and activate their clickhouse-powered `cLoki` as a service

### READY
The following requirements must be in place before proceeding:
- `clickhouse-server` server w/ authentication
- `nodejs` 12.x or 14.x w/ `npm` installed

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

### GO
Your `cloki` instance should now be running, ready to write/read logs or access any clickhouse table for metrics

- Connect cLoki to Grafana using the native [Loki Datasource](https://grafana.com/docs/loki/latest/getting-started/grafana/)
- Insert logs using [pastash](https://github.com/sipcapture/paStash/wiki/Example:-Loki)
- Generate [Timeseries from any table](https://github.com/lmangani/cLoki#timeseries)

