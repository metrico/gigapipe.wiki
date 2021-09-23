# LogQL: Log Query Language

LogQL is Loki's PromQL-inspired query language. cLoki supports many query types and will continue to introduce more and more.
To see Loki's capabilities (aka what cLoki will work to achieve) go to [Grafana's LogQL Page](https://grafana.com/docs/loki/latest/logql/)

There are two types of LogQL queries:

- Log queries return the contents of log lines.
- Metric queries extend log queries to calculate values based on query results.

## Log Queries

All LogQL queries contain a _log stream selector_.

#### Log Stream Selector
The stream selector determines which log streams to include in a query’s results. The stream selector is specified by one or more comma-separated key-value pairs. Each key is a log label and each value is that label’s value.

Consider this stream selector:
```
{app="mysql",name="mysql-backup"}
```

All log streams that have both a _label_ of `app` whose value is `mysql` and a _label_ of `name` whose value is `mysql-backup` will be included in the query results. A stream may contain other pairs of labels and values, but only the specified pairs within the stream selector are used to determine which streams will be included within the query results.

The `=` operator after the label name is a label matching operator. The following label matching operators are supported:

* **|=**: Label contains string 
* **!=**: Label does not contain string
* **|~**: Label contains a match to the regular expression
* **!~**: Label does not contain a match to the regular expression

-------------

#### Log Filter Expressions
A log pipeline can be appended to a log stream selector to further process and filter log streams. It usually is composed of one or multiple expressions, each expressions is executed in sequence for each log line.

A log pipeline can be composed of:

* _[Line Filter Expression](#line-filter-expressions)_
* _[Parser Expression](#parser-expression)_
* _Label Filter Expression_
* _Line Format Expression_
* _Labels Format Expression_
* _Unwrap Expression (metrics)_

#### Line Filter Expressions
The line filter expressions are used to filter the contents of returned logs, discarding those lines that do not match the case sensitive expression.

The following filter operators are supported:

* **|=**: Log line contains string 
* **!=**: Log line does not contain string
* **|~**: Log line contains a match to the regular expression
* **!~**: Log line does not contain a match to the regular expression

##### Line filter expression examples:

A complete query using this example:

{job="mysql"} |= "error"

--------------------

#### Parser Expression
Parser expression can parse and extract labels from the log content. Those extracted labels can then be used for filtering using label filter expressions or for metric aggregations.

##### json
The json parser operates in two modes:

* without parameters:
  * Adding `| json` to your pipeline will extract all json properties as labels if the log line is a valid json document. Nested properties are flattened into label keys using the _ separator.
  * ```{job="0.6611336793589486_json"} | json```

* with parameters:
  * Using `| json label="expression"` in your pipeline will extract only the specified json fields to labels. 
  * ```{job="0.6611336793589486_json"} | json my_field="somevalue"```

--------------------
#### Label Filter Expression
--------------------
#### Line Format Expression
--------------------
#### Labels Format Expression
--------------------
#### Unwrap Expression (metrics)
--------------------

## Metrics Queries
LogQL supports applying a function to log query results. This powerful feature creates metrics from logs.

### Range Vector Aggregations

### Log Range Aggregations
A log range aggregation is a query followed by a duration. A function is applied to aggregate the query over the duration. The duration can be placed after the log stream selector or at end of the log pipeline. The functions:

* **rate(log-range)**: calculates the number of entries per second
* **count_over_time(log-range)**: counts the entries for each log stream within the given range.
* **bytes_rate(log-range)**: calculates the number of bytes per second for each stream.
* **bytes_over_time(log-range)**: counts the amount of bytes used by each log stream for a given range.
* **absent_over_time(log-range)**: returns an empty vector if the range vector passed to it has any     elements and a 1-element vector with the value 1 if the range vector passed to it has no elements. (absent_over_time is useful for alerting on when no time series and logs stream exist for label combination for a certain amount of time.)

#### Aggregation operators

* sum(count_over_time({label=value}[range])) by (label)

#### Unwrapped Range Aggregations
