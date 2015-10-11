# Proposed Solution

Proposed method based on idea that only one _IdentifierResolver_ bean is exists within the context, and the process of this bean election during context initialization is controlled by the set of configuration properties. Method implies convention to add configuration properties which controls _resolver_ bean creation for each _core resolver_ as well as _custom resolvers_.

# Alternatives

Possible alternative of properties controlled creation process is conditional process based on criteria of bean existence, this method may introduce convention that defines and implies next initialization rule: if there is no other resolver beans within an application context, the core resolver bean is used._

But, this method would lead to error configuration, at firs in cases where some _resolvers_ may be configured indirectly through third dependencies that would lead to configuration clash and unexpected and unpredictable behaviours when more then one _resolver_ bean is exists. 

# Implementation

Implemented configuration module provides _core identifier resolver_ which creation is enabled by default, but could be disabled by the _org.ametiste.metrics.core.identifier-resolver.enabled_ property. So the core configuration variant must be usable for most of clients. Client configurations where other _identifier resolver_ is required should disable _core identifier resolver_ using provided property and enable desired _identifier resolver_.

_Spring Autowire_ mechanism of dependencies selection which reject configuration process if more than one bean of a type is exists will prevent possible configuration clashes through third dependencies.

For example, if some client wants to use _IdentifierTemplateResolver_, client configuration must disable creation of _core identifier_ and enable creation of _template resolver_ through configuration properties

```
org.ametiste.metrics.core.identifier-resolver.enabled=false
org.ametiste.metrics.staff.identifier-resolver.enabled=true
```
