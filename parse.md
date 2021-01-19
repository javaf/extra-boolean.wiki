Convert string to Boolean. [:newspaper:] [:blue_book:]

<br>

```java
Boolean.parse(s);
// s: a string
```

```java
import io.github.javaf.*;

Boolean.parse('not true');
// false

Boolean.parse('inactive');
// false

Boolean.parse('not off');
// true

Boolean.parse('truthy');
// true
```

<br>
<br>


## References

- [boolean: @thenativeweb](https://www.npmjs.com/package/boolean)

[:newspaper:]: https://javaf.github.io/extra-boolean/io/github/javaf/Boolean.html#parse(java.lang.String)
[:blue_book:]: https://github.com/javaf/extra-boolean/wiki/parse
