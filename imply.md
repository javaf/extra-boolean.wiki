Checks if antecedent ⇒ consequent (a ⇒ b). [:newspaper:] [:blue_book:]

> Similar: [imply], [nimply].<br>
> Similar: [imply], [eq].

<br>

```java
Boolean.imply(a, b);
// a: antecedent
// b: consequent
```

```java
import io.github.javaf.*;

Boolean.imply(false, false);
// true

Boolean.imply(false, true);
// true

Boolean.imply(true, true);
// true

Boolean.imply(true, false);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [Imp operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/imp-operator)
- [IMPLY gate](https://en.wikipedia.org/wiki/IMPLY_gate)
- [Material conditional](https://en.wikipedia.org/wiki/Material_conditional)

[:newspaper:]: https://javaf.github.io/extra-boolean/io/github/javaf/Boolean.html#imply(boolean,boolean)
[:blue_book:]: https://github.com/javaf/extra-boolean/wiki/imply

[imply]: https://github.com/javaf/extra-boolean/wiki/imply
[eq]: https://github.com/javaf/extra-boolean/wiki/eq
[nimply]: https://github.com/javaf/extra-boolean/wiki/nimply
