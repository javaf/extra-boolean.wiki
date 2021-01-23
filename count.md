Count no. of true values. [:newspaper:] [:blue_book:]
> Can be used to implement one-hot / one-cold detector.

<br>

```java
count[n] a b ...
// a: a boolean value
// b: another boolean value
```

```java
import io.github.javaf.*;

count true true
// 2

count true false
// 1

count false true
// 1

count false false
// 0
```

<br>
<br>


## References

- [Parallel method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetParallel)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)
- [count-bits: @DenQ](https://www.npmjs.com/package/count-bits)
- [popcnt32: @emilbayes](https://www.npmjs.com/package/popcnt32)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-boolean/latest/Boolean#count
[:blue_book:]: https://github.com/javaf/extra-boolean/wiki/count
