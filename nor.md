Checks if all values are false. [:newspaper:] [:blue_book:]

> Similar: [or], [nor].<br>
> Similar: [and], [or], [not], [xor].

<br>

```java
Boolean.nor(a, b, ...)
// a: 1st boolean
// b: 2nd boolean
```

```java
import io.github.javaf.*;

Boolean.nor(false, false);
// true

Boolean.nor(true, false);
// false

Boolean.nor(false, false, false, false);
// true

Boolean.nor(false, false, true, false);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [Or operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/or-operator)
- [NOR gate](https://en.wikipedia.org/wiki/NOR_gate)

[:newspaper:]: https://javaf.github.io/extra-boolean/io/github/javaf/Boolean.html#nor(boolean,boolean)
[:blue_book:]: https://github.com/javaf/extra-boolean/wiki/nor

[and]: https://github.com/javaf/extra-boolean/wiki/and
[or]: https://github.com/javaf/extra-boolean/wiki/or
[not]: https://github.com/javaf/extra-boolean/wiki/not
[xor]: https://github.com/javaf/extra-boolean/wiki/xor
[nor]: https://github.com/javaf/extra-boolean/wiki/nor
