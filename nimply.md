Checks if antecedent ⇏ consequent (a ⇏ b). [:newspaper:] [:blue_book:]

> Similar: [imply], [nimply].<br>
> Similar: [imply], [eq].

<br>

```java
Boolean.nimply(a, b);
// a: antecedent
// b: consequent
```

```java
import io.github.javaf.*;

Boolean.nimply(true, false);
// true

Boolean.nimply(true, true);
// false

Boolean.nimply(false, true);
// false

Boolean.nimply(false, false);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [Imp operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/imp-operator)
- [NIMPLY gate](https://en.wikipedia.org/wiki/NIMPLY_gate)

[:newspaper:]: https://javaf.github.io/extra-boolean/io/github/javaf/Boolean.html#nimply(boolean,boolean)
[:blue_book:]: https://github.com/javaf/extra-boolean/wiki/nimply

[imply]: https://github.com/javaf/extra-boolean/wiki/imply
[eq]: https://github.com/javaf/extra-boolean/wiki/eq
[nimply]: https://github.com/javaf/extra-boolean/wiki/nimply
