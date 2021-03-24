Checks if odd no. of values are true. [:newspaper:] [:blue_book:]

> Similar: [xor], [xnor].<br>
> Similar: [and], [or], [not], [xor].

<br>

```java
Boolean.xor(a, b, ...)
// a: 1st boolean
// b: 2nd boolean
```

```java
import io.github.javaf.*;

Boolean.xor(true, false);
// true

Boolean.xor(true, true);
// false

Boolean.xor(true, true, true, false);
// true

Boolean.xor(true, true, true, true);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [Xor operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/xor-operator)
- [XOR gate](https://en.wikipedia.org/wiki/XOR_gate)
- [Exclusive or](https://en.wikipedia.org/wiki/Exclusive_or)

[:newspaper:]: https://javaf.github.io/extra-boolean/io/github/javaf/Boolean.html#xor(boolean,boolean)
[:blue_book:]: https://github.com/javaf/extra-boolean/wiki/xor

[and]: https://github.com/javaf/extra-boolean/wiki/and
[or]: https://github.com/javaf/extra-boolean/wiki/or
[not]: https://github.com/javaf/extra-boolean/wiki/not
[xor]: https://github.com/javaf/extra-boolean/wiki/xor
[xnor]: https://github.com/javaf/extra-boolean/wiki/xnor
