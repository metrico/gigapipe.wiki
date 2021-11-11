# LOGQL - CLOKI LOG QUERY LANGUAGE

## The Basics

LOGQL, GRAPHQL, SQL, so many different QLs.

The main purpose of Query Languages is to allow a user to easily and without too much finger exercise, reach the data and only the data that matters to them.

CLoki allows data such as logs, values, strings etc, to be entered into the Clickhouse database with extremely fast insert speed. Each type of stream is inserted with labels (or tags) by which we can filter the exact data stream we want to see.

Let's assume the following example:

We have 2 data centers (Data Center A, Data Center B) we are monitoring, both of which are emitting 2 streams, one to actively monitor performance (such as RAM MB, CPU Percent values) and the other an emitted syslog.

Per [API - Query Logs Insertion](https://github.com/lmangani/cLoki/blob/master/API.md#query-logs) we insert logs as entries, labeled with labels. 

We will add the following labels to Data Center A:
- name: datacenter_a
- process: monitoring 

The performance stream will also have the label:
- type: performance 
The syslog stream will also have the label: 
- type: syslog 

We will add the following labels to Data Center B:
- name: datacenter_b
- process: monitoring 

We will add the same distinctive labels for each stream for Data Center B.

## Examples of LogQL

To select a specific stream, e.g. Data Center A's performance logs, we would use below method.

```
{name: datacenter_a, type: performance}
```

The part in the brackets here is called the log stream selector.

Every query in LogQL starts with this selector, to filter one or many distinctive log or data streams. 

This will return a list of logs showing us CPU and RAM performance. 

We can further filter these lines of logs based on the many different methods described closer [here](https://github.com/lmangani/cLoki/wiki/LogQL-Supported-Features).

We can also turn them into direct metrics by using Log Range aggregation functions such as sum, avg [etc.](https://github.com/lmangani/cLoki/wiki/LogQL-Supported-Queries#log-range-aggregations) an example is shown here:

//TODO upload image 

The query here used is 

```
avg_over_time({name="datacenter_a", type="performance"} | json | unwrap cpu_percent [5s]) by (name) 
``` 

## If you come from ... 

### SPL (SPLUNK) 

If you are coming from splunk, you will find that LogQL is not much different in syntax. CLoki supports some basic SPL functionality out of the box, such as simple search.
