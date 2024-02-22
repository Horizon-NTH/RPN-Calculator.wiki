

## Objective of the Project

The objective of this project is to create an RPN calculator in ARM. We will see how our code works, but first, we will see how mathematical expressions should be encoded to be used by our calculator. Our calculator works with a wide range of operators and for both integers and floats.

## Overall Operation of the Code

1. We read from the calculation memory until we find a separator `[SPACE]`.
2. If the read element is a number, we convert it from ASCII encoding to an integer value or a decimal for floats. But if it's an operator or a function, we process it.
3. We repeat this process until the read element is `=`, indicating the end of the calculation.

## Storage of Expressions

All characters will be encoded in memory according to the ASCII table.

### List of Usable Characters and Their Functions

[The table was provided in French. Would you like me to translate it to English?]

### Example Encoding of Some Expressions

[The examples were provided in French. Would you like me to translate them to English?]

Sure, I'll provide the translation of the table and examples.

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

### Example Encoding of Some Expressions

The following examples are taken from the 13 unit tests present in the calculator's code.

#### Unit Test 1: 13 + 4

| Memory | 0x31 | 0x33 | 0x20 | 0x34 | 0x20 | 0x2B | 0x20 | 0x3D | 0x20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Representation | 1 | 3 | [SPACE] | 4 | [SPACE] | + | [SPACE] | = | [SPACE] |

```assembly
unit_test_1 ASSIGN8 0x31, 0x33, 0x20, 0x34, 0x20, 0x2B, 0x20, 0x3D, 0x20
```

#### Unit Test 2: 328 + 42 - 2

| Memory | 0x33 | 0x32 | 0x38 | 0x20 | 0x34 | 0x32 | 0x20 | 0x2B | 0x20 | 0x32 | 0x20 | 0x2D | 0x20 | 0x3D | 0x20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Representation | 3 | 2 | 8 | [SPACE] | 4 | 2 | [SPACE] | + | [SPACE] | 2 | [SPACE] | - | [SPACE] | = | [SPACE] |

```assembly
unit_test_2 ASSIGN8 0x33, 0x32, 0x38, 0x20, 0x34, 0x32, 0x20, 0x2B, 0x20, 0x32, 0x20, 0x2D, 0x20, 0x3D, 0x20
```

[The rest of the examples were not provided in the original text.]