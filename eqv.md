Checks if antecedent ⇔ consequent (a ⇔ b). [:newspaper:] [:blue_book:]

> Similar: [eq], [neq].<br>
> Similar: [imply], [eq].

<br>

```java
Boolean.eqv(a, b);
// a: antecedent
// b: consequent
```

```java
import io.github.javaf.*;

Boolean.eqv(false, false);
// true

Boolean.eqv(true, true);
// true

Boolean.eqv(false, true);
// false

Boolean.eqv(true, false);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [Eqv operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/eqv-operator)
- [Logical biconditional]: https://en.wikipedia.org/wiki/Logical_biconditional
- [Logical equality](https://en.wikipedia.org/wiki/Logical_equality)

[:newspaper:]: https://javaf.github.io/extra-boolean/io/github/javaf/Boolean.html#eqv(boolean,boolean)
[:blue_book:]: https://github.com/javaf/extra-boolean/wiki/eqv

[imply]: https://github.com/javaf/extra-boolean/wiki/imply
[eq]: https://github.com/javaf/extra-boolean/wiki/eq
[neq]: https://github.com/javaf/extra-boolean/wiki/neq
