##Binaries
All non experimental dependencies is accessible at bintray central.

####Usage snippets

#####Gradle

```
repositories {
     mavenCentral()
     jcenter()
}
compile "org.ametiste.metrics:metrics-boot:${metricsVersion}"
```

#####Maven

```
<repositories>
    <repository>
      <snapshots>
        <enabled>false</enabled>
      </snapshots>
      <id>central</id>
      <name>bintray</name>
      <url>http://jcenter.bintray.com</url>
    </repository> 
</repositories>

<dependency>
	<groupId>org.ametiste.metrics</groupId>
	<artifactId>metrics-boot</artifactId>
	<version>metrics.version</version>
</dependency>
```

Aspects and metric service should be configured to start metrics annotations usage There are several ways to use metrics service, from easiest to most specific. 

###Metrics service with spring boot

Adding `'org.ametiste.metrics:metrics-boot:{metricsVersion}'` dependency in classpath of spring boot project provides it with default most commonly used configuration, and if autoconfiguration is enabled, it requires no further actions for usage. For more details view [Optional properties customisation] (#optional-properties-customisation) and [Default configuration further tuning] (#default-configuration-further-tuning) sections

###Metrics service without aop support

In case if metrics service is required without aop support, `'org.ametiste.metrics:metrics-service:{metricsVersion}'` is satisfying dependency, however it has no default configuration included.

###Metrics service with aop support

For annotations usage out of spring boot context, dependency  `'org.ametiste.metrics:metrics-aop:{metricsVersion}'` is satisfying, however required aspects and metrics service should be configured, no default configuration is provided.

###Child projects and libraries with only annotations required

When library or separate part of project requires annotations only, then import of `'org.ametiste.metrics:metrics-annotations:{metricsVersion}'` may be used.

##Optional properties customisation

Metrics prefix is prefix to all the metrics in a client service. Its both useful to separate different service’s metrics if they are registered in same external place (statsd for example) and to ease the naming. (instead of `org.ametiste.myservice.mymetric` the metric name in annotations or in any other metrics service usage may be shortened to `mymetric`). The default value is empty. You might want to change it:

```
org.ametiste.metrics.prefix=org.ametiste.myservice
```

By default metrics service is configured with jmx and statsd aggregators. They can be disabled by property:

```
org.ametiste.metrics.statsd.enabled=false
org.ametiste.metrics.jmx.enabled=false
```

You might want to disable jmx aggregator in production.

Default statsd port and host are localhost:8125. This can be changed by providing properties:
```
org.ametiste.metrics.statsd.host=graphite.mysite.org
org.ametiste.metrics.statsd.port=8222
```

Default domain for jmx metrics is `org.ametiste.metrics`. It doesnt change prefix though, in jmx each metric is named with full name (prefix + name). Way to customize domain is:

```
org.ametiste.metrics.jmx.domain=mymetrics
```

##Default configuration further tuning

Default metrics service implementation is AggregatingMetricsService, and it is confgured with only default router and two mentioned aggregators. Changing routing and extend aggregators is possible by redefining *metricRoutingMap* and/or *aggregatorsList* beans. 
Its important to remember that *metricRoutingMap* map should contain *"__default"* route key, even if it points to empty aggregators list. More information about metrics routing and identifier resolving is at [Identifier resolving](#identifier-resolving) and [Metrics routing](#metrics-routing)