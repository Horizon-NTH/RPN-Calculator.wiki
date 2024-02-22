![RPN calculator Logo](https://github.com/Horizon-NTH/RPN-Calculator/blob/master/assets/rpn_calculator.png)

# Introduction

An RPN calculator programmed in [ARM7TDMI](https://en.wikipedia.org/wiki/ARM7#ARM7TDMI) Assembly. It supports numerous operators and also incorporates [floating-point arithmetic](https://en.wikipedia.org/wiki/Floating-point_arithmetic), utilizing the [IEEE 754](https://en.wikipedia.org/wiki/IEEE_754) standard.

> If you haven't already installed the calculator, please refer to the [installation guide](https://github.com/Horizon-NTH/RPN-Calculator#readme) in the main repository.

The objective of this project was to create an RPN calculator in ARM. We will see how our code works, but before, we will see how mathematical expressions should be encoded to be used by our calculator.

# Table of Contents

- [Storage of Expressions](#storage-of-expressions)
- [Examples](#examples)
- [Overall Operation of the Code](#overall-operation-of-the-code)

## [Storage of Expressions](#table-of-contents)

All characters will be encoded in memory according to the ASCII table.

![ASCII-Table](https://github.com/dginhac/esirem-archi/raw/main/images/ASCII-Table.png)

### List of Usable Characters and Their Functions

| Element | Representation | Hex Code | Usage |
| --- | --- | --- | --- |
| 0 | 0 | 0x30 | Number |
| 1 | 1 | 0x31 | Number |
| 2 | 2 | 0x32 | Number |
| 3 | 3 | 0x33 | Number |
| 4 | 4 | 0x34 | Number |
| 5 | 5 | 0x35 | Number |
| 6 | 6 | 0x36 | Number |
| 7 | 7 | 0x37 | Number |
| 8 | 8 | 0x38 | Number |
| 9 | 9 | 0x39 | Number |
| Addition | + | 0x2B | Operator or prefix to indicate a positive number |
| Subtraction | - | 0x2D | Operator or prefix to make a number negative |
| Multiplication | * | 0x2A | Operator |
| Division | / | 0x2F | Operator: integer division quotient for integers and division for floats |
| Modulo | % | 0x25 | Operator: remainder of integer division. The remainder is always positive |
| Power | ** | 0x2A2A | Operator |
| Increment | ++ | 0x2B2B | Operator or prefix |
| Decrement | -- | 0x2D2D | Operator or prefix |
| Binary AND | & | 0x26 | Binary operator |
| Logical AND | && | 0x2626 | Logical operator |
| Binary OR | \| | 0x7C | Binary operator |
| Logical OR | \|\| | 0x7C7C | Logical operator |
| XOR | ^ | 0x5E | Binary operator |
| One's complement | ~ | 0x7E | Binary operator |
| Logical NOT | ! | 0x21 | Logical operator |
| Left shift | << | 0x3C3C | Binary operator |
| Right shift | >> | 0x3E3E | Binary operator |
| Equality | == | 0x3D3D | Relational operator |
| Inequality | != | 0x213D | Relational operator |
| Greater than | > | 0x3E | Relational operator |
| Less than | < | 0x3C | Relational operator |
| Greater than or equal | >= | 0x3E3D | Relational operator |
| Less than or equal | <= | 0x3C3D | Relational operator |
| Absolute value | abs | 0x616273 | Function |
| Hexadecimal value | # | 0x23 | Suffix to indicate that the following hexadecimal values do not represent an ASCII character but a value |
| IEEE 754 value | @ | 0x40 | Suffix to indicate that the following hexadecimal values do not represent an ASCII character but a number in IEEE 754 format |
| Float value | . | 0x2E | Usable anywhere in the number to indicate a floating-point number |
| End of element | [SPACE] | 0x20 | Separator |
| End of calculation | = | 0x3D | End of calculation |

## [Examples](#table-of-contents)

The following examples are taken from the 13 unit tests present in the calculator's code.

### 13 + 4

| Memory | 0x31 | 0x33 | 0x20 | 0x34 | 0x20 | 0x2B | 0x20 | 0x3D | 0x20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Representation | 1 | 3 | [SPACE] | 4 | [SPACE] | + | [SPACE] | = | [SPACE] |

```asm
unit_test_1 ASSIGN8 0x31, 0x33, 0x20, 0x34, 0x20, 0x2B, 0x20, 0x3D, 0x20
```

### 328 + 42 - 2

| Memory | 0x33 | 0x32 | 0x38 | 0x20 | 0x34 | 0x32 | 0x20 | 0x2B | 0x20 | 0x32 | 0x20 | 0x2D | 0x20 | 0x3D | 0x20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Representation | 3 | 2 | 8 | [SPACE] | 4 | 2 | [SPACE] | + | [SPACE] | 2 | [SPACE] | - | [SPACE] | = | [SPACE] |

```asm
unit_test_2 ASSIGN8 0x33, 0x32, 0x38, 0x20, 0x34, 0x32, 0x20, 0x2B, 0x20, 0x32, 0x20, 0x2D, 0x20, 0x3D, 0x20
```

### (3 + 4) * 2

| Memory | 0x33 | 0x20 | 0x34 | 0x20 | 0x2B | 0x20 | 0x32 | 0x20 | 0x2A | 0x20 | 0x3D | 0x20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Representation | 3 | [SPACE] | 4 | [SPACE] | + | [SPACE] | 2 | [SPACE] | * | [SPACE] | = | [SPACE] |

```asm
unit_test_3 ASSIGN8 0x33, 0x20, 0x34, 0x20, 0x2B, 0x20, 0x32, 0x20, 0x2A, 0x20, 0x3D, 0x20
```

### (3 + 4) * (5 + 6)

| Memory | 0x33 | 0x20 | 0x34 | 0x20 | 0x2B | 0x20 | 0x35 | 0x20 | 0x36 | 0x20 | 0x2B | 0x20 | 0x2A | 0x20 | 0x3D | 0x20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Representation | 3 | [SPACE] | 4 | [SPACE] | + | [SPACE] | 5 | [SPACE] | 6 | [SPACE] | + | [SPACE] | * | [SPACE] | = | [SPACE] |

```asm
unit_test_4 ASSIGN8 0x33, 0x20, 0x34, 0x20, 0x2B, 0x20, 0x35, 0x20, 0x36, 0x20, 0x2B, 0x20, 0x2A, 0x20, 0x3D, 0x20
```

### 543 + (-412 +4)

| Memory | 0x35 | 0x34 | 0x33 | 0x20 | 0x2D | 0x34 | 0x31 | 0x32 | 0x20 | 0x34 | 0x20 | 0x2B | 0x20 | 0x2B | 0x20 | 0x3D | 0x20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Representation | 5 | 4 | 3 | [SPACE] | - | 4 | 1 | 2 | [SPACE] | 4 | [SPACE] | + | [SPACE] | + | [SPACE] | = | [SPACE] |

```asm
unit_test_5 ASSIGN8 0x35, 0x34, 0x33, 0x20, 0x2D, 0x34, 0x31, 0x32, 0x20, 0x34, 0x20, 0x2B, 0x20, 0x2B, 0x20, 0x3D, 0x20
```

### (3\**2)**3

| Memory | 0x33 | 0x20 | 0x32 | 0x20 | 0x2A | 0x2A | 0x20 | 0x33 | 0x20 | 0x2A | 0x2A | 0x20 | 0x3D | 0x20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Representation | 3 | [SPACE] | 2 | [SPACE] | * | * | [SPACE] | 3 | [SPACE] | * | * | [SPACE] | = | [SPACE] |

```asm
unit_test_6 ASSIGN8 0x33, 0x20, 0x32, 0x20, 0x2A, 0x2A, 0x20, 0x33, 0x20, 0x2A, 0x2A, 0x20, 0x3D, 0x20
```

Voici le tableau pour toutes les données que vous avez fournies :

### ++(-2)**5

| Memory | 0x2D | 0x32 | 0x20 | 0x2B | 0x2B | 0x20 | 0x35 | 0x20 | 0x2A | 0x2A | 0x20 | 0x3D | 0x20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Representation | - | 2 | [SPACE] | + | + | [SPACE] | 5 | [SPACE] | * | * | [SPACE] | = | [SPACE] |

```asm
unit_test_7 ASSIGN8 0x2D, 0x32, 0x20, 0x2B, 0x2B, 0x20, 0x35, 0x20, 0x2A, 0x2A, 0x20, 0x3D, 0x20
```

### (1 << 4) >> 4

| Memory | 0x31 | 0x20 | 0x34 | 0x20 | 0x3C | 0x3C | 0x20 | 0x34 | 0x20 | 0x3E | 0x3E | 0x20 | 0x3D | 0x20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Representation | 1 | [SPACE] | 4 | [SPACE] | < | < | [SPACE] | 4 | [SPACE] | > | > | [SPACE] | = | [SPACE] |

```asm
unit_test_8 ASSIGN8 0x31, 0x20, 0x34, 0x20, 0x3C, 0x3C, 0x20, 0x34, 0x20, 0x3E, 0x3E, 0x20, 0x3D, 0x20
```

### 0xFF00 / 0x100

| Memory | 0xFF | 0x00 | 0x23 | 0x20 | 0x01 | 0x00 | 0x23 | 0x20 | 0x2F | 0x20 | 0x3D | 0x20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Representation | 255 | 0 | # | [SPACE] | 1 | 0 | # | [SPACE] | / | [SPACE] | = | [SPACE] |

```asm
unit_test_9 ASSIGN8 0xFF, 0x00, 0x23, 0x20, 0x1, 0x00, 0x23, 0x20, 0x2F, 0x20, 0x3D, 0x20
```

### 48.0 / 17 = 0.6666667

| Memory | 0x34 | 0x38 | 0x2E | 0x20 | 0x31 | 0x37 | 0x20 | 0x2F | 0x20 | 0x3D | 0x20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Representation | 4 | 8 | . | [SPACE] | 1 | 7 | [SPACE] | / | [SPACE] | = | [SPACE] |

```asm
unit_test_10 ASSIGN8 0x34, 0x38, 0x2E, 0x20, 0x31, 0x37, 0x20, 0x2F, 0x20, 0x3D, 0x20
```

### Inf * 0.0 = NaN

| Memory | 0x7F | 0x80 | 0x00 | 0x00 | 0x40 | 0x20 | 0x30 | 0x2E | 0x20 | 0x2A | 0x20 | 0x3D | 0x20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Representation | 127 | 128 | 0 | 0 | @ | [SPACE] | 0 | . | [SPACE] | * | [SPACE] | = | [SPACE] |

```asm
unit_test_11 ASSIGN8 0x7F, 0x80, 0x00, 0x00, 0x40, 0x20, 0x30, 0x2E, 0x20, 0x2A, 0x20, 0x3D, 0x20
```

### (-0.5314684 + -354613.38) / (-1.6843168 * 8.164351) = 25787.564

| Memory | 0x2D | 0x2E | 0x35 | 0x33 | 0x31 | 0x34 | 0x36 | 0x38 | 0x34 | 0x20 | 0x2D | 0x33 | 0x35 | 0x34 | 0x36 | 0x31 | 0x33 | 0x2E | 0x33 | 0x38 | 0x20 | 0x2B | 0x20 | 0x2D | 0x31 | 0x2E | 0x36 | 0x38 | 0x34 | 0x33 | 0x31 | 0x36 | 0x38 | 0x20 | 0x38 | 0x2E | 0x31 | 0x36 | 0x34 | 0x33 | 0x35 | 0x31 | 0x20 | 0x2A | 0x20 | 0x2F | 0x20 | 0x3D | 0x20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Representation | - | . | 5 | 3 | 1 | 4 | 6 | 8 | 4 | [SPACE] | - | 3 | 5 | 4 | 6 | 1 | 3 | . | 3 | 8 | [SPACE] | + | [SPACE] | - | 1 | . | 6 | 8 | 4 | 3 | 1 | 6 | 8 | [SPACE] | 8 | . | 1 | 6 | 4 | 3 | 5 | 1 | [SPACE] | * | [SPACE] | / | [SPACE] | = | [SPACE] |

```asm
unit_test_12 ASSIGN8 0x2D, 0x2E, 0x35, 0x33, 0x31, 0x34, 0x36, 0x38, 0x34, 0x20, 0x2D, 0x33, 0x35, 0x34, 0x36, 0x31, 0x33, 0x2E, 0x33, 0x38, 0x20, 0x2B, 0x20, 0x2D, 0x31, 0x2E, 0x36, 0x38, 0x34, 0x33, 0x31, 0x36, 0x38, 0x20, 0x38, 0x2E, 0x31, 0x36, 0x34, 0x33, 0x35, 0x31, 0x20, 0x2A, 0x20, 0x2F, 0x20, 0x3D, 0x20
```

## [Overall Operation of the Code](#table-of-contents)

1. We read from the calculation memory until we find a separator `[SPACE]`.
2. If the read element is a number, we convert it from ASCII encoding to an integer value or a decimal for floats. But if it's an operator or a function, we process it.
3. We repeat this process until the read element is `=`, indicating the end of the calculation.
