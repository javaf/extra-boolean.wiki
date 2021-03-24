Checks if ith value is true. [:newspaper:] [:blue_book:]

<br>

```java
Boolean.select(i, a, b, ...)
// i: index
// a: 1st boolean
// b: 2nd boolean
```

```java
import io.github.javaf.*;

Boolean.select(0, true, false);
// true            ^

Boolean.select(1, true, false);
// false                  ^

Boolean.select(1, true, true, false, false);
// true                  ^

Boolean.select(2, true, true, false, false);
// false                        ^
```

<br>
<br>


## References

- [mux: @thi.ng/dlogic](https://docs.thi.ng/umbrella/dlogic/modules.html#mux)
- [Multiplexer](https://en.wikipedia.org/wiki/Multiplexer)

[:newspaper:]: https://javaf.github.io/extra-boolean/io/github/javaf/Boolean.html#select(int,boolean,boolean)
[:blue_book:]: https://github.com/javaf/extra-boolean/wiki/select
