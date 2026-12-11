# Java Basics

**A visual reference for Core Java — syntax, OOP, collections, exceptions, lambdas, streams, and the standard APIs.**

> **Target:** Java 17 LTS. Java 21 features are marked.
>
> **Practice:** [`java/1-CoreJava/one.java`](../../java/1-CoreJava/one.java)

> **Diagrams:** Mermaid graphs render on GitHub, GitLab, Obsidian, and VS Code with a Mermaid preview extension. The SVG images live in [`assets/`](assets/) and need no plugin.

## <mark>How to use this note</mark>

| Goal | Start here |
|---|---|
| Learn the syntax | Sections 1–9 |
| Work with data | Sections 10–12 |
| Understand objects and OOP | Sections 13–22 |
| Use generics, collections, exceptions, lambdas, streams | Sections 23–28 |
| Handle I/O, concurrency, annotations | Sections 29–31 |
| Fix a compiler error | Section 32 |
| Look up a term | Section 33 |

**Every section follows the same pattern:** a bold key idea, the rules, a code example, and the pitfalls worth remembering.

**Yellow highlight** marks section headers, the **Key idea** label, and the **Remember** line.

```mermaid
flowchart LR
    A["Language basics<br/>§1–9"] --> B["Data and methods<br/>§10–12"]
    B --> C["Objects and OOP<br/>§13–22"]
    C --> D["Advanced language<br/>§23–28"]
    D --> E["Core APIs<br/>§29–31"]
```

## <mark>Contents</mark>

**Start here**

- [How to use this note](#how-to-use-this-note)

**Language basics**

- [1. Compile and run](#1-compile-and-run)
- [2. Program structure, comments, and naming](#2-program-structure-comments-and-naming)
- [3. Variables and primitive types](#3-variables-and-primitive-types)
- [4. Type conversion and casting](#4-type-conversion-and-casting)
- [5. Assign vs fetch](#5-assign-vs-fetch)
- [6. Operators](#6-operators)
- [7. Pre-increment and post-increment](#7-pre-increment-and-post-increment)
- [8. Conditions and switch](#8-conditions-and-switch)
- [9. Loops](#9-loops)

**Data and methods**

- [10. Arrays](#10-arrays)
- [11. Strings](#11-strings)
- [12. Methods](#12-methods)

**Objects and OOP**

- [13. Classes and objects](#13-classes-and-objects)
- [14. Constructors and this](#14-constructors-and-this)
- [15. static, final, and constants](#15-static-final-and-constants)
- [16. Access modifiers and packages](#16-access-modifiers-and-packages)
- [17. Inheritance and polymorphism](#17-inheritance-and-polymorphism)
- [18. Abstract classes and interfaces](#18-abstract-classes-and-interfaces)
- [19. Enums](#19-enums)
- [20. Records](#20-records)
- [21. Wrapper classes and autoboxing](#21-wrapper-classes-and-autoboxing)
- [22. Nested and anonymous classes](#22-nested-and-anonymous-classes)

**Advanced language**

- [23. Generics](#23-generics)
- [24. Collections](#24-collections)
- [25. Exceptions](#25-exceptions)
- [26. Lambdas and functional interfaces](#26-lambdas-and-functional-interfaces)
- [27. Streams and Optional](#27-streams-and-optional)
- [28. Switch expressions and pattern matching](#28-switch-expressions-and-pattern-matching)

**Core APIs and reference**

- [29. Input, output, and date-time](#29-input-output-and-date-time)
- [30. Concurrency basics](#30-concurrency-basics)
- [31. Annotations, assertions, and keywords](#31-annotations-assertions-and-keywords)
- [32. Common errors](#32-common-errors)
- [33. Glossary](#33-glossary)
- [Key takeaways](#key-takeaways)

---

## <mark>1. Compile and run</mark>

> **<mark>Key idea:</mark>** Java is compiled first, then run. The compiler checks the whole program; the JVM executes the result.

```bash
javac Demo.java          # compile to Demo.class bytecode
java Demo                # run the class
java Demo.java           # single-file source launcher (Java 11+)
javac -d out Demo.java   # write class files to out/
java -cp out Demo        # run from that directory
```

![How Java source becomes bytecode and runs on the JVM](assets/jvm-flow.svg)

*Figure 1 — The JDK contains the compiler and the JRE; the JRE contains the JVM and core libraries.*

- `javac` compiles source to **bytecode**; the JVM executes the bytecode.
- **JDK** = compiler + JRE + tools; **JRE** = JVM + core libraries; **JVM** runs `.class` files.
- Java is **statically typed** and **case-sensitive**; statements end with `;`.
- A `public` top-level class must match its file name: `public class Demo` lives in `Demo.java`.
- Only one public top-level class per file; other non-public classes may share the file.

```java
public class Demo
{
    public static void main(String[] args)
    {
        System.out.println("hello");
    }
}
```

| Keyword | Meaning |
|---|---|
| `public` | Accessible from anywhere |
| `static` | Belongs to the class, no object required |
| `void` | Returns nothing |
| `main` | The program's entry point |
| `String[] args` | Command-line arguments; `String... args` also works |

- `main` must be `public static void` and take a `String[]`.
- `javap -c Demo` disassembles the bytecode, which is useful for experiments.

> <mark>**Remember:** `javac` compiles; `java` runs. A public class must match its file name.</mark>

---

## <mark>2. Program structure, comments, and naming</mark>

> **<mark>Key idea:</mark>** A Java file is a container for one public class, plus its package and imports. Braces mark where blocks begin and end; indentation is only for humans.

```java
package com.example.app;        // optional; must be the first statement

import java.util.List;          // import one type
import java.util.*;             // wildcard import: avoid in large codebases

public class Demo
{
    public static void main(String[] args)
    {
        // ...
    }
}
```

| Comment | Use |
|---|---|
| `// ...` | Single line |
| `/* ... */` | Multi-line; does not nest |
| `/** ... */` | Javadoc, read by the `javadoc` tool |

- **Class / interface / enum / record:** `PascalCase` — `BankAccount`, `HttpClient`.
- **Method / variable / parameter:** `camelCase` — `calculateTotal`, `firstName`.
- **Constant:** `UPPER_SNAKE_CASE` — `MAX_RETRIES`, `DEFAULT_TIMEOUT`.
- **Package:** lowercase, usually reverse domain — `com.example.shop`.
- **Type parameter:** one capital letter — `T`, `E`, `K`, `V`.
- Identifiers may contain letters, digits, `_`, and `$`; they cannot start with a digit and cannot be keywords. Avoid `$` and a lone `_`.

Java is free-form: indentation is for humans, not the compiler. Use braces even for one-line `if` bodies to avoid dangling-`else` bugs.

> <mark>**Remember:** Braces define blocks. Indentation is cosmetic.</mark>

---

## <mark>3. Variables and primitive types</mark>

> **<mark>Key idea:</mark>** A variable is a box with a fixed type. The box is declared once and accepts only that type.

```java
int age = 30;
double price = 9.99;
char grade = 'A';
boolean active = true;
String name = "Ada";        // reference type, not a primitive
var count = 10;             // inferred as int (Java 10+)
final double PI = 3.14159;  // cannot be reassigned
```

| Type | Size | Range / values | Default | Example |
|---|---|---|---|---|
| `byte` | 1 byte | -128 to 127 | `0` | `byte b = 100;` |
| `short` | 2 bytes | -32,768 to 32,767 | `0` | `short s = 1000;` |
| `int` | 4 bytes | -2³¹ to 2³¹-1 | `0` | `int n = 42;` |
| `long` | 8 bytes | -2⁶³ to 2⁶³-1 | `0L` | `long n = 42L;` |
| `float` | 4 bytes | ~±3.4e38, 6–7 digits | `0.0f` | `float f = 1.5f;` |
| `double` | 8 bytes | ~±1.8e308, 15 digits | `0.0` | `double d = 1.5;` |
| `char` | 2 bytes | `0` to `65,535` (UTF-16 code unit) | `'\u0000'` | `char c = 'A';` |
| `boolean` | JVM-dependent | `true` / `false` | `false` | `boolean ok = true;` |

- **Primitives** hold their value directly. **Reference** types hold a reference to an object and default to `null`.
- Fields, static variables, and array elements receive defaults; **local variables must be initialized** before use.
- `var` (Java 10+) infers a local variable's type. It is not a keyword; it cannot be a field, method parameter, or return type, and `var x = null;` is invalid because there is no type to infer.
- `String` is a reference type; `"hello"` is a `String` object.

![Stack and heap: primitives hold values, references point to objects](assets/memory-model.svg)

*Figure 2 — A variable stores a value. For an object, that value is a reference to the heap.*

### Literals

```java
int decimal = 1_000_000;   // underscores improve readability
int binary  = 0b1010;      // 10
int hex     = 0x1F;        // 31
int octal   = 017;         // 15 — valid but avoid
long big    = 9_000_000_000L;
float f     = 1.5f;        // f/F required for float
double d    = 1.5;         // d/D optional
char newline = '\n';
char quote   = '\'';
char unicode = '\u0041';   // 'A'
```

- Integer literals are `int` by default; add `L` for `long`.
- Floating-point literals are `double` by default; add `f` for `float`.
- `char` uses single quotes; `String` uses double quotes.
- `0.1 + 0.2 != 0.3` because binary floating point is approximate. Use `BigDecimal` for money and exact decimal arithmetic.

> <mark>**Remember:** Every variable has a fixed type. Local variables must be initialized.</mark>

---

## <mark>4. Type conversion and casting</mark>

> **<mark>Key idea:</mark>** Widening is safe and automatic. Narrowing needs an explicit cast and can lose data.

```java
int i = 10;
long l = i;                  // widening: automatic
double d = i;                // widening

int truncated = (int) 9.99;  // narrowing: explicit -> 9
int negative  = (int) -3.9;  // -3 (truncates toward zero)
byte overflow = (byte) 200;  // -56 (wraps around)
char letter   = (char) 65;   // 'A'
int code      = 'A';         // 65 (widening)
```

```mermaid
flowchart LR
    B["byte"] --> S["short"] --> I["int"] --> L["long"] --> F["float"] --> D["double"]
    C["char"] --> I
    D -.->|"narrowing: cast"| I
    L -.->|"narrowing: cast"| I
```

- **Widening** (automatic, safe in range): `byte → short → int → long → float → double`, and `char → int`.
- **Narrowing** (explicit cast, may lose data): `double → int`, `long → int`, `int → byte`, and so on.
- `long` to `float` and `int` to `float` can lose precision even though they are widening conversions.
- Integer division truncates: `5 / 2` is `2`, and `-5 / 2` is `-2`. Cast before dividing to get a decimal result:

```java
double average = (double) total / count;
```

- **Numeric promotion:** `byte`, `short`, and `char` are promoted to `int` in arithmetic. If either operand is `long`, `float`, or `double`, the result widens to that type.

```java
byte b = 10;
b = b + 1;          // compile error: int cannot be assigned to byte
b = (byte) (b + 1); // OK
```

- `boolean` cannot be cast to or from a numeric type.
- Strings convert explicitly:

```java
int n = Integer.parseInt("42");       // NumberFormatException if invalid
double x = Double.parseDouble("1.5");
String s = String.valueOf(42);        // "42"
String t = "" + 42;                   // "42"
```

- Upcasting an object is implicit; downcasting is explicit and checked at runtime (see [inheritance](#17-inheritance-and-polymorphism)). Guard it with `instanceof`:

```java
if (obj instanceof String s)
{
    System.out.println(s.length());
}
```

> <mark>**Remember:** Widening is automatic. Narrowing needs a cast and can lose data.</mark>

---

## <mark>5. Assign vs fetch</mark>

> **<mark>Key idea:</mark>** The right side is read; the left side is written.

| Action | Meaning | Example |
|---|---|---|
| **Assign** | Store a value into a variable | `n = 7;` |
| **Fetch** | Read a variable's value | `result = n;` |

The direction matters: the right side is fetched, the left side is assigned.

```java
int n = 7;          // declare and assign
int result = n;     // fetch n, assign it to result
```

```java
int a, b, c;
a = b = c = 0;      // assignment is right-associative: c, then b, then a
```

- An assignment expression itself has the assigned value.
- `+=`, `-=`, `*=`, `/=`, `%=` are compound assignments: `a += 5` means `a = a + 5`.
- Compound assignment performs an implicit cast, which is why `byte b = 10; b += 5;` compiles but `b = b + 5;` does not.
- A `final` variable can be assigned only once.

> <mark>**Remember:** The right side is read; the left side is written.</mark>

---

## <mark>6. Operators</mark>

> **<mark>Key idea:</mark>** Most operators are familiar. The two that cause the most bugs are `==` and `%`.

```java
// Arithmetic: + - * / %
// Unary:      + - ++ -- ! ~
// Assignment: = += -= *= /= %= &= |= ^= <<= >>= >>>=
// Comparison: == != > < >= <=
// Logical:    && || !          (&& and || short-circuit)
// Bitwise:    & | ^ ~
// Shift:      << >> >>>
// Ternary:    condition ? whenTrue : whenFalse
// Type test:  obj instanceof Type
```

```java
int x = 5;
int y = 5;

// Assignment
x = 10;                        // store 10 in x

// Equality
boolean equal = x == y;        // false: compares values

// Relational
boolean ge = x >= y;
boolean le = x <= y;
boolean gt = x > y;
boolean lt = x < y;
boolean ne = x != y;

// Logical
boolean both = x > 0 && y > 0;   // AND
boolean either = x > 0 || y > 0; // OR
boolean not = !(x > 0);          // NOT
```

| Operator | Name | Purpose |
|---|---|---|
| `=` | Assignment | Store a value |
| `==` | Equality | Compare values |
| `!=` | Inequality | Values differ |
| `&&` | Logical AND | Both true; short-circuits |
| `\|\|` | Logical OR | At least one true; short-circuits |
| `!` | Logical NOT | Invert |
| `&` `\|` `^` | Bitwise AND, OR, XOR | Also work on booleans without short-circuiting |
| `~` | Bitwise NOT | Flips every bit |
| `<<` `>>` `>>>` | Shift left, arithmetic right, logical right | Bit manipulation |
| `? :` | Ternary | Choose one of two values |
| `instanceof` | Type test | Check an object's type |

### Behaviour worth remembering

- `&&` and `||` stop evaluating as soon as the result is known. `&` and `|` on booleans always evaluate both sides.

```java
if (name != null && name.length() > 0)   // safe: length() is not called for null
{
    System.out.println(name);
}
```

- Integer division truncates; `%` returns the remainder and its sign follows the left operand: `-5 % 2` is `-1`.
- Overflow wraps around silently:

```java
int max = Integer.MAX_VALUE;
int overflowed = max + 1;   // -2147483648
Math.addExact(max, 1);      // throws ArithmeticException
```

- Bitwise: `5 & 3` is `1`, `5 | 3` is `7`, `5 ^ 3` is `6`, and `~5` is `-6`.
- Shifts: `5 << 1` is `10`, `-8 >> 1` is `-4`, and `-8 >>> 1` is `2147483644`.
- `+` concatenates when either operand is a `String`:

```java
1 + 2 + "3"     // "33"  (numbers add first)
"1" + 2 + 3     // "123" (string concatenation from left to right)
```

- The ternary operator is an expression: `int max = a > b ? a : b;`

### Precedence (high to low)

```text
postfix          expr++ expr--
unary            ++expr --expr +expr -expr ! ~ (cast)
multiplicative   * / %
additive         + -
shift            << >> >>>
relational       < > <= >= instanceof
equality         == !=
bitwise AND      &
bitwise XOR      ^
bitwise OR       |
logical AND      &&
logical OR       ||
ternary          ? :
assignment       = += -= *= /= %= &= |= ^= <<= >>= >>>=
```

Use parentheses when the intent is not obvious.

> For objects such as `String`, `==` compares **references**, not contents. Use `.equals()`:
>
> ```java
> String a = new String("hi");
> String b = new String("hi");
> a == b          // false: different objects
> a.equals(b)     // true: same characters
> Objects.equals(a, b) // null-safe content comparison
> ```

> <mark>**Remember:** `==` compares references for objects. Use `.equals()` for contents.</mark>

---

## <mark>7. Pre-increment and post-increment</mark>

> **<mark>Key idea:</mark>** `n++` uses the old value and then increments. `++n` increments first and then uses the new value.

The position of `++` changes what the expression returns.

```java
int n = 7;
int result = n++;   // post-increment: fetch 7, then n becomes 8
// result = 7, n = 8
```

```java
int n = 7;
int result = ++n;   // pre-increment: n becomes 8, then fetch 8
// result = 8, n = 8
```

| Expression | Value returned | Variable afterwards |
|---|---|---|
| `n++` | Old value | Incremented |
| `++n` | New value | Incremented |
| `n--` | Old value | Decremented |
| `--n` | New value | Decremented |

> Do not reuse the same variable across both examples and expect `8` both times. Reset `n` between them.

- `++` and `--` work only on variables, not literals or arbitrary expressions.
- As standalone statements, `n++` and `++n` have the same effect.
- `n = n++;` leaves `n` unchanged: the old value is assigned back after the increment.
- Avoid combining multiple increment operators in one expression. If you must read it, remember operands are evaluated left to right.

> <mark>**Remember:** `n++` returns the old value. `++n` returns the new value.</mark>

---

## <mark>8. Conditions and switch</mark>

> **<mark>Key idea:</mark>** `if`/`else` chooses a path. `switch` is a multi-way branch; the arrow form is the safest.

```java
if (score >= 90)
{
    System.out.println("A");
}
else if (score >= 80)
{
    System.out.println("B");
}
else
{
    System.out.println("Keep going");
}
```

- The condition must be a `boolean`; Java has no "truthy" integers.
- `else` binds to the nearest unmatched `if`. Braces keep this unambiguous.
- The ternary operator is a compact expression: `String label = score >= 50 ? "pass" : "fail";`

### `switch` statement

```java
switch (day)
{
    case 1:
    case 2:
    case 3:
    case 4:
    case 5:
        System.out.println("Weekday");
        break;
    case 6:
    case 7:
        System.out.println("Weekend");
        break;
    default:
        System.out.println("Unknown day");
}
```

- Without `break`, execution **falls through** into the next case.
- `default` is optional and may appear anywhere, though it is usually last.
- Valid selectors: `byte`, `short`, `char`, `int`, their wrappers, `String`, enums, and (with pattern matching) reference types. `long`, `float`, `double`, and `boolean` are not valid.
- Case labels must be compile-time constants (or type patterns); duplicate labels are a compile error.
- A `null` selector throws `NullPointerException`; check for `null` first.

Arrow syntax removes fall-through and is less error-prone:

```java
switch (day)
{
    case 1, 2, 3, 4, 5 -> System.out.println("Weekday");
    case 6, 7 -> System.out.println("Weekend");
    default -> System.out.println("Unknown day");
}
```

Switch **expressions** (returning a value) and pattern matching are covered in [section 28](#28-switch-expressions-and-pattern-matching).

> <mark>**Remember:** Arrow `switch` avoids fall-through. Check for `null` first.</mark>

---

## <mark>9. Loops</mark>

> **<mark>Key idea:</mark>** Use `for` when the count is known; use `while` when it is not. The enhanced `for` walks over every element.

```java
// while: check before each iteration
while (count < 10)
{
    count++;
}

// do while: check after each iteration (runs at least once)
do
{
    count++;
}
while (count < 10);

// for: counted loop
for (int i = 0; i < 10; i++)
{
    System.out.println(i);
}
```

```java
// enhanced for: arrays and anything Iterable
int[] numbers = {1, 2, 3};
for (int n : numbers)
{
    System.out.println(n);
}
```

```mermaid
flowchart TD
    A["Need to repeat work"] --> B{"Know the count?"}
    B -->|Yes| C["for / enhanced for"]
    B -->|No| D{"Must run at least once?"}
    D -->|Yes| E["do while"]
    D -->|No| F["while"]
```

- The loop variable in an enhanced `for` is a copy; assigning to it does not change the array or collection.
- Modifying a collection structurally inside a for-each throws `ConcurrentModificationException`. Use an iterator, `removeIf`, or collect changes and apply them afterwards.
- `break` exits the nearest loop or `switch`; `continue` jumps to the next iteration.
- Labels let you break or continue an outer loop:

```java
outer:
for (int i = 0; i < 3; i++)
{
    for (int j = 0; j < 3; j++)
    {
        if (i + j == 2)
        {
            break outer;
        }
    }
}
```

- The three `for` parts are optional: `for (;;)` is an infinite loop.
- A `for` loop variable is scoped to the loop.
- `return` exits the whole method, not just the loop.
- Prefer `for` when the number of iterations is known; `while` when it is not.

> <mark>**Remember:** Use `for` for a known count and `while` for an unknown count.</mark>

---

## <mark>10. Arrays</mark>

> **<mark>Key idea:</mark>** A Java array is a fixed-size block of one type. Use `ArrayList` when the size changes.

```java
int[] scores = new int[5];              // five zeros
int[] primes = {2, 3, 5, 7};            // literal
String[] names = new String[] {"Ada", "Linus"};
int[][] grid = new int[3][4];           // 3 rows, 4 columns
int[][] jagged = {{1}, {2, 3}, {4, 5, 6}};
```

```text
index:   0     1     2     3
value:  10    20    30    40
        ↑                 ↑
      a[0]        a[a.length - 1] is the last item
```

- `int[] a` is preferred; `int a[]` is legal but less clear.
- Arrays are fixed-size objects. `.length` is a field, not a method: `scores.length`.
- Valid indexes are `0` to `length - 1`; anything else throws `ArrayIndexOutOfBoundsException`.
- Elements receive default values (`0`, `false`, `'\u0000'`, `null`).
- Multi-dimensional arrays are arrays of arrays, so rows may have different lengths.
- An enhanced `for` cannot resize an array; use a collection when the size changes.

| Utility | Purpose |
|---|---|
| `Arrays.toString(a)` | Readable one-dimensional array |
| `Arrays.deepToString(a)` | Readable nested array |
| `Arrays.sort(a)` | Sort in place |
| `Arrays.binarySearch(a, key)` | Search a sorted array |
| `Arrays.equals(a, b)` / `Arrays.deepEquals(a, b)` | Compare contents |
| `Arrays.copyOf(a, n)` / `Arrays.copyOfRange(a, from, to)` | Copy |
| `Arrays.fill(a, value)` | Fill every element |
| `Arrays.asList(a)` | Fixed-size list view |
| `Arrays.stream(a)` | Stream over the elements |

```java
int[] copy = Arrays.copyOf(primes, primes.length);
System.arraycopy(primes, 0, copy, 0, primes.length);
```

- Arrays are covariant: `Object[] objects = new String[1];` compiles, but storing a non-String throws `ArrayStoreException`.
- `Arrays.asList` returns a fixed-size list backed by the array: `set` works, `add`/`remove` throw `UnsupportedOperationException`.
- On a primitive array such as `int[]`, `Arrays.asList` returns a one-element list containing the array; use a boxed array or `Arrays.stream` instead.
- `args` in `main` is an array, empty when no arguments are supplied (never `null`).

> <mark>**Remember:** Arrays are fixed-size. Indexes run from `0` to `length - 1`.</mark>

---

## <mark>11. Strings</mark>

> **<mark>Key idea:</mark>** A Java `String` is immutable. Methods return a new string; they never change the original.

```java
String s = "hello";
String t = new String("hello");   // new object, not the interned literal
String text = """
        multi-line
        text block
        """;                      // Java 15+
```

Strings are **immutable**: methods return a new string rather than changing the original.

| Method | Result |
|---|---|
| `length()` | Number of UTF-16 code units |
| `charAt(i)` | Character at index `i` |
| `substring(begin, end)` | From `begin` inclusive to `end` exclusive |
| `indexOf("ll")` / `lastIndexOf` | Index or `-1` |
| `contains("ell")` | `true` / `false` |
| `startsWith` / `endsWith` | Prefix or suffix test |
| `equals` / `equalsIgnoreCase` | Content comparison |
| `compareTo` / `compareToIgnoreCase` | Lexicographic ordering |
| `isEmpty()` / `isBlank()` | Empty / empty or whitespace (Java 11+) |
| `toUpperCase()` / `toLowerCase()` | New case-converted string |
| `trim()` / `strip()` | Remove ASCII whitespace / Unicode whitespace |
| `replace(old, new)` | Literal replacement |
| `replaceAll(regex, replacement)` | Regex replacement |
| `split(regex)` | Split into an array |
| `join(delimiter, parts...)` | Join strings |
| `repeat(n)` | Repeat (Java 11+) |
| `toCharArray()` | Array of characters |
| `formatted(args...)` | `String.format` on the instance (Java 15+) |

```java
"hello".substring(1, 4);        // "ell"
"a,b,c".split(",");             // ["a", "b", "c"] — the argument is a regex
"hello".replace("l", "L");      // "heLLo"
"hello".replaceAll("[aeiou]", "*"); // "h*ll*"
String.join("-", "a", "b", "c");    // "a-b-c"
```

- `split` treats its argument as a regular expression and drops trailing empty strings by default. Use `split(regex, -1)` to keep them.
- `replace` uses literal text; `replaceAll` and `replaceFirst` use regex.
- `"a.b".split(".")` does not split on the dot — escape it: `split("\\.")`.
- `trim` removes characters at or below `U+0020`; `strip` handles Unicode whitespace.

### Comparing strings

```java
String a = new String("hi");
String b = new String("hi");

a == b            // false: different references
a.equals(b)       // true: same contents
a.equalsIgnoreCase("HI"); // true
```

![String pool and new String: == compares references, equals compares characters](assets/string-equality.svg)

*Figure 3 — Literals share the string pool; `new String(...)` creates a separate object.*

- `==` compares references; `.equals()` compares contents. Use `Objects.equals(a, b)` when either side may be `null`.
- String literals live in the string pool; `new String(...)` always creates a separate object.
- `intern()` returns the pooled instance, but do not design around it.

### Building strings

```java
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 5; i++)
{
    sb.append(i).append(',');
}
String out = sb.toString();
```

- Use `StringBuilder` for repeated concatenation, especially inside loops.
- `StringBuffer` is the synchronized (thread-safe) variant; `StringBuilder` is faster for local use.
- Both implement `CharSequence`.

### Formatting and text blocks

```java
System.out.printf("%s is %d years old%n", "Ada", 36);
String line = String.format("%.2f", 3.14159);   // "3.14"

String json = """
        {
          "name": "Ada"
        }
        """;
```

- `%n` is the platform newline; `\n` is a literal newline.
- A text block starts with `"""` followed by a newline. Incidental indentation is removed; `\` at the end of a line joins lines.
- Strings are UTF-16: `length()` counts code units, so some emoji count as two. Use `codePointCount` when that matters.

> <mark>**Remember:** Strings are immutable. Compare them with `.equals()`.</mark>

---

## <mark>12. Methods</mark>

> **<mark>Key idea:</mark>** A method is a named block of code with a declared return type and parameter types. Java has no default parameter values; it uses overloads instead.

```java
public static int add(int a, int b)
{
    return a + b;
}

public void greet(String name)
{
    System.out.println("Hello, " + name);
}
```

- Parts: access modifier, optional modifiers (`static`, `final`, ...), return type, name, parameter list, body.
- `void` methods return nothing; `return;` exits early.
- A method must return a value on every reachable path.
- **Overloading:** same name, different parameter list (type, count, or order). Return type alone does not distinguish overloads.
- **Signature:** name + parameter types. Return type, modifiers, and `throws` are not part of it.
- `static` methods belong to the class; instance methods can use `this` and instance fields.
- Variables declared inside a method are local to that block.

### Pass-by-value

Java is **always pass-by-value**. For objects, the value passed is a copy of the reference.

```java
static void change(int n)
{
    n = 99;                 // caller's variable unchanged
}

static void change(int[] a)
{
    a[0] = 99;              // caller sees the new element
}

static void reassign(int[] a)
{
    a = new int[] {7};      // caller's reference unchanged
}
```

### Varargs

```java
static int sum(int... numbers)
{
    int total = 0;
    for (int n : numbers)
    {
        total += n;
    }
    return total;
}

sum();              // 0
sum(1, 2, 3);       // 6
sum(new int[] {4, 5}); // 9
```

- A varargs parameter must be last, and there can be only one.
- Inside the method it is an array.
- The compiler may prefer a fixed-arity overload; ambiguous calls with `null` can fail to compile.

### Recursion

```java
static int factorial(int n)
{
    if (n <= 1)
    {
        return 1;
    }
    return n * factorial(n - 1);
}
```

Every recursive method needs a base case, and deep recursion can throw `StackOverflowError`.

> <mark>**Remember:** Java is always pass-by-value. Object references are copied.</mark>

---

## <mark>13. Classes and objects</mark>

> **<mark>Key idea:</mark>** A class is a blueprint; an object is a thing built from it. Fields hold state; methods hold behavior.

```java
public class Person
{
    private String name;
    private int age;

    public Person(String name, int age)
    {
        this.name = name;
        this.age = age;
    }

    public String getName()
    {
        return name;
    }

    public void setName(String name)
    {
        this.name = name;
    }

    @Override
    public String toString()
    {
        return "Person{name='" + name + "', age=" + age + "}";
    }

    @Override
    public boolean equals(Object other)
    {
        if (this == other)
        {
            return true;
        }
        if (!(other instanceof Person p))
        {
            return false;
        }
        return age == p.age && Objects.equals(name, p.name);
    }

    @Override
    public int hashCode()
    {
        return Objects.hash(name, age);
    }
}
```

```java
Person p = new Person("Ada", 36);
p.getName();               // "Ada"
p.setName("Grace");
System.out.println(p);     // calls toString()
```

![Class blueprint, objects on the heap, and dynamic dispatch](assets/oop-model.svg)

*Figure 4 — `new` creates an object; the variable holds a reference to it.*

- A **class** is a blueprint; an **object** is an instance created with `new`.
- Object references live on the stack (conceptually); objects live on the heap and are garbage-collected when unreachable.
- `private` fields + public methods = **encapsulation**. Getters and setters protect invariants.
- `this` refers to the current object and disambiguates a field from a parameter: `this.name = name;`.
- `null` means "no object". Calling a method on `null` throws `NullPointerException`.
- `==` compares object references; `.equals()` compares contents.
- If you override `equals`, override `hashCode` too. Equal objects must return equal hash codes.
- `toString` should be readable; it is called automatically by string concatenation and `println`.
- An instance initializer block `{ ... }` runs before constructor bodies, in textual order.
- One public top-level class per file; the file name must match it.

### Immutable class recipe

```java
public final class Money
{
    private final int cents;

    public Money(int cents)
    {
        if (cents < 0)
        {
            throw new IllegalArgumentException("negative");
        }
        this.cents = cents;
    }

    public int cents()
    {
        return cents;
    }
}
```

- `final` class prevents subclassing; `private final` fields prevent reassignment; no setters; validate in the constructor.
- Copy mutable inputs and return copies from getters.

> <mark>**Remember:** A class is a blueprint. An object is an instance on the heap.</mark>

---

## <mark>14. Constructors and this</mark>

> **<mark>Key idea:</mark>** A constructor builds an object. `this(...)` calls another constructor; `super(...)` builds the parent part first.

```java
public class Book
{
    private final String title;
    private int pages;

    public Book(String title)
    {
        this(title, 0);          // calls the other constructor
    }

    public Book(String title, int pages)
    {
        this.title = title;
        this.pages = pages;
    }
}
```

- A constructor has the class name and no return type.
- A **default no-argument constructor** exists only when no constructor is declared. Declaring any constructor removes it.
- Constructors can be overloaded like methods.
- `this(...)` calls another constructor; `super(...)` calls a superclass constructor. Either must be the **first statement**, and you cannot use both.
- If no `super(...)` is written, the compiler inserts `super()`; the superclass must then have an accessible no-argument constructor.
- `final` fields must be assigned exactly once by the end of every constructor (blank final).
- Constructors are **not inherited**.
- A `private` constructor prevents direct instantiation; this is common for utility classes and static factory methods.
- Java has no automatic copy constructor; write one if needed.

```mermaid
flowchart TD
    A["new Dog()"] --> B["Static initializers run once<br/>(parent first)"]
    B --> C["Object allocated, fields zeroed"]
    C --> D["super(...) → Animal constructor"]
    D --> E["Dog field initializers + instance blocks"]
    E --> F["Dog constructor body"]
```

### Initialization order

1. Static fields and static blocks run once, when the class is initialized (superclass first).
2. `new` allocates the object and zeroes its fields.
3. The superclass constructor runs.
4. Instance field initializers and instance initializer blocks run in textual order.
5. The constructor body runs.

Avoid calling overridable methods from a constructor: the subclass part is not initialized yet.

> <mark>**Remember:** `this(...)` or `super(...)` must be the first statement.</mark>

---

## <mark>15. static, final, and constants</mark>

> **<mark>Key idea:</mark>** `static` means the member belongs to the class, not to one object. `final` means assigned once.

```java
class Config
{
    static final int MAX_RETRIES = 3;   // constant
    static int instances;               // shared by all objects

    static
    {
        instances = 0;                  // runs once when the class is initialized
    }

    static int nextId()
    {
        return ++instances;             // no `this` in a static method
    }
}
```

- `static` fields and methods belong to the class, not an object. Call them as `Config.nextId()`.
- A `static` method cannot use `this` or access instance members directly.
- `static` blocks run once when the class is first initialized, in textual order with static field initializers.
- `static` nested classes do not hold a reference to an outer instance.
- `import static java.lang.Math.*;` imports static members.
- `final` means "assigned once":
  - **variable:** value or reference cannot change;
  - **method:** cannot be overridden;
  - **class:** cannot be extended;
  - **parameter:** cannot be reassigned in the method body.
- A `final` reference cannot point to another object, but the object's contents may still be mutable.
- A **blank final** field is declared without an initializer and assigned in every constructor or initializer.
- `static final` is the usual constant form. Constants are named `UPPER_SNAKE_CASE`.
- Compile-time constants (primitive or `String` constant expressions) are inlined into callers; changing one requires recompiling dependent code.
- Interface fields are implicitly `public static final`; enum constants are implicitly `static final`.
- `const` is a reserved word but is not used in Java.

> <mark>**Remember:** `static` belongs to the class. `final` is assigned once.</mark>

---

## <mark>16. Access modifiers and packages</mark>

> **<mark>Key idea:</mark>** Access modifiers decide who can see a class, field, or method. The compiler enforces them.

| Modifier | Same class | Same package | Subclass | Anywhere |
|---|---|---|---|---|
| `public` | Yes | Yes | Yes | Yes |
| `protected` | Yes | Yes | Yes | No |
| *(no modifier)* | Yes | Yes | No | No |
| `private` | Yes | No | No | No |

- Top-level classes may be `public` or package-private; `private` and `protected` apply to nested types and members.
- `protected` also gives package access. From a subclass in another package, access rules are subtler: use `this` or a subclass-typed reference.
- Use the most restrictive modifier that works: fields `private`, implementation details `private`, stable APIs `public`.

```java
package com.example.shop;          // must be the first statement

import java.util.List;             // single-type import
import java.util.*;                // wildcard import
import static java.util.Objects.*; // static members

public class Order
{
    // ...
}
```

- The package declaration must match the directory structure: `com/example/shop/Order.java`.
- `java.lang` is imported automatically; same-package types need no import.
- Use fully qualified names to resolve conflicts: `java.sql.Date` vs `java.util.Date`.
- The **default package** (no `package` statement) is discouraged; classes there cannot be imported by packaged code.
- Compile with `-d out` to create the package directories under `out/`.
- JARs are archives of class files: `jar --create --file app.jar -C out .`.
- The classpath is the list of directories/JARs the JVM searches: `java -cp out com.example.shop.Order`.
- Modules (`module-info.java`, `requires`, `exports`) add stronger boundaries but are optional; they are not needed for basic syntax.

> <mark>**Remember:** Use the most restrictive access modifier that works.</mark>

---

## <mark>17. Inheritance and polymorphism</mark>

> **<mark>Key idea:</mark>** Inheritance says "is-a": a `Dog` is an `Animal`. The variable can be the parent type; the object's real type decides which method runs.

```java
class Animal
{
    void speak()
    {
        System.out.println("...");
    }
}

class Dog extends Animal
{
    @Override
    void speak()
    {
        System.out.println("Woof");
    }
}

Animal a = new Dog();    // upcast: implicit
a.speak();               // Woof: dynamic dispatch
```

```mermaid
sequenceDiagram
    participant M as main
    participant A as Animal reference
    participant D as Dog object
    M->>A: a.speak()
    A->>D: dynamic dispatch
    D-->>M: "Woof"
```

- Java has **single class inheritance**; every class extends `Object` at the root.
- `super` accesses the parent version: `super.speak()`, `super.field`, `super(...)` in a constructor.
- **Overriding** replaces an inherited instance method with the same signature. `@Override` asks the compiler to verify it.
- **Overloading** is a different method with the same name but different parameters; it is resolved at compile time.
- An overriding method cannot reduce visibility, and can return a subtype (covariant return). It cannot throw broader checked exceptions.
- `static` methods are **hidden**, not overridden; fields are hidden too. Polymorphism works through instance methods.
- Parent reference + child object = upcast (implicit). Downcast is explicit and checked at runtime:

```java
if (a instanceof Dog d)
{
    d.speak();
}
```

- An invalid downcast throws `ClassCastException`.
- Constructors run superclass-first: `super(...)` before the subclass constructor body.
- `final` methods cannot be overridden; `final` classes cannot be extended.
- Prefer composition over inheritance when the relationship is not truly "is-a".

### Sealed hierarchies (Java 17+)

```java
sealed interface Shape permits Circle, Square, Triangle
{
}

final class Circle implements Shape
{
}

final class Triangle implements Shape
{
}

non-sealed class Square implements Shape
{
}
```

- `sealed` restricts direct subclasses to the `permits` list (or the same file).
- Every direct subclass must be `final`, `sealed`, or `non-sealed`.
- Sealed types make exhaustive pattern switches possible.

> <mark>**Remember:** The variable type checks the call. The object type runs the method.</mark>

---

## <mark>18. Abstract classes and interfaces</mark>

> **<mark>Key idea:</mark>** An abstract class is a partial blueprint. An interface is a contract. A class can extend one abstract class and implement many interfaces.

```java
abstract class Shape
{
    abstract double area();          // no body

    void describe()
    {
        System.out.println("Area: " + area());
    }
}

class Circle extends Shape
{
    private final double radius;

    Circle(double radius)
    {
        this.radius = radius;
    }

    @Override
    double area()
    {
        return Math.PI * radius * radius;
    }
}
```

- An `abstract` class cannot be instantiated but can be used as a reference type.
- It may contain fields, constructors, concrete methods, and abstract methods.
- A concrete subclass must implement every abstract method, or itself be abstract.

```java
interface Greeter
{
    String PREFIX = "Hello";                         // public static final
    String greet(String name);                       // public abstract
    default String greeting() { return PREFIX; }     // default method
    static Greeter english() { return n -> "Hello, " + n; }
    private String helper() { return "!"; }          // Java 9+
}
```

```java
class FriendlyGreeter implements Greeter
{
    @Override
    public String greet(String name)
    {
        return greeting() + ", " + name;
    }
}
```

- Interfaces define a contract. A class may implement multiple interfaces; an interface may extend multiple interfaces.
- Interface fields are implicitly `public static final`; methods are implicitly `public abstract` unless `default`, `static`, or `private`.
- Interfaces cannot have instance fields or constructors.
- `default` methods provide implementation without breaking existing implementers.
- If two interfaces provide conflicting defaults, the class must override and can delegate: `First.super.hello();`.
- Static interface methods are not inherited.
- A **functional interface** has exactly one abstract method and can be annotated `@FunctionalInterface`. It is the target type for lambdas and method references.
- Marker interfaces such as `Serializable` and `Cloneable` have no methods and signal a capability.
- Interfaces can be `sealed` (Java 17+) just like classes.

```mermaid
classDiagram
    class Animal {
        +speak()
    }
    class Flyable {
        <<interface>>
        +fly()
    }
    class Swimmable {
        <<interface>>
        +swim()
    }
    class Duck {
        +speak()
        +fly()
        +swim()
    }
    Animal <|-- Duck
    Flyable <|.. Duck
    Swimmable <|.. Duck
```

| | Abstract class | Interface |
|---|---|---|
| State | Instance fields allowed | Constants only |
| Constructors | Yes | No |
| Concrete methods | Yes | `default`, `static`, `private` |
| Inheritance | One superclass | Many interfaces |
| Access modifiers | Any | Public (private helpers since Java 9) |
| Use when | Sharing state or partial implementation | Defining a capability or contract |

A class can extend one class **and** implement many interfaces:

```java
class Circle extends Shape implements Drawable, Comparable<Circle>
{
    // ...
}
```

> <mark>**Remember:** Extend one class. Implement many interfaces.</mark>

---

## <mark>19. Enums</mark>

> **<mark>Key idea:</mark>** An enum is a fixed set of named values. In Java, each value is a full object that can have fields and methods.

```java
enum Day
{
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY
}

Day d = Day.MONDAY;
d.name();                    // "MONDAY"
d.ordinal();                 // 0
Day.valueOf("MONDAY");       // Day.MONDAY
Day.values();                // array of all constants
```

Enums can hold fields, constructors, and methods:

```java
enum Planet
{
    EARTH(5.97e24),
    MARS(6.42e23);

    private final double mass;

    Planet(double mass)      // constructors are implicitly private
    {
        this.mass = mass;
    }

    double mass()
    {
        return mass;
    }
}
```

- An enum is a final class that implicitly extends `java.lang.Enum`; it cannot extend another class.
- The constructor is private and runs once per constant.
- A semicolon is required after the constant list if fields or methods follow.
- `values()` returns a fresh array; `valueOf` throws `IllegalArgumentException` for an unknown name.
- `ordinal()` is its position; do not persist ordinals — store `name()` instead.
- Use `==` for enum comparison; it handles `null` safely (a null enum is simply unequal).
- A switch expression over an enum is exhaustive when every constant is covered; a switch statement does not require that.

```java
String type = switch (d)
{
    case SATURDAY, SUNDAY -> "weekend";
    default -> "weekday";
};
```

- `EnumSet` and `EnumMap` are compact, fast collections for enum keys.
- Enums can implement interfaces and override methods, including per-constant class bodies.

```java
enum Operation implements IntBinaryOperator
{
    PLUS((a, b) -> a + b),
    TIMES((a, b) -> a * b);

    private final IntBinaryOperator op;

    Operation(IntBinaryOperator op)
    {
        this.op = op;
    }

    @Override
    public int applyAsInt(int a, int b)
    {
        return op.applyAsInt(a, b);
    }
}
```

> <mark>**Remember:** Enums are fixed sets of objects. Store `name()`, not `ordinal()`.</mark>

---

## <mark>20. Records</mark>

> **<mark>Key idea:</mark>** A record is a small, immutable data carrier. The compiler writes the constructor, accessors, `equals`, `hashCode`, and `toString` for you.

```java
public record Point(int x, int y)
{
    public Point
    {
        if (x < 0 || y < 0)
        {
            throw new IllegalArgumentException("coordinates must be non-negative");
        }
    }

    public double distance()
    {
        return Math.hypot(x, y);
    }
}
```

```java
Point p = new Point(3, 4);
p.x();                   // 3 — accessor, not getX()
p.y();                   // 4
p.distance();            // 5.0
System.out.println(p);   // Point[x=3, y=4]
```

- Records are shallowly immutable data carriers (Java 16+).
- The compiler generates a canonical constructor, accessor methods, `equals`, `hashCode`, and `toString`.
- The **compact constructor** validates or normalizes parameters; fields are assigned automatically at the end.
- A non-canonical constructor must delegate to the canonical one with `this(...)`.
- Records cannot declare extra instance fields; static fields and static methods are allowed.
- Records are implicitly `final` and cannot extend another class; they can implement interfaces.
- Component state is `private final`; arrays and mutable objects inside a record are still mutable (shallow immutability).
- You can override accessors, `equals`, `hashCode`, or `toString` if needed.
- Record patterns in `instanceof` and `switch` are covered in [section 28](#28-switch-expressions-and-pattern-matching).

```java
record Range(int start, int end)
{
    Range
    {
        if (start > end)
        {
            throw new IllegalArgumentException("start > end");
        }
    }
}
```

> <mark>**Remember:** Records are shallowly immutable data carriers.</mark>

---

## <mark>21. Wrapper classes and autoboxing</mark>

> **<mark>Key idea:</mark>** Java has fast primitive types and object wrappers. Autoboxing converts between them automatically, but the wrapper is still an object.

| Primitive | Wrapper | Useful methods |
|---|---|---|
| `byte` | `Byte` | `parseByte`, `MAX_VALUE` |
| `short` | `Short` | `parseShort` |
| `int` | `Integer` | `parseInt`, `toBinaryString`, `MAX_VALUE` |
| `long` | `Long` | `parseLong`, `MAX_VALUE` |
| `float` | `Float` | `parseFloat`, `isNaN` |
| `double` | `Double` | `parseDouble`, `isNaN`, `isInfinite` |
| `char` | `Character` | `isDigit`, `isLetter`, `toUpperCase` |
| `boolean` | `Boolean` | `parseBoolean` |

```java
Integer boxed = 42;        // autoboxing: Integer.valueOf(42)
int unboxed = boxed;       // unboxing: boxed.intValue()

Integer a = 127, b = 127;
boolean cachedSame = a == b;      // true: cached -128..127

Integer c = 1000, d = 1000;
boolean largeSame = c == d;       // false: different objects
boolean valueSame = c.equals(d);  // true: same value
```

- Wrapper objects are immutable.
- Autoboxing/unboxing is compiler syntax, not a change to the type system.
- Unboxing `null` throws `NullPointerException`.
- Never compare wrapper values with `==` unless you know they are cached. Use `.equals()` or unbox first.
- `Integer.parseInt("42")` returns `int`; `Integer.valueOf("42")` returns `Integer` (possibly cached).
- `Integer.toBinaryString(10)` is `"1010"`; `Integer.toHexString(255)` is `"ff"`.
- `Boolean.parseBoolean("TRUE")` is `true` (case-insensitive); anything other than `"true"` is `false`.
- Use wrappers when a value may be absent or when generics require an object type; otherwise prefer primitives.
- For money or arbitrary precision, use `BigDecimal` / `BigInteger`:

```java
BigDecimal price = new BigDecimal("19.99");
BigDecimal total = price.multiply(new BigDecimal("3"));
BigDecimal exact = BigDecimal.valueOf(0.1);  // uses Double.toString
```

`BigDecimal.equals` also compares scale (`1.0` != `1.00`); use `compareTo` for numeric equality.

> <mark>**Remember:** Wrappers are objects. Compare them with `.equals()`.</mark>

---

## <mark>22. Nested and anonymous classes</mark>

> **<mark>Key idea:</mark>** A nested class is a class declared inside another. It groups helpers; prefer `static` nested classes unless you need the outer instance.

```java
class Outer
{
    private int value = 1;

    static class StaticNested
    {
        void hello()
        {
            System.out.println("static nested");
        }
    }

    class Inner
    {
        void hello()
        {
            System.out.println("outer value = " + value);
        }
    }

    void run()
    {
        Runnable task = new Runnable()
        {
            @Override
            public void run()
            {
                System.out.println("anonymous " + value);
            }
        };
        new Thread(task).start();
    }
}
```

```java
Outer.StaticNested nested = new Outer.StaticNested();
Outer outer = new Outer();
Outer.Inner inner = outer.new Inner();
```

- A **static nested** class has no implicit outer reference; prefer it when no outer instance is needed.
- An **inner** class is tied to an outer instance and can use its fields. The outer instance is accessed as `Outer.this`.
- An inner class keeps its outer object alive, which can cause memory leaks; use `static` if possible.
- A **local** class is declared inside a method and can capture effectively final locals.
- An **anonymous** class is a one-off subclass or implementation, created where it is used. It cannot have a constructor; use an instance initializer if needed.
- Anonymous classes can extend one class or implement one interface, not both.
- Lambdas replace anonymous classes for functional interfaces and are more concise.
- Nested interfaces, enums, and records are implicitly `static`.

> <mark>**Remember:** Prefer `static` nested classes unless you need the outer instance.</mark>

---

## <mark>23. Generics</mark>

> **<mark>Key idea:</mark>** Generics let one class or method work with many types while keeping compile-time type safety.

```java
class Box<T>
{
    private T value;

    void set(T value)
    {
        this.value = value;
    }

    T get()
    {
        return value;
    }
}

Box<String> box = new Box<>();   // diamond operator
box.set("hello");
String s = box.get();            // no cast needed
```

```java
static <T extends Comparable<T>> T max(T a, T b)
{
    return a.compareTo(b) >= 0 ? a : b;
}
```

- Generics provide **compile-time type safety** and remove casts.
- A generic type parameter can be used in fields, parameters, return types, and local variables, but not in static fields.
- **Bounded type parameters:** `<T extends Number>`, `<T extends Comparable<T>>`.
- **Multiple bounds:** `<T extends Number & Comparable<T>>`; a class must come first, then interfaces.
- A generic method declares its own type parameter before the return type: `static <T> T identity(T value)`.
- Generic types are **invariant**: `List<String>` is not a `List<Object>`, even though `String` is an `Object`.

### Wildcards

```java
void printAll(List<? extends Number> numbers)   // producer: read as Number
{
    for (Number n : numbers)
    {
        System.out.println(n);
    }
}

void addInts(List<? super Integer> target)      // consumer: write Integer
{
    target.add(1);
}
```

| Wildcard | Read as | Can add |
|---|---|---|
| `List<? extends Number>` | `Number` | Only `null` |
| `List<? super Integer>` | `Object` | `Integer` and subclasses |
| `List<?>` | `Object` | Only `null` |

**PECS:** *Producer Extends, Consumer Super.*

### Type erasure

- Generic type information is erased at runtime. `List<String>` and `List<Integer>` are both just `List`.
- You cannot do `new T()`, `new T[]`, `instanceof List<String>`, or overload solely by type argument.
- Primitive types cannot be type arguments: use `Integer` rather than `int`.
- Raw types (`List list`) disable type checking; avoid them in new code.
- Generic array creation is restricted; use a collection or a cast with `@SuppressWarnings("unchecked")`.
- Generic varargs can cause heap pollution; annotate safe methods with `@SafeVarargs`.
- Records and interfaces can be generic too: `record Pair<A, B>(A first, B second) {}`.

> <mark>**Remember:** Generics are checked at compile time and erased at runtime.</mark>

---

## <mark>24. Collections</mark>

> **<mark>Key idea:</mark>** A collection is a container for many objects. Pick the one whose shape matches your data: list, set, queue, or map.

```text
Iterable
└── Collection
    ├── List   → ArrayList, LinkedList
    ├── Set    → HashSet, LinkedHashSet, TreeSet
    └── Queue  → ArrayDeque, PriorityQueue
Map            → HashMap, LinkedHashMap, TreeMap   (not a Collection)
```

![The Java collection family: List, Set, Queue, and Map](assets/collections-map.svg)

*Figure 5 — `Map` is not a `Collection`; it is a separate key-value hierarchy.*

### List — ordered, duplicates allowed

```java
List<String> list = new ArrayList<>();
list.add("a");
list.add(0, "b");        // insert at index
list.get(1);             // "a"
list.set(0, "c");        // replace
list.remove("a");        // remove by value
list.size();
list.contains("c");
```

### Set — unique elements

```java
Set<String> set = new HashSet<>();
set.add("a");
set.add("a");            // false: already present
```

- `HashSet`: unordered, average O(1); relies on `equals` and `hashCode`.
- `LinkedHashSet`: insertion order.
- `TreeSet`: sorted, O(log n); elements must be `Comparable` or a `Comparator` must be supplied. `Comparable<T>` defines natural ordering with `compareTo`; `Comparator<T>` supplies an external order with `compare`.

### Map — key/value pairs

```java
Map<String, Integer> ages = new HashMap<>();
ages.put("Ada", 36);
ages.get("Ada");                       // 36
ages.getOrDefault("Bob", 0);           // 0
ages.containsKey("Ada");
ages.putIfAbsent("Linus", 55);
ages.computeIfAbsent("Grace", k -> 85);
ages.merge("Ada", 1, Integer::sum);    // 37

for (Map.Entry<String, Integer> entry : ages.entrySet())
{
    System.out.println(entry.getKey() + " = " + entry.getValue());
}
```

- `HashMap`: unordered; one `null` key and multiple `null` values.
- `LinkedHashMap`: insertion (or access) order.
- `TreeMap`: sorted by key; keys must be comparable.
- Keys must have consistent `equals`/`hashCode`; use immutable keys.
- `ConcurrentHashMap` does not allow null keys or values.

### Queue and Deque

```java
Deque<String> stack = new ArrayDeque<>();
stack.push("a");        // addFirst
stack.pop();            // removeFirst
stack.peek();           // first element or null

Deque<String> queue = new ArrayDeque<>();
queue.offer("a");       // addLast
queue.poll();           // removeFirst or null
queue.peek();           // first element or null
```

- `ArrayDeque` is the usual choice for stacks and queues; it does not allow `null`.
- `PriorityQueue` orders by priority; `poll` removes the smallest element; iteration order is not sorted.
- Queue methods come in throwing and non-throwing pairs: `add`/`offer`, `remove`/`poll`, `element`/`peek`.

### Immutable factories

```java
List<String> names = List.of("Ada", "Linus");
Set<Integer> nums = Set.of(1, 2, 3);
Map<String, Integer> map = Map.of("a", 1, "b", 2);
```

- `List.of`, `Set.of`, and `Map.of` return immutable collections and reject `null`.
- `Map.of` has overloads for up to 10 pairs; use `Map.ofEntries(...)` for more.
- `List.copyOf`, `Set.copyOf`, and `Map.copyOf` make immutable copies.
- `Collections.unmodifiableList(list)` returns a read-only **view**; the original can still change.
- `Arrays.asList(array)` is fixed-size, not immutable: `set` works, `add`/`remove` throw.

### Iteration and removal

```java
Iterator<String> it = list.iterator();
while (it.hasNext())
{
    if (it.next().isBlank())
    {
        it.remove();          // safe
    }
}

list.removeIf(String::isBlank);   // shorter
```

- Do not add or remove elements through the collection while iterating; use the iterator or `removeIf`.
- `for (String s : list)` uses an iterator under the hood.
- Streams are covered in [section 27](#27-streams-and-optional).

### Choosing a collection

| Need | Use |
|---|---|
| Indexed access, dynamic size | `ArrayList` |
| Frequent insert/remove at both ends | `ArrayDeque` |
| Unique elements, no order | `HashSet` |
| Unique elements, insertion order | `LinkedHashSet` |
| Sorted unique elements | `TreeSet` |
| Key/value lookup | `HashMap` |
| Key/value, insertion order | `LinkedHashMap` |
| Sorted keys | `TreeMap` |
| Priority processing | `PriorityQueue` |
| Thread-safe map | `ConcurrentHashMap` |

```mermaid
flowchart TD
    S(["What do you need?"]) --> K{"Key → value lookup?"}
    K -->|Yes| M["Map<br/>HashMap · LinkedHashMap · TreeMap"]
    K -->|No| U{"Unique elements?"}
    U -->|Yes| O{"Need order?"}
    O -->|No| HS["HashSet"]
    O -->|"Insertion order"| LHS["LinkedHashSet"]
    O -->|"Sorted"| TS["TreeSet"]
    U -->|No| Q{"Access pattern?"}
    Q -->|"Index / append"| AL["ArrayList"]
    Q -->|"Both ends"| AD["ArrayDeque"]
    Q -->|"Priority"| PQ["PriorityQueue"]
```

- `ArrayList`, `HashMap`, and `ArrayDeque` are not thread-safe. Use `java.util.concurrent` types for shared mutable state.
- `Vector` and `Hashtable` are legacy synchronized classes; prefer `ArrayList`/`HashMap` or concurrent collections.
- `Collections.sort(list)`, `list.sort(comparator)`, `Collections.reverse`, `shuffle`, `max`, `min`, and `frequency` are common helpers.

> <mark>**Remember:** Choose a collection by shape: list, set, queue, or map.</mark>

---

## <mark>25. Exceptions</mark>

> **<mark>Key idea:</mark>** An exception is a signal that something went wrong. `try` marks the risky code; `catch` handles a specific failure; `finally` always runs.

```text
Throwable
├── Error                     (OutOfMemoryError, StackOverflowError — do not catch)
└── Exception
    ├── RuntimeException      (unchecked: NullPointerException, IllegalArgumentException)
    └── other exceptions      (checked: IOException, SQLException)
```

![Exception hierarchy: Error, checked exceptions, and unchecked exceptions](assets/exception-tree.svg)

*Figure 6 — The compiler forces you to handle checked exceptions; unchecked exceptions are usually bugs.*

- **Checked** exceptions must be caught or declared with `throws`.
- **Unchecked** exceptions (subclasses of `RuntimeException`) do not have to be declared.
- `Error` indicates a serious JVM problem; normally let it propagate.

```java
try
{
    int n = Integer.parseInt("42");
}
catch (NumberFormatException e)
{
    System.out.println("Bad number: " + e.getMessage());
}
finally
{
    System.out.println("always runs");
}
```

```mermaid
flowchart TD
    T["try block"] --> E{"Exception?"}
    E -->|No| F["finally"]
    E -->|Yes| C{"Matching catch?"}
    C -->|Yes| H["catch block"] --> F
    C -->|No| P["propagate to caller"] --> F
    F --> N["continue after try"]
```

- `finally` runs even when the `try` returns, breaks, or throws — except when the JVM exits (`System.exit`) or crashes.
- Do not `return` from `finally`; it discards an earlier return or exception.
- Catch specific exceptions before general ones; an unreachable catch is a compile error.

```java
try
{
    // ...
}
catch (IOException | SQLException e)   // multi-catch
{
    throw new RuntimeException("failed", e);   // preserve the cause
}
```

- The multi-catch parameter is implicitly `final`, and the alternatives cannot be related by subclassing.

### try-with-resources

```java
try (BufferedReader reader = Files.newBufferedReader(path))
{
    String line = reader.readLine();
}
```

- Any `AutoCloseable` resource is closed automatically, in reverse order.
- The resource variable is effectively final; Java 9+ also allows an existing effectively final variable.
- If both the body and `close()` throw, the close exception is **suppressed** and attached to the primary exception.

### throw and throws

```java
static int parse(String text) throws IllegalArgumentException
{
    if (text == null)
    {
        throw new IllegalArgumentException("text is null");
    }
    return Integer.parseInt(text);
}
```

- `throw` raises an exception; `throws` declares that a method may raise one.
- Checked exceptions must be declared or handled at every call site.

### Custom exceptions

```java
class InsufficientFundsException extends Exception
{
    InsufficientFundsException(String message)
    {
        super(message);
    }

    InsufficientFundsException(String message, Throwable cause)
    {
        super(message, cause);
    }
}
```

- Extend `Exception` for a checked exception, `RuntimeException` for an unchecked one.
- Provide a message constructor and a message + cause constructor.
- Catch, log, or rethrow deliberately; do not silently swallow exceptions.
- `printStackTrace()` is for debugging; use a logger in applications.
- Validate arguments early with `Objects.requireNonNull` or explicit checks (`IllegalArgumentException`).

| Exception | Meaning |
|---|---|
| `NullPointerException` | Method/field access on `null` |
| `ArrayIndexOutOfBoundsException` | Index outside `0..length-1` |
| `StringIndexOutOfBoundsException` | Bad string index |
| `ClassCastException` | Invalid downcast |
| `NumberFormatException` | Bad numeric string (extends `IllegalArgumentException`) |
| `IllegalArgumentException` | Invalid argument |
| `IllegalStateException` | Object is in the wrong state |
| `ArithmeticException` | Integer divide by zero |
| `ConcurrentModificationException` | Collection changed during iteration |
| `UnsupportedOperationException` | Immutable collection modified |

> <mark>**Remember:** Catch specific exceptions. Use try-with-resources for cleanup.</mark>

---

## <mark>26. Lambdas and functional interfaces</mark>

> **<mark>Key idea:</mark>** A lambda is a short function. In Java it must match a functional interface: an interface with exactly one abstract method.

```java
@FunctionalInterface
interface MathOp
{
    int apply(int a, int b);
}

MathOp add = (a, b) -> a + b;
MathOp square = x -> x * x;
MathOp printer = (a, b) ->
{
    System.out.println(a + ", " + b);
    return a + b;
};
```

- A functional interface has exactly one abstract method. Default, static, and `Object` methods do not count.
- Lambda forms: `() -> expr`, `x -> expr`, `(x, y) -> expr`, `(int x, int y) -> { ... }`.
- Parameter types are optional; the compiler infers them from the target type.
- A block body needs `return` if the functional method returns a value.
- Lambdas can capture local variables only if they are effectively final.
- Inside a lambda, `this` refers to the enclosing object, unlike an anonymous class.

### Built-in functional interfaces (`java.util.function`)

| Interface | Method | Meaning |
|---|---|---|
| `Function<T,R>` | `R apply(T)` | Transform |
| `BiFunction<T,U,R>` | `R apply(T,U)` | Transform two inputs |
| `UnaryOperator<T>` | `T apply(T)` | Transform same type |
| `BinaryOperator<T>` | `T apply(T,T)` | Combine same type |
| `Predicate<T>` | `boolean test(T)` | Test |
| `Consumer<T>` | `void accept(T)` | Consume |
| `Supplier<T>` | `T get()` | Supply |
| `Runnable` | `void run()` | Run without result |
| `Callable<V>` | `V call() throws Exception` | Run with result |
| `Comparator<T>` | `int compare(T,T)` | Ordering |

### Method references

```java
Function<String, Integer> length = String::length;       // instance method
Consumer<String> print = System.out::println;            // bound instance method
Function<String, Integer> parse = Integer::parseInt;     // static method
Supplier<ArrayList<String>> make = ArrayList::new;       // constructor
```

- `Type::staticMethod`
- `object::instanceMethod`
- `Type::instanceMethod` (first parameter becomes the receiver)
- `Type::new` or `Type[]::new`

### Composition

```java
Predicate<String> notBlank = s -> !s.isBlank();
Predicate<String> shortWord = s -> s.length() < 10;
Predicate<String> valid = notBlank.and(shortWord);

Function<String, String> trimUpper = String::trim;
trimUpper = trimUpper.andThen(String::toUpperCase);
```

- `Predicate`: `and`, `or`, `negate`.
- `Function`: `compose`, `andThen`.
- `Comparator`: `comparing`, `thenComparing`, `reversed`, `naturalOrder`, `reverseOrder`.

```java
people.sort(Comparator.comparing(Person::getName)
                      .thenComparingInt(Person::getAge)
                      .reversed());
```

- A lambda cannot throw a checked exception unless the functional interface declares it; use `Callable` or wrap it.
- Lambdas are not serializable by default; avoid relying on that.
- Prefer a method reference when it is clearer than a lambda.

> <mark>**Remember:** A lambda implements a functional interface.</mark>

---

## <mark>27. Streams and Optional</mark>

> **<mark>Key idea:</mark>** A stream is a pipeline for processing a collection. You describe the steps — filter, transform, sort — and a final operation runs them.

```java
List<String> names = List.of("Ada", "Linus", "Grace", "Alan");

List<String> result = names.stream()
    .filter(n -> n.length() > 3)
    .map(String::toUpperCase)
    .sorted()
    .collect(Collectors.toList());
```

![Stream pipeline: source, lazy intermediate operations, terminal operation](assets/stream-pipeline.svg)

*Figure 7 — Intermediate operations are lazy; the terminal operation runs the whole pipeline.*

A stream pipeline has three parts:

1. **Source** — collection, array, file, range, generator.
2. **Intermediate operations** — lazy; return a new stream.
3. **Terminal operation** — triggers the work and produces a result or side effect.

| Operation | Type | Purpose |
|---|---|---|
| `filter(Predicate)` | Intermediate | Keep matching elements |
| `map(Function)` | Intermediate | Transform each element |
| `flatMap(Function)` | Intermediate | Replace each element with a stream and flatten |
| `distinct()` | Intermediate | Remove duplicates using `equals` |
| `sorted()` / `sorted(Comparator)` | Intermediate | Sort |
| `limit(n)` / `skip(n)` | Intermediate | Truncate / skip |
| `takeWhile` / `dropWhile` | Intermediate | Take/drop while predicate holds (Java 9+) |
| `peek(Consumer)` | Intermediate | Debugging side effect; avoid in production logic |
| `collect(Collector)` | Terminal | Gather into a collection, map, or string |
| `toList()` | Terminal | Unmodifiable list (Java 16+) |
| `forEach(Consumer)` | Terminal | Perform an action |
| `reduce(...)` | Terminal | Combine into one value |
| `count()` | Terminal | Number of elements |
| `anyMatch` / `allMatch` / `noneMatch` | Terminal | Boolean tests; short-circuit |
| `findFirst` / `findAny` | Terminal | `Optional` result |
| `min` / `max` | Terminal | Extreme value |

```java
int total = List.of(1, 2, 3, 4).stream()
    .filter(n -> n % 2 == 0)
    .mapToInt(Integer::intValue)
    .sum();                       // 6

Map<Integer, List<String>> byLength = names.stream()
    .collect(Collectors.groupingBy(String::length));

String joined = names.stream()
    .collect(Collectors.joining(", ", "[", "]"));

Map<Boolean, List<String>> split = names.stream()
    .collect(Collectors.partitioningBy(n -> n.length() > 3));
```

- Streams are **lazy**: nothing runs until a terminal operation is called.
- A stream can be consumed only once; reuse throws `IllegalStateException`.
- Streams do not modify the source; they produce a new result.
- `mapToInt`, `mapToLong`, and `mapToDouble` avoid boxing and provide `sum`, `average`, `min`, `max`, and `summaryStatistics`.
- `IntStream.range(1, 5)` is 1–4; `rangeClosed(1, 5)` is 1–5.
- `Collectors.toMap` throws on duplicate keys unless you pass a merge function.
- `parallelStream()` uses the common ForkJoinPool. Use it only for CPU-heavy, stateless, thread-safe work — and measure.
- Avoid side effects in `map`/`filter`; use `forEach` only for final actions.

### Optional

```java
Optional<String> maybe = names.stream()
    .filter(n -> n.startsWith("Z"))
    .findFirst();

maybe.isPresent();                       // false
maybe.isEmpty();                         // true (Java 11+)
maybe.orElse("none");                    // "none"
maybe.orElseGet(() -> "none");           // lazy supplier
maybe.orElseThrow(() -> new IllegalStateException("missing"));
maybe.ifPresent(System.out::println);
maybe.map(String::length).orElse(0);
```

- `Optional<T>` represents a value that may be absent — a return type, not a replacement for every null.
- `Optional.of(value)` throws if `value` is `null`; use `Optional.ofNullable(value)` for nullable input; `Optional.empty()` for none.
- `orElse` evaluates its argument eagerly; `orElseGet` calls the supplier only when empty.
- Avoid `get()` unless presence is already guaranteed; prefer `orElseThrow`.
- `Optional` is not meant for fields, method parameters, or collection elements; return it instead.
- `ifPresentOrElse` (Java 9+) handles both branches.
- `OptionalInt`, `OptionalLong`, and `OptionalDouble` avoid boxing for primitives.

> <mark>**Remember:** Streams are lazy and single-use.</mark>

---

## <mark>28. Switch expressions and pattern matching</mark>

> **<mark>Key idea:</mark>** A switch expression returns a value and must cover every case. Pattern matching lets you test a type and bind a variable in one step.

A switch **expression** returns a value and must be exhaustive:

```java
String size = switch (code)
{
    case 1, 2, 3 -> "small";
    case 4, 5 -> "medium";
    default -> "large";
};
```

- Arrow labels do not fall through; `break` is unnecessary.
- A switch expression must produce a value on every path: include `default`, cover every enum constant, or cover every permitted subtype of a sealed type.
- Use `yield` to return a value from a block arm:

```java
int length = switch (text)
{
    case null -> 0;                  // Java 21
    case "a" -> 1;
    default ->
    {
        int n = text.length();
        yield n;
    }
};
```

- Without a `case null`, a switch on `null` throws `NullPointerException`.
- `case 1, 2, 3 ->` groups labels.
- A switch **statement** may use arrow labels without being exhaustive; a switch **expression** may not.

### Pattern matching for `instanceof` (Java 16+)

```java
if (obj instanceof String s && !s.isBlank())
{
    System.out.println(s.length());   // s is in scope here
}
```

- The pattern variable is in scope only where the match is guaranteed.
- After `if (!(obj instanceof String s)) return;`, `s` is in scope for the rest of the method.
- This removes the explicit cast: `((String) obj).length()` becomes `s.length()`.

### Pattern matching for `switch` (Java 21)

```java
static String describe(Object obj)
{
    return switch (obj)
    {
        case Integer i when i > 0 -> "positive int " + i;
        case Integer i -> "int " + i;
        case String s -> "string " + s;
        case Point(int x, int y) -> "point " + x + "," + y;
        case null -> "null";
        default -> "other";
    };
}
```

- A **type pattern** `Type name` matches and binds in one step.
- A **record pattern** `Point(int x, int y)` deconstructs a record (Java 21).
- A **guard** uses `when`, not `if`: `case Integer i when i > 0 ->`.
- Order matters: a more specific pattern must come before a broader one, or the compiler reports an unreachable case.
- Sealed hierarchies plus pattern switches give exhaustiveness checking without a `default`.
- Pattern variables are scoped to the arm or the true branch.

> Switch expressions and `instanceof` patterns are standard in Java 17. Pattern switches, record patterns, `case null`, and `when` guards are standard in Java 21.

> <mark>**Remember:** A switch expression must cover every case.</mark>

---

## <mark>29. Input, output, and date-time</mark>

> **<mark>Key idea:</mark>** `System.out` writes output; `Scanner` reads input; `Files` handles files; `java.time` handles dates.

### Console output

```java
System.out.print("no newline");
System.out.println("newline");
System.out.printf("%s is %d years old%n", "Ada", 36);
System.err.println("error message");
```

| Format | Meaning |
|---|---|
| `%s` | String |
| `%d` | Integer |
| `%f` / `%.2f` | Decimal / two decimal places |
| `%b` | Boolean |
| `%c` | Character |
| `%x` / `%o` | Hexadecimal / octal |
| `%e` | Scientific notation |
| `%n` | Platform newline |
| `%10s` / `%-10s` / `%05d` | Width, left alignment, zero padding |

### Scanner

```java
Scanner sc = new Scanner(System.in);

System.out.print("Age: ");
int age = sc.nextInt();

sc.nextLine();             // consume the newline left by nextInt()
String name = sc.nextLine();
```

- `next()` reads one word; `nextLine()` reads the rest of the line.
- `nextInt()` does not consume the trailing newline; the following `nextLine()` can return an empty string.
- Use `hasNextInt()` before `nextInt()` when input is untrusted.
- `Scanner` uses the default locale; call `useLocale(Locale.US)` for dot decimal separators.
- Closing a `Scanner` on `System.in` closes the underlying stream; usually leave it open.

### Buffered input

```java
try (BufferedReader br = new BufferedReader(new InputStreamReader(System.in)))
{
    String line;
    while ((line = br.readLine()) != null)
    {
        System.out.println(line);
    }
}
```

`readLine()` returns `null` at end of input.

### Files and paths

```java
Path path = Path.of("data.txt");

Files.writeString(path, "hello\n");                 // create/truncate, UTF-8
String content = Files.readString(path);
List<String> lines = Files.readAllLines(path);

try (Stream<String> stream = Files.lines(path))
{
    stream.filter(s -> !s.isBlank()).forEach(System.out::println);
}

Files.createDirectories(Path.of("out"));
Files.copy(source, target, StandardCopyOption.REPLACE_EXISTING);
Files.deleteIfExists(path);
```

- `Path` and `Files` (java.nio.file) are the modern replacements for `java.io.File`.
- `Files.lines` returns a stream that must be closed.
- Specify `StandardCharsets.UTF_8` when encoding matters.
- Use try-with-resources for readers, writers, streams, and channels.
- `System.console().readPassword()` reads a password without echoing when a console is attached.

### Date and time (`java.time`)

```java
LocalDate today = LocalDate.now();
LocalDate date = LocalDate.of(2026, 11, 25);
LocalDateTime now = LocalDateTime.now();
Instant instant = Instant.now();

LocalDate nextWeek = today.plusWeeks(1);
Period period = Period.between(date, today);       // date-based
Duration duration = Duration.between(start, end);  // time-based

DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");
String formatted = date.format(formatter);
LocalDate parsed = LocalDate.parse("25/11/2026", formatter);
```

- `java.time` types are immutable and thread-safe.
- `LocalDate`/`LocalTime`/`LocalDateTime` have no time zone; `ZonedDateTime` and `OffsetDateTime` do.
- `Instant` is a UTC timestamp; `Instant.now().toEpochMilli()` works with legacy APIs.
- `Period` is years/months/days; `Duration` is hours/minutes/seconds.
- Avoid `java.util.Date`, `Calendar`, and `SimpleDateFormat` in new code; they are mutable and not thread-safe.
- `ChronoUnit.DAYS.between(a, b)` is handy for a simple difference.

> <mark>**Remember:** Use `java.time` and `java.nio.file`, not the legacy classes.</mark>

---

## <mark>30. Concurrency basics</mark>

> **<mark>Key idea:</mark>** A thread is an independent path through your code. Concurrency is powerful, but shared mutable state needs coordination.

```java
Thread worker = new Thread(() ->
{
    System.out.println("running on " + Thread.currentThread().getName());
});
worker.start();       // starts a new thread
worker.join();        // wait for it (throws InterruptedException)
```

```mermaid
stateDiagram-v2
    [*] --> New: new Thread(...)
    New --> Runnable: start()
    Runnable --> Running: scheduler picks it
    Running --> Runnable: time slice ends
    Running --> Waiting: sleep / wait / join
    Waiting --> Runnable: timeout / notify / interrupt
    Running --> Terminated: run() returns
    Terminated --> [*]
```

- `start()` creates a new thread; calling `run()` directly executes on the current thread.
- Prefer `Runnable` or `Callable` over extending `Thread`.
- `Thread.sleep(ms)` throws `InterruptedException`; restore the interrupt flag if you catch it and cannot propagate.
- `interrupt()` requests cancellation; blocking methods may throw `InterruptedException`.
- Daemon threads do not keep the JVM alive: `thread.setDaemon(true)` before `start()`.
- A `Callable<V>` can return a value and throw checked exceptions; `Runnable` cannot.

### Shared state and synchronization

```java
class Counter
{
    private int count;

    synchronized void increment()
    {
        count++;
    }

    synchronized int get()
    {
        return count;
    }
}
```

- A race condition occurs when threads read/modify shared state without coordination.
- `synchronized` provides mutual exclusion and visibility; a static synchronized method locks the class object.
- `volatile` guarantees visibility but not atomicity; `count++` is not atomic.
- `AtomicInteger` provides atomic operations without explicit locks:

```java
AtomicInteger count = new AtomicInteger();
count.incrementAndGet();
```

- Immutable objects and thread confinement avoid many synchronization problems.
- Avoid deadlock by locking in a consistent order and keeping lock scopes small.
- `wait()`, `notify()`, and `notifyAll()` must be called while holding the object's monitor; prefer higher-level utilities.

### Executors

```java
ExecutorService pool = Executors.newFixedThreadPool(4);

Future<Integer> future = pool.submit(() -> 42);
int result = future.get();        // blocks; throws InterruptedException or ExecutionException

pool.shutdown();                  // no new tasks; running tasks finish
```

- `shutdown()` stops accepting tasks; `shutdownNow()` also interrupts running tasks.
- `Future.get()` throws `InterruptedException`, `ExecutionException`, or `TimeoutException` (with a timeout).
- `Executors.newVirtualThreadPerTaskExecutor()` (Java 21) creates a virtual thread per task; virtual threads are cheap for blocking I/O.
- `CompletableFuture` composes asynchronous work: `supplyAsync`, `thenApply`, `thenCompose`, `thenCombine`, `exceptionally`, `handle`, `allOf`, `anyOf`.
- Use `ConcurrentHashMap`, `CopyOnWriteArrayList`, and `BlockingQueue` implementations instead of manually synchronizing collections.
- Never use `Thread.stop`, `suspend`, or `resume`; they are unsafe and deprecated.

```java
try (ExecutorService pool = Executors.newVirtualThreadPerTaskExecutor())
{
    Future<String> f = pool.submit(() -> "done");
    System.out.println(f.get());
}
```

`ExecutorService` is `AutoCloseable` from Java 19+, so try-with-resources shuts it down automatically.

> <mark>**Remember:** Shared mutable state needs synchronization.</mark>

---

## <mark>31. Annotations, assertions, and keywords</mark>

> **<mark>Key idea:</mark>** Annotations are metadata. They do not change behavior unless a framework or the compiler reads them.

### Common annotations

```java
@Override
public String toString() { /* ... */ }

@Deprecated(since = "17", forRemoval = true)
public void oldMethod() { }

@SuppressWarnings("unchecked")
List<String> list = (List<String>) raw;

@FunctionalInterface
interface Action
{
    void run();
}

@SafeVarargs
static <T> List<T> of(T... values)
{
    return List.of(values);
}
```

- `@Override` asks the compiler to verify that a method really overrides a superclass or interface method.
- `@Deprecated` marks an API as discouraged; `since` and `forRemoval` document the timeline.
- `@SuppressWarnings` suppresses a specific compiler warning; keep the scope as small as possible.
- `@FunctionalInterface` enforces the single-abstract-method rule.
- `@SafeVarargs` suppresses heap-pollution warnings on generic varargs methods (static, final, or private).

### Custom annotations

```java
@interface Author
{
    String name();
    int year() default 2026;
}

@Author(name = "Ada", year = 2026)
class Book
{
}
```

- `@interface` declares an annotation type; elements look like methods.
- An annotation with no elements is a marker annotation.
- Meta-annotations configure annotations:
  - `@Retention(RetentionPolicy.RUNTIME)` — choices are `SOURCE`, `CLASS`, and `RUNTIME`; default is `CLASS`, and reflection needs `RUNTIME`.
  - `@Target(ElementType.METHOD)` — where it may be applied; default is most declarations.
  - `@Documented`, `@Inherited`, `@Repeatable`.
- Annotations do not change behavior by themselves; frameworks or reflection must read them.

### Assertions

```java
assert count >= 0 : "count must be non-negative";
```

- Assertions are disabled by default; enable with `java -ea Main`.
- A failed assertion throws `AssertionError`.
- Use assertions for programmer invariants, not for validating user input or public API arguments.

### Keyword groups

| Group | Keywords |
|---|---|
| Access | `public` `protected` `private` |
| Classes and objects | `class` `interface` `enum` `record` `extends` `implements` `new` `this` `super` `instanceof` |
| Modifiers | `abstract` `static` `final` `sealed` `non-sealed` `synchronized` `volatile` `transient` `native` `strictfp` `default` |
| Control flow | `if` `else` `switch` `case` `while` `do` `for` `break` `continue` `return` `yield` `throw` `throws` `try` `catch` `finally` |
| Assertions | `assert` |
| Types and values | `byte` `short` `int` `long` `float` `double` `char` `boolean` `void` `var` `true` `false` `null` |
| Packages and modules | `package` `import` `module` `requires` `exports` `opens` `uses` `provides` `with` `to` `transitive` |
| Reserved but unused | `const` `goto` |

- `var`, `record`, `sealed`, `non-sealed`, `permits`, `yield`, `when`, and module words are **contextual** keywords: they are keywords only in specific positions, so they can still be used as identifiers elsewhere.
- A lone `_` is a reserved identifier since Java 9; it cannot be used as a variable name.
- `strictfp` has had no effect since Java 17; floating-point evaluation is always strict.
- `native` declares a method implemented in platform-specific code (JNI); it has no Java body.
- `transient` excludes a field from default serialization.
- `volatile` guarantees visibility of writes across threads but not atomicity.
- `synchronized` provides mutual exclusion and visibility.
- `assert` is a statement, not a method.

> <mark>**Remember:** Annotations are metadata. They do nothing by themselves.</mark>

---

## <mark>32. Common errors</mark>

These are the mistakes you are most likely to make in your first weeks. The error message is on the left; the mental fix is on the right.

| Error or surprise | Why it happens | Fix |
|---|---|---|
| `'javac' is not recognized` | The JDK is missing or not on `PATH` | Install JDK 17+, set `JAVA_HOME`, add its `bin` directory to `PATH` |
| `class X is public, should be declared in a file named X.java` | File name does not match the public class | Rename the file |
| `variable x might not have been initialized` | Local variables have no default | Assign a value before use |
| `int cannot be dereferenced` | You called a method on a primitive | Use the wrapper (`Integer`) or the correct method |
| `non-static variable ... cannot be referenced from a static context` | `main` is static; it has no object | Make the member static or create an object |
| `incompatible types: String cannot be converted to int` | Java is statically typed | Parse with `Integer.parseInt` |
| `ArrayIndexOutOfBoundsException` | No negative indexing; valid range is `0..length-1` | Check the index |
| `NullPointerException` | `null` has no methods | Check for `null` or use `Optional` |
| `a == b` is false for equal strings | `==` compares references | Use `.equals()` |
| `Integer a = 1000, b = 1000; a == b` is false | Autoboxing cache | Use `.equals()` or unbox |
| `UnsupportedOperationException` | `List.of` / `Arrays.asList` is immutable or fixed-size | Use `new ArrayList<>(...)` |
| `ConcurrentModificationException` | A collection changed during iteration | Use `Iterator.remove` or `removeIf` |
| `5 / 2` is `2` | Integer division | Cast to `double` |
| `-5 / 2` is `-2`, not `-3` | Java truncates toward zero | Use `Math.floorDiv` for floor division |
| `switch` falls through | Missing `break` | Use arrow syntax |
| `ClassCastException` | Invalid downcast | Guard with `instanceof` |
| `unreported exception IOException; must be caught or declared` | Checked exception | Catch it or add `throws` |
| `cannot find symbol` | Typo, missing import, or wrong scope | Check spelling and imports |
| `possible lossy conversion from double to int` | Narrowing needs a cast | Add `(int)` |
| `non-static class ... cannot be referenced` | An inner class needs an outer instance | Make it `static` or use `outer.new Inner()` |
| `local variables referenced from a lambda must be final or effectively final` | A captured variable was reassigned | Use a final copy |
| `stream has already been operated upon or closed` | Streams are single-use | Create a new stream |
| `non-static method ... cannot be referenced from a static context` | No object exists | Make the method static or create an instance |

**The five-second checklist**

1. Does the file name match the public class?
2. Did you initialize every local variable?
3. Are you comparing objects with `.equals()`?
4. Are you catching or declaring every checked exception?
5. Did you run `javac` after the last edit?

---

## <mark>33. Glossary</mark>

| Term | Meaning |
|---|---|
| **JDK** | Java Development Kit: compiler, JRE, and tools |
| **JRE** | Java Runtime Environment: JVM plus core libraries |
| **JVM** | Java Virtual Machine: executes bytecode |
| **Bytecode** | Portable instructions in a `.class` file |
| **Compile time** | When `javac` checks types and syntax |
| **Runtime** | When the program actually runs |
| **Primitive** | A small built-in value type (`int`, `double`, ...) |
| **Reference** | A value that points to an object |
| **Wrapper** | An object form of a primitive (`Integer`, `Double`) |
| **Autoboxing** | Automatic primitive ↔ wrapper conversion |
| **Object** | An instance of a class |
| **Field** | A variable that belongs to an object or class |
| **Method** | A function that belongs to a class or object |
| **Constructor** | Code that initializes a new object |
| **`this`** | A reference to the current object |
| **`static`** | Belongs to the class, not an instance |
| **`final`** | Assigned once; cannot be overridden or extended |
| **Package** | A namespace for related classes |
| **Classpath** | Where the JVM looks for classes and JARs |
| **Interface** | A contract of methods a class promises to provide |
| **Abstract class** | A partial class that cannot be instantiated |
| **Enum** | A fixed set of named constants |
| **Record** | A compact immutable data class |
| **Generic** | A type parameterized by another type |
| **Type erasure** | Generic type arguments are removed at runtime |
| **Collection** | A container for many objects |
| **Stream** | A lazy pipeline over data |
| **Lambda** | A short anonymous function |
| **Functional interface** | An interface with one abstract method |
| **Checked exception** | An exception the compiler forces you to handle |
| **Unchecked exception** | A runtime exception; catching is optional |
| **`null`** | “No object” |
| **Stack** | Per-thread memory for frames and local variables |
| **Heap** | Shared memory where objects live |
| **Garbage collection** | Automatic reclamation of unreachable objects |
| **Immutable** | Cannot be changed after creation |
| **Overload** | Same method name, different parameters |
| **Override** | Replace an inherited method |
| **Varargs** | A variable number of arguments (`int...`) |
| **Annotation** | Metadata attached to code |
| **JAR** | A zip archive of class files and resources |
| **Maven / Gradle** | Build and dependency tools |

---

## <mark>Key takeaways</mark>

- **Compile and run:** `javac` compiles source to bytecode; `java` runs it. A public class must match its file name.
- **Static typing:** declare types and initialize locals; widening is automatic, narrowing needs a cast.
- **Assignment:** `n++` returns the old value; `++n` returns the new value.
- **Equality:** `==` compares primitives or references; use `.equals()` for object contents.
- **Arrays and strings:** arrays are fixed-size; strings are immutable; use `StringBuilder` for repeated concatenation.
- **Pass-by-value:** primitives are copied; object references are copied, but the object itself is shared.
- **Objects:** encapsulate fields, initialize in constructors, and override `equals`/`hashCode`/`toString` together.
- **`static` and `final`:** `static` belongs to the class; `final` prevents reassignment, overriding, or extension.
- **Design:** prefer interfaces and composition over deep inheritance.
- **Data types:** use enums for fixed sets, records for immutable data, and wrappers only when an object type is required.
- **Generics and collections:** generics give compile-time safety; keys need consistent `equals` and `hashCode`.
- **Exceptions:** handle checked exceptions or declare them; use try-with-resources for closeable resources.
- **Lambdas and streams:** lambdas implement functional interfaces; streams are lazy and single-use; use `Optional` mainly for return values.
- **Modern switch:** switch expressions are exhaustive; pattern matching removes casts and boilerplate.
- **Standard APIs:** use `java.time`, `java.nio.file`, and `java.util.concurrent`.
- **Compile often:** a compile error is cheaper than a runtime surprise.
