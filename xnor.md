Checks if even no. of values are true. [:newspaper:] [:blue_book:]

> Similar: [xor], [xnor].<br>
> Similar: [and], [or], [not], [xor].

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

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [Xor operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/xor-operator)
- [XNOR gate](https://en.wikipedia.org/wiki/XNOR_gate)

[:newspaper:]: https://javaf.github.io/extra-boolean/io/github/javaf/Boolean.html#xnor(boolean,boolean)
[:blue_book:]: https://github.com/javaf/extra-boolean/wiki/xnor

[and]: https://github.com/javaf/extra-boolean/wiki/and
[or]: https://github.com/javaf/extra-boolean/wiki/or
[not]: https://github.com/javaf/extra-boolean/wiki/not
[xor]: https://github.com/javaf/extra-boolean/wiki/xor
[xnor]: https://github.com/javaf/extra-boolean/wiki/xnor
