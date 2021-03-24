Checks if antecedent ⇒ consequent (a ⇒ b). [:newspaper:] [:blue_book:]

> Similar: [imply], [nimply].<br>
> Similar: [imply], [eq].

<br>

```java
Boolean.imp(a, b);
// a: antecedent
// b: consequent
```

```java
import io.github.javaf.*;

Boolean.imp(false, false);
// true

Boolean.imp(false, true);
// true

Boolean.imp(true, true);
// true

Boolean.imp(true, false);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [Imp operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/imp-operator)
- [IMPLY gate](https://en.wikipedia.org/wiki/IMPLY_gate)
- [Material conditional](https://en.wikipedia.org/wiki/Material_conditional)

[:newspaper:]: https://javaf.github.io/extra-boolean/io/github/javaf/Boolean.html#imp(boolean,boolean)
[:blue_book:]: https://github.com/javaf/extra-boolean/wiki/imp

[imply]: https://github.com/javaf/extra-boolean/wiki/imply
[eq]: https://github.com/javaf/extra-boolean/wiki/eq
[nimply]: https://github.com/javaf/extra-boolean/wiki/nimply
