## Description
This document is intended to educate contributors on how to add metrics to Rancher.

## Methods
There are two way metrics are collected from Rancher, resulting in there being two ways to add new metrics

1. Metrics can be collected from the `<rancher-url>/metrics/<cluster-id>` endpoints. This works well for metrics that can be easily maintained in memory or retrieved quickly (ideally from cache).

2. Metrics can be collected by adding counter vectors and using them to record when something occurs. This can be applied when metrics are not readily available from etcd or elsewhere. A good application of this might be for counting incoming requests to rancher. This method only works if a ServiceMonitor for rancher has been created. This process is explained here: https://github.com/rancher/rancher/wiki/How-to-setup-prometheus-dashboard-for-controllers. These metrics are only recorded if the environment variable `CATTLE_PROMETHEUS_METRICS` is set to "true". Collecting these metrics causes rancher's performance to be reduced [1].

## Adding metrics to metrics endpoints
These metrics can be add at `pkg/metrics/metrics.go` in the rancher project. The new metric should be added as a field to the `ClusterCounts` struct. Logic for assigning that value can then be added to the function `getClusterObjectCount`.

## Adding prometheus counter metrics
A file like the following should be added if it does not exist:
```
package metrics

import "github.com/prometheus/client_golang/prometheus"

var prometheusMetrics = false

const (
	resourceLabel = "resource"
	methodLabel   = "method"
	codeLabel     = "code"
)
var (
	TotalExampleMetric = prometheus.NewCounterVec(
		prometheus.CounterOpts{
			Subsystem: "example_dependency",
			Name:      "total_example_metric",
			Help:      "Total count of example metric",
		},
		[]string{"id", "method", "code"},
	)
)

func IncExampleMetric(id, method, code string) {
	if prometheusMetrics {
		TotalExampleMetric.With(
			prometheus.Labels{
				"id":       id,
				"method":   method,
				"code":     code,
			},
		).Inc()
	}
}
```

An init function should be added to the aforementioned file or a new file that initiates the metric if the `CATTLE_PROMETHEUS_METRICS` env var is set to "true". Example:
```
package metrics

import (
	"os"

	"github.com/prometheus/client_golang/prometheus"
)

const metricsEnv = "CATTLE_PROMETHEUS_METRICS"

func init() {
	if os.Getenv(metricsEnv) == "true" {
		prometheusMetrics = true
		prometheus.MustRegister(TotalExampleMetric)
	}
}
```