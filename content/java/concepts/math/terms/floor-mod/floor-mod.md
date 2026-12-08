---
Title: 'floorMod()'
Description: 'Returns the floor modulus of two integer values, so the result always takes the sign of the divisor.'
Subjects:
  - 'Computer Science'
  - 'Code Foundations'
Tags:
  - 'Java'
  - 'Math'
  - 'Methods'
CatalogContent:
  - 'learn-java'
  - 'paths/computer-science'
---

The **`Math.floorMod()`** method returns the floor modulus of two integers. Unlike the `%` operator, which takes the sign of the dividend, the result of `floorMod()` always has the same sign as the divisor. This makes it useful for wrapping values around a range, such as array indexes or clock arithmetic.

## Syntax

```pseudo
Math.floorMod(x, y)
```

**Parameters:**

- `x`: The dividend, an `int` or `long`.
- `y`: The divisor, an `int` or `long`. It must not be zero.

**Return value:**

Returns the floor modulus `x - (floorDiv(x, y) * y)`. If `y` is `0`, an `ArithmeticException` is thrown.

## Example

The following example compares `floorMod()` with the `%` operator:

```java
public class Main {
  public static void main(String[] args) {
    System.out.println(Math.floorMod(7, 3));
    System.out.println(Math.floorMod(-7, 3));
    System.out.println(Math.floorMod(7, -3));

    System.out.println(-7 % 3);
  }
}
```

The output of this code is:

```shell
1
2
-2
-1
```

For `-7` and `3`, `floorMod()` returns `2` because the result takes the sign of the divisor, while `%` returns `-1` because it takes the sign of the dividend.

## Codebyte Example

In this example, `floorMod()` wraps an index around the end of an array:

```codebyte/java
public class Main {
  public static void main(String[] args) {
    String[] days = {"Mon", "Tue", "Wed"};

    int index = -1;
    int wrapped = Math.floorMod(index, days.length);

    System.out.println(days[wrapped]);
  }
}
```
