
Different metrics could be routed to different aggregators, since there are often cases when some metrics are required in current time only, and some are useful to be retrospected.
By default metric library uses `MappingAggregatorRouter`, that works with metrics identifiers mapped by name to list of supporting it routers. Metric identifier key in router also may contain wildcards, so that gives ability for metrics with definite id or metrics starting with definite id part to be registered with alternative collection of metrics aggregators.
Example of routing define:
```java
@Bean
public MapContainer metricRoutingMap() {
    Map<String, ListContainer> map = new HashMap<>();
    map.put("__default", aggregatorsContainer());
    map.put("my.cats.metric.exceptions", jmxAggregatorOnlyContainer());
    map.put(“my.neat.metrics.*", statsdAggregatorOnlyContainer());
    return new MapContainer(map);
}
```
With this routing map all metrics starting from ‘my.neat.metrics.’ are routed to collection with statsd only, while metrics with name ‘my.cats.metric.exceptions’ are routed to aggregator collection named jmxAggregatorOnlyContainer(), and any metric that didnt match those patterns, are routed to default route.
