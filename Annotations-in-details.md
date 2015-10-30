Annotations technical description can be found in [javadoc](http://ametiste-oss.github.io/ametiste-metrics/javadoc/)

Note: 
Methods that are wrapped with annotations are limited by aop proxy that is used. If [spring aop](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/aop.html) is used, then only methods of beans created in spring context can be wrapped. 
That covers majority of cases, however for specific ones there are few workarounds: 

1. Use aspectj load weaver with full aspectj support. (See [Spring documentation] (http://docs.spring.io/spring/docs/current/spring-framework-reference/html/aop.html#aop-using-aspectj) and [snippet](https://github.com/ametiste-oss/ametiste-metrics/wiki/Load-time-weaving-with-AspectJ-and-Spring-frameworks-snippet))
1. Use factory providing your client code with prototype-scoped bean 

Those are to be described more detailed soon 

Each annotation contains fields:

| Field name | Type | Default Value | Description |
|------------|-------|---------------|-------------|
| name | String | "" | Constant part of metric name, that doesnt require to be changed. Empty value is valid, and only means that metric name should be built from nameSuffixExpression part. However at least one of these fields should have value. |
| nameSuffixExpression | String | "" | Changeable part of metric name. Empty value is valid. Value represents SpEL expression. Context parts can be used in expression. Context described further |


_@ErrorCountable_ doesn’t contain any other fields.

_@Timeable_ besides name fields also contains:

| Field name | Type | Default Value | Description |
|------------|-------|---------------|-------------|
|mode| MetricsMode | MetricsMode.ERROR_FREE | Defines whether time is registered only for successfully executed method or both for successful and ended with exception |

_@Countable_ and _@Gaugeable_ specific field is:

| Field name | Type | Default Value | Description |
|------------|-------|---------------|-------------|
| value | int | 1 | Optional field that defines delta of increment for metrics |

_@Chronable_ in addition may contain next fields: 

| Field name | Type | Default Value | Description |
|------------|-------|---------------|-------------|
| value | String | "" | Value that is to be chronated. If value presents, no valueExpression is calculated. Its not integer to allow it to have default value without confusion with real value. At least one of value defines, value or value expression, should not be empty|
| valueExpression | String | "" | SpEL expression of value.The result of expression parsing should be integer, otherwise no metric is registered, however no error happens. At least one of value defines, value or value expression, should not be empty |
| exceptionClass | Class<? extends Exception> | NO_EXCEPTION.class | Defines after throwing of what exception type should metric be taken - required if some data need to be saved in error situation. If Chronable is used for normal method call, should be left to default. If all exceptions should be processed, should be set to other suitable class |
| conditionExpression | String | "'true'" | Condition for metric to be recorded, if false - no name, value or any other context-based operations are done, as well as metric record itself - should be SpEL expression, and required if metric is not taken on every method call |

Context that expressions are evaluated on contains:

**args** - massive of arguments, that target method receives

**target** - object that contains method wrapped with annotation. Via this context part interface of object can be accessed

**result** - result of method execution. Should be used with caution since ErrorCountable, Chronable with exception defined and all of annotations for void methods have null as result, and usage of it in such cases leads to NPE