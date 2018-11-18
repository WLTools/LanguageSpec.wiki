<style>
.compatibility:before {
    content: "\00BB";
    margin-right: 6px;
}
.compatibility {
    color: red;
}
</style>


# Number Representations

Wolfram Language has a curiously flexible syntax for number literals. We will build up a grammar for number literals from their constituent syntactic parts.

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Number Representations](#number-representations)
	- [Syntax](#syntax)
		- [The Sign of a Number Literal](#the-sign-of-a-number-literal)
		- [Digits](#digits)
		- [Numbers in a specified base](#numbers-in-a-specified-base)
			- [Examples](#examples)
			- [Non Examples](#non-examples)
		- [Specifying numeric precision and accuracy.](#specifying-numeric-precision-and-accuracy)
	- [Semantics](#semantics)
		- [Integers (`Integer`)](#integers-integer)
		- [Approximate Numbers (`Real`)](#approximate-numbers-real)

<!-- /TOC -->


## Syntax

### Signs in a Number Literal

The sign of a number, that is, whether the number is positive, zero, or negative, is manifestly intrinsic to the semantics of the number. However, a number's sign, when given explicitly, is treated syntactically as an operator. Indeed, there are several operators effecting the sign of a number: `Minus`, `UnaryPlus`, `PlusMinus`, and `MinusPlus`. These operators may even be nested arbitrarily, as in the expression `-+7`. Thus, treating a negative sign in, say, `-7` as an operator is syntactically the more consistent alternative. As a consequence, all number literals in Wolfram Language are necessarily nonnegative according to this spec.

The exception to this rule applies not to number literals but rather to the decorations on number literals: the precision, accuracy, and exponent all accept an optional `+` or `-`.

<span class="compatibility">Mathematica only accepts the ASCII `-` character in number literal forms. The Unicode character form `\:2212`, named character `\[Minus]`, and corresponding Unicode literal `−` (which renders identically to ASCII `-`) are not allowed within number literal forms.</span>

### Digits

The most basic component of any number is the digit. The decimal digits 0 through 9 are fundamental even within number forms expressed in bases other than 10.

```antlr
fragment
DIGIT: [0-9];
```

Wherever a number with a point is allowed to appear, either the digits to the left of the point or the right of the point may be ommitted, but not both. Note that numbers may begin with any number of leading zeros.

```antlr
fragment
DecimalNumber
	:	DIGIT+ '.' DIGIT* 	// We can omit numbers after the decimal point and not before, or...
	|	DIGIT* '.' DIGIT+ 	// ...before the decimal point and not after.
	| DIGIT+ // An integer, no (decimal) point.
	;
```

Note that a negative sign is not included in the definition of `DecimalNumber`.

### Numbers in a specified base

Wolfram Language also allows number literals in bases other than base 10, with letters<sup name="aletters" id="aletters">[1](#letters)</sup> acting as the digits for bases higher than 10, up to base 36.<sup name="amaxbase" id="amaxbase">[2](#maxbase)</sup> No distinction is made between lowercase and capital letters.

```antlr
fragment
DigitInAnyBase: DIGIT | [a-zA-Z];

fragment
NonDecimalNumber
    : DigitInAnyBase+ '.' DigitInAnyBase*  	// We can omit numbers after the decimal point and not before, or...
    | DigitInAnyBase* '.' DigitInAnyBase+  	// ...before the decimal point and not after.
    | DigitInAnyBase+  // An integer, no point.
    ;

fragment
NumberInBase: DIGIT+ '^^' NonDecimalNumber; // Additional constraints below.
```

We observe again that a negative sign is not included in these definitions.

The number preceding the `^^` [[pseudo-operator|Pseudo-operators]] specifies the base in which the following digit sequence is to be interpreted. The `NumberInBase` production must satisfy the following additional constraints:

1. The `^^` must be preceded by a base that is an integer between 2 and 36, itself expressed in base 10, though the base may have arbitrarily many leading zeros.
2. The `NonDecimalNumber` following `^^` may contain only digits compatible with the base. Thus a number in base *n* consists of digits corresponding to the decimal numbers 0 to *n* -1, and each digit greater than 9 is represented by a letter according to the following table.

```c
10  11  12  13  14  15  16  17  18  19  20  21  22  23  24  25  26  27  28  29  30  31  32  33  34  35
↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕
a   b   c   d   e   f   g   h   i   j   k   l   m   n   o   p   q   r   s   t   u   v   w   x   y   z
```

#### Examples

```mathematica
2^^101.101
(* 5.625 *)

35^^WolframLanguage
(* 135376476330464607218449 *)

16^^dead.Beef
(* 57005.7 *)
```

#### Non Examples

```mathematica
1^^0.00
(* $Failed *)

3.5^^12
(* Syntax::sntxf: "3.5^" cannot be followed by "^12". *)

6^^1972
(* General::digit: Digit at position 2 in 1972 is too large to be used in base 6. *)

99^^123abc
(* $Failed *)

10^^-30
(* Syntax::tsntxi: "10^^-35" is incomplete; more input is needed. *)
```

The output in the non examples above are those given by Mathematica v11.3.0. Implementations are encouraged to provide more consistently helpful error messages, especially for the last non example.

### Specifying numeric precision and accuracy.

Precision and accuracy are related concepts in Wolfram Language. See the section *Semantics* for a detailed discussion. A number literal may either specify a precision or an accuracy, but not both. A single backtick `` ` `` after a number specifies _machine precision_. A number followed by a single backtick and a `DecimalNumber` specifies a precision of `DecimalNumber`. A precision or accuracy specifier must appear before a scientific form multiplier.

```antlr
fragment
numberLiteralPrecision
	:	'`' (( '+' | '-')? DecimalNumber)? // Precision
	|	'``' ( '+' | '-')? DecimalNumber // Accuracy
	;
```

Note that if a sign is given for precision, it must be followed by a `DecimalNumber`.


#### Examples

```mathematica
123`
(* 123. *)

1.381`
(* 1.381 *)

16^^9fe.c3`7
(* 2558.76172 *)

3.0`+7
(* 3.000000 *)

3`7
(* 3.000000 *)

3.000000000000000000000`7
(* 3.000000 *)

3.000000000000000000`-7
(* 0. *)
```

#### Non Examples

```mathematica
16^^9fe.c3`\[Minus]7 (* Treated as subtraction. *)
(* 2551.76 *)

3.98``
(* Syntax::sntxf: "3.98" cannot be followed by "``". *)

2``\:22127 (* Differs in command line vs FE vs `ToExpression`. *)
(* 2 *)
(* Syntax::tsntxi: "2.\[Minus]7" is incomplete; more input is needed. *)

2``\[Minus]7 (* WARNING: Crashes command line interface leaving zombie kernel running at 100% of CPU. *)
(* Syntax::tsntxi: "2.\[Minus]7" is incomplete; more input is needed. *)

2`+
(* Syntax::tsntxi: "2.^-" is incomplete; more input is needed. *)

2`-
(* Syntax::tsntxi: "2.^-" is incomplete; more input is needed. *)
```

### Scientific Form / Scientific Notation

A multiplier `base^power` may be provided using the [[pseudo-operator|Pseudo-operators]] `*^` followed by an optionally signed integral power itself expressed in base 10. The `*^` expression must appear after any precision or accuracy expression.

```antlr
fragment
numberLiteralExponent
	:	'*^' ( '+' | '-')? DIGITS
	;
```

Observe that
1. This form does not contain `DecimalNumber` but rather `DIGITS`, which is a string of digits in base 10.
2. The `*^` must be followed by `DIGITS`.

TODO: Examples and Non Examples

## Complete Number Representation

```antlr
numberLiteral
	:	DIGITS NumberInBase numberLiteralPrecision? numberLiteralExponent? // Number in any base.
	|	(DIGITS | DecimalNumber) numberLiteralPrecision? numberLiteralExponent? // Number in base ten.
	;
```

## Semantics

### Integers (`Integer`)

### Approximate Numbers (`Real`)

<hr>

<b id="letters" name="letters"><sup>1</sup></b> Here we mean letters in the [ISO basic Latin alphabet](https://en.wikipedia.org/wiki/ISO_basic_Latin_alphabet), not to be confused with letter-like forms. [↩](#aletters)

<b id="maxbase" name="maxbase"><sup>2</sup></b> The limitation to a maximum base of 36 is, of course, due to the fact that there are only 10 decimal digits and 26 letters, making 36 different possible digits to use in a number literal. An implementation could conceivably allow larger integral bases despite an inability to express every digit in the base, e.g., `100^^25==205`. Such number forms would be confusing, to say the least, and so are disallowed by this spec. [↩](#amaxbase)
