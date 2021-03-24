Checks if antecedent ⇔ consequent (a ⇔ b). [:newspaper:] [:blue_book:]

> Similar: [eq], [neq].<br>
> Similar: [imply], [eq].

<br>

```java
Boolean.eq(a, b)
// a: antecedent
// b: consequent
```

```java
import io.github.javaf.*;

Boolean.eq(false, false);
// true

Boolean.eq(true, true);
// true

Boolean.eq(false, true);
// false

Boolean.eq(true, false);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [Eqv operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/eqv-operator)
- [Logical biconditional]: https://en.wikipedia.org/wiki/Logical_biconditional
- [Logical equality](https://en.wikipedia.org/wiki/Logical_equality)

[:newspaper:]: https://javaf.github.io/extra-boolean/io/github/javaf/Boolean.html#eq(boolean,boolean)
[:blue_book:]: https://github.com/javaf/extra-boolean/wiki/eq

[imply]: https://github.com/javaf/extra-boolean/wiki/imply
[eq]: https://github.com/javaf/extra-boolean/wiki/eq
[neq]: https://github.com/javaf/extra-boolean/wiki/neq
