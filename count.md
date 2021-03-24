Counts no. of true values. [:newspaper:] [:blue_book:]

> Can be used to implement one-hot / one-cold detector.

<br>

```java
Boolean.count(a, b, ...)
// a: 1st boolean
// b: 2nd boolean
```

```java
import io.github.javaf.*;

Boolean.count(true, true);
// 2

Boolean.count(true, false);
// 1

Boolean.count(true, true, true, false);
// 3           ^     ^     ^

Boolean.count(false, true, false, false);
// 1                  ^
```

<br>
<br>


## References

- [Parallel method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetParallel)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)
- [count-bits: @DenQ](https://www.npmjs.com/package/count-bits)
- [popcnt32: @emilbayes](https://www.npmjs.com/package/popcnt32)

[:newspaper:]: https://javaf.github.io/extra-boolean/io/github/javaf/Boolean.html#count(boolean,boolean)
[:blue_book:]: https://github.com/javaf/extra-boolean/wiki/count
