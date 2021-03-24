Checks if any value is false. [:newspaper:] [:blue_book:]

> Similar: [and], [nand].<br>
> Similar: [and], [or], [not], [xor].

<br>

```java
Boolean.nand(a, b, ...)
// a: 1st boolean
// b: 2nd boolean
```

```java
import io.github.javaf.*;

Boolean.nand(true, false);
// true

Boolean.nand(true, true);
// false

Boolean.nand(true, true, false, true);
// true

Boolean.nand(true, true, true, true);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [And operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/and-operator)
- [NAND gate](https://en.wikipedia.org/wiki/NAND_gate)

[:newspaper:]: https://javaf.github.io/extra-boolean/io/github/javaf/Boolean.html#nand(boolean,boolean)
[:blue_book:]: https://github.com/javaf/extra-boolean/wiki/nand

[and]: https://github.com/javaf/extra-boolean/wiki/and
[or]: https://github.com/javaf/extra-boolean/wiki/or
[not]: https://github.com/javaf/extra-boolean/wiki/not
[xor]: https://github.com/javaf/extra-boolean/wiki/xor
[nand]: https://github.com/javaf/extra-boolean/wiki/nand
