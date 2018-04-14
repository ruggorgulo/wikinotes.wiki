## key-value pairs to Map
```
key1=value1
key2=value2
key5=value5
key3=value3
key4=value4
```

Java 8 to the rescue! Assuming no duplicates. Otherwise look into the 3rd 'mergeFunction' argument.
```java
import static java.util.stream.Collectors.*;
Map<String, String> result = Arrays.stream(input.split("\n"))
    .map(s -> s.split("="))
    .collect(Collectors.toMap(
        a -> a[0],  //key
        a -> a[1]   //value
    ));
```

Use StringTokenizer or String.split and iterate over the tokens to fill the map.
```java
public static Map<String, String> convert(String str) {
    String[] tokens = str.split(" |=");
    Map<String, String> map = new HashMap<>();
    for (int i=0; i<tokens.length-1; ) map.put(tokens[i++], tokens[i++]);
    return map;
}
```