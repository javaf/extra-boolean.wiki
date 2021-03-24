Checks if any value is true. [:newspaper:] [:blue_book:]

> Similar: [or], [nor].<br>
> Similar: [and], [or], [not], [xor].

<br>

```java
Boolean.or(a, b, ...);
// a: 1st boolean
// b: 2nd boolean
```

```java
import io.github.javaf.*;

Boolean.or(true, false);
// true

Boolean.or(false, false);
// false

Boolean.or(false, true, false, true);
// true

Boolean.or(false, false, false, false);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [Or operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/or-operator)
- [OR gate](https://en.wikipedia.org/wiki/OR_gate)
- [Logical disjunction](https://en.wikipedia.org/wiki/Logical_disjunction)

[:newspaper:]: https://javaf.github.io/extra-boolean/io/github/javaf/Boolean.html#or(boolean,boolean)
[:blue_book:]: https://github.com/javaf/extra-boolean/wiki/or

[and]: https://github.com/javaf/extra-boolean/wiki/and
[or]: https://github.com/javaf/extra-boolean/wiki/or
[not]: https://github.com/javaf/extra-boolean/wiki/not
[xor]: https://github.com/javaf/extra-boolean/wiki/xor
[nor]: https://github.com/javaf/extra-boolean/wiki/nor
