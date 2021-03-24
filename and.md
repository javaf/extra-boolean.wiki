Checks if all values are true. [:newspaper:] [:blue_book:]

> Similar: [and], [nand].<br>
> Similar: [and], [or], [not], [xor].

<br>

```java
Boolean.and(a, b, ...)
// a: 1st boolean
// b: 2nd boolean
```

```java
import io.github.javaf.*;

Boolean.and(true, true);
// true

Boolean.and(true, false);
// false

Boolean.and(true, true, true, true);
// true

Boolean.and(true, false, true, true);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [And operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/and-operator)
- [AND gate](https://en.wikipedia.org/wiki/AND_gate)
- [Logical conjunction](https://en.wikipedia.org/wiki/Logical_conjunction)

[:newspaper:]: https://javaf.github.io/extra-boolean/io/github/javaf/Boolean.html#and(boolean,boolean)
[:blue_book:]: https://github.com/javaf/extra-boolean/wiki/and

[and]: https://github.com/javaf/extra-boolean/wiki/and
[or]: https://github.com/javaf/extra-boolean/wiki/or
[not]: https://github.com/javaf/extra-boolean/wiki/not
[xor]: https://github.com/javaf/extra-boolean/wiki/xor
[nand]: https://github.com/javaf/extra-boolean/wiki/nand
