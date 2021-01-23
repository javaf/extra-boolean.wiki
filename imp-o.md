Check if antecedent ⇒ consequent (x ⇒ y). [:newspaper:] [:blue_book:]

<br>

```java
Boolean.imp(x, y);
// x: antecedent
// y: consequent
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

- [Boolean opeartors: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [Imp operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/imp-operator)

[⇒]: https://en.wikipedia.org/wiki/Material_conditional
[:newspaper:]: https://javaf.github.io/extra-boolean/io/github/javaf/Boolean.html#imp(boolean,boolean)
[:blue_book:]: https://github.com/javaf/extra-boolean/wiki/imp
