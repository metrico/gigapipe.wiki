# LOGQL - CLoki Log Query Language

## The Basics

LOGQL, GRAPHQL, SQL, so many different QLs.

The main purpose of Query Languages is to allow a user to easily reach the data, and only the data, that matters to them.

CLoki allows many forms of data such as logs, values, strings etc, to be streamed into the Clickhouse database. Each type of stream is inserted with labels (or tags) by which we can filter the exact data stream we want to have returned to us to analyze and visualize data. This may be through Grafana or other solutions.

To demonstrate a few examples, let us assume the following:

We have 2 data centers (Data Center A, Data Center B) we are monitoring, both of which are emitting 2 streams, one to actively monitor performance (such as RAM Usage in MB, CPU Percent Used) and the other is an emitted syslog of the system.

Per [API - Query Logs Insertion](https://github.com/lmangani/cLoki/blob/master/API.md#query-logs) we insert logs as entries, labeled with labels. 

We will add the following labels to Data Center A:
- name: datacenter_a
- process: monitoring 

The performance stream will also have the label:
- type: performance 
The syslog stream will instead include the label: 
- type: syslog 

We will add the following labels to Data Center B:
- name: datacenter_b
- process: monitoring 

We will add the same distinctive labels for each stream for Data Center B as we did for Data Center A.

## Examples of LogQL

To select a specific stream, e.g. Data Center A's performance logs, we would use below LogQL query.

```
{name: datacenter_a, type: performance}
```

The part in the brackets here is called the log stream selector.

Every query in LogQL starts with this selector to filter one or many distinctive log or data streams. 

Running the above query, the result would be a list of log entries for both Performance and Syslog streams.

We can further filter these lines of logs based on the many different methods described closer [here](https://github.com/lmangani/cLoki/wiki/LogQL-Supported-Features).

We can also turn them into direct metrics by using Log Range Unwrap Expressions such as sum_over_time, avg_over_time [etc.](https://github.com/lmangani/cLoki/wiki/LogQL-Supported-Queries#unwrap-expression) an example is shown here:

![Showing a line graph of metric CPU Percent](https://user-images.githubusercontent.com/5729042/141498186-6a08b398-55f7-40dd-9a57-6010cda3dece.png)

The query here used is 

```
avg_over_time({name="datacenter_a", type="performance"} | json | unwrap cpu_percent [5s]) by (name) 
``` 

## If you come from ... 

### SPL (SPLUNK) 

If you are coming from splunk, you will find that LogQL is not much different in syntax. CLoki supports some basic SPL functionality out of the box, such as simple search.
