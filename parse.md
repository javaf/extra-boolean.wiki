Converts string to boolean. [:newspaper:] [:blue_book:]

<br>

```java
Boolean.parse(s)
// s: a string
```

```java
import io.github.javaf.*;

Boolean.parse("1");
Boolean.parse("truthy");
Boolean.parse("not off");
// true

Boolean.parse("not true");
Boolean.parse("inactive");
Boolean.parse("disabled");
// false
```

<br>
<br>


## References

- [boolean: @thenativeweb](https://www.npmjs.com/package/boolean)
- [normalize-bool: @watson](https://www.npmjs.com/package/normalize-bool)

[:newspaper:]: https://javaf.github.io/extra-boolean/io/github/javaf/Boolean.html#parse(java.lang.String)
[:blue_book:]: https://github.com/javaf/extra-boolean/wiki/parse
