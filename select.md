Check if ith value is true. [:newspaper:] [:blue_book:]

<br>

```java
Boolean.xnor(a, b, ...)
// a: 1st boolean
// b: 2nd boolean
```

```java
import io.github.javaf.*;

Boolean.xnor(true, true);
// true

Boolean.xnor(false, true);
// false

Boolean.xnor(true, true, false, false);
// true

Boolean.xnor(true, true, true, false);
// false
```

<br>
<br>


## References

- [mux: @thi.ng/dlogic](https://docs.thi.ng/umbrella/dlogic/modules.html#mux)
- [Multiplexer](https://en.wikipedia.org/wiki/Multiplexer)

[:newspaper:]: https://javaf.github.io/extra-boolean/io/github/javaf/Boolean.html#select(int,boolean,boolean)
[:blue_book:]: https://github.com/javaf/extra-boolean/wiki/select
