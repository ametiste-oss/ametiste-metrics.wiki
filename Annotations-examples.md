
Parameter-dependent count metric, with parameter="cat" passed in method registers metric with name "my.neat.metric.cat", while with parameter="dog", metric is registered with name "my.neat.metric.dog"
```java
@Countable(name="my.neat.metric", nameSuffixExpression="args[0]")
public void letsCount(String parameter) {
}
```

Registers method execution time with name "my.amazing.metric"
```java
@Timeable(name="my.amazing.metric")
public void letsTime(String parameter) {
}
```

Counts error happen in method and save them with metric name (if parameter="cat") "cat.my.useful.metric".
Note, that though name and name suffix are separated by point automatically, in expression it should be expression consern to provide readable and good-looking name.
```java
@ErrorCountable(nameSuffixExpression="args[0] + '.my.useful.metric'")
public void letsError(String parameter) {
}
```

_@Chronable_ is described more detailed.

With parameter "cat” registers value "3" for metric with name  "cat.my.amazing.metric"
```java
@Chronable(valueExpression="args[0].length()", nameSuffixExpression="args[0] + '.my.amazing.metric'")
public String letsChron(String parameter) {
    return "mew mew";
}
```

Does not register metric when parameter equals “dog", with any other parameter registers value "6" (7 as length of returned sting - 1) for metric with name  "my.cats.metric"
```java
@Chronable(valueExpression="result.length() - 1", name="my.cats.metric", condition="args[0]!='dog'")
public String letsChron(String parameter) {
    return "mew mew";
}
```

 With parameter “dog" registers value "3" to metric with name "my.cats.metric.exceptions”. If method ends normally, no metric is registered.
```java
@Chronable(valueExpression="args[0].length()", name="my.cats.metric.exceptions", exceptionClass=DogException.class)
public String letsChron(String parameter) {
    if(parameter.equals(“dog")) {
        throw new CatException("Oh noes, its a cat!");
    }
    return "mew mew";
}
```