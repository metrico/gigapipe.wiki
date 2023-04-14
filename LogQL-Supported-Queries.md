<img src='https://user-images.githubusercontent.com/1423657/218816262-e0e8d7ad-44d0-4a7d-9497-0d383ed78b83.png' style="margin-left:-10px" width=220>

# LogQL: Supported Queries

## Log Stream Selector
`{label_1 = "value1", label2 =~ ".+value[2-3]"}`

* [x] `=`: exactly equal
* [x] `!=`: not equal
* [x] `=~`: regex matches
* [x] `!~`: regex does not match

NOTE! `label !~ ".+"` shows nothing instead of all the logs without `label`. All the compared "fingerprints" are checked against having the searching label.

## Line Filter Expression
`{label1="1"} |= "ERROR"`

* [x] `|=`: Log line contains string
* [x] `!=`: Log line does not contain string
* [x] `|~`: Log line contains a match to the regular expression
* [x] `!~`: Log line does not contain a match to the regular expression

## Label Filter Expression
### String filters
* [x] `=`: exactly equal
* [x] `!=`: not equal
* [x] `=~`: regex matches
* [x] `!~`: regex does not match
* [x] `or`, `and`: chain operators
* [ ] Time and duration filters _(unsupported)_

## Parser Expression

`{label1="val1"} |json `

* [x] json with parameters
* [x] json without parameters
* [x] regexp
* [x] logfmt
* [ ] pattern
* [ ] unpack

## Log Range Aggregations

`rate({label1="val1"} [1m])`

* [x] rate(log-range)
* [x] count_over_time(log-range)
* [x] bytes_rate(log-range)
* [x] bytes_over_time(log-range)
* [x] absent_over_time(log-range)

## Aggregation operators

`sum(rate({label1="val1"} [1m])) by (label2)`

* [x] sum: Calculate sum over labels
* [x] min: Select minimum over labels
* [x] max: Select maximum over labels
* [x] avg: Calculate the average over labels
* [x] stddev: Calculate the population standard deviation over labels
* [x] stdvar: Calculate the population standard variance over labels
* [x] count: Count number of elements in the vector
* [x] bottomk: Select smallest k elements by sample value
* [x] topk: Select largest k elements by sample value

## Unwrap Expression. 

`rate({label1="val1"}|unwrap int_valued_label [1s]) by (another_label)`

Supported functions
* [x] rate(unwrapped-range): calculates per second rate of all values in the specified interval.
* [x] sum_over_time(unwrapped-range): the sum of all values in the specified interval.
* [x] avg_over_time(unwrapped-range): the average value of all points in the specified interval.
* [x] max_over_time(unwrapped-range): the maximum value of all points in the specified interval.
* [x] min_over_time(unwrapped-range): the minimum value of all points in the specified interval
* [x] first_over_time(unwrapped-range): the first value of all points in the specified interval
* [x] last_over_time(unwrapped-range): the last value of all points in the specified interval
* [x] [Aggregation operators](https://github.com/lmangani/cLoki/wiki/LogQL-Supported-Queries#aggregation-operators) over unwrapped expressions are supported.

NOTES:
- In Grafana queries, use `$__interval` for unwrap, ie:  `unwrap data [$__interval]`

## Label Format Expression

`{label1="val1"} | label_format label2=label1`

* [ ] label replace queries: Replace label name with a custom name
* [ ] label drop queries: Drop labels from log lines

## Line Format Expression _([handlebars](https://assemble.io/helpers/helpers-math.html))_

* Filter specific JSON field and only display that:

`{label1="val1"} | json | line_format "{{int_valued_label}}"`

* Perform simple arithmetics `a / (b + c)`:

`{label1="val1"} | json | line_format "{{ divide a (sum b c) }}"`

* Perform other arithmetic functions

`{label1="val1"} | json | line_format "{{int_val}} / 2 = {{ divide int_val 2}}"`

## Metrics Queries

If you used ['Insert Metrics API'](https://github.com/lmangani/cLoki/wiki/HTTP-API#insert-labels--metrics-experimental) to insert metrics.

Use unwrap_value to unwrap the metric value directly from a metric stream.

* Average of a metric over 1m periods

`avg_over_time({label1="val1"} | unwrap_value [1m])`