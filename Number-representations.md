# Number Representations

Wolfram Language has a curiously flexible syntax for number literals. We will build up a grammar for number literals from their constituent syntactic parts.

## Syntax

### Digits

The most basic component of any number is the digit. The decimal digits 0 through 9 are fundamental even within number forms expressed in bases other than 10. 

```bison
fragment
DIGIT: [0-9];
```

Wherever a number with a point is allowed to appear, either the digits to the left of the point or the right of the point may be ommitted, but not both. Note that numbers may begin with any number of leading zeros.

```bison
fragment
DecimalNumber
	:	DIGIT+ '.' DIGIT* 	// We can omit numbers after the decimal point and not before, or... 
	|	DIGIT* '.' DIGIT+ 	// ...before the decimal point and not after. 
	| DIGIT+ // An integer, no (decimal) point.
	;
```

### Numbers in a specified base

Wolfram Language also allows number literals in bases other than base 10, with letters<sup id="a1">[1](#letters)</sup> acting as the digits for bases higher than 10, up to base 36. No distinction is made between lowercase and capital letters.

```bison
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

The number preceding the `^^` specifies the base in which the following digit sequence is to be interpreted. The `NumberInBase` production must satisfy the following additional constraints:

1. The `^^` must be preceded by a base that is an integer between 2 and 36, itself expressed in base 10, though the base may have arbitrarily many leading zeros.
2. The `NonDecimalNumber` following `^^` may contain only digits compatible with the base. Thus a number in base *n* consists of digits corresponding to the decimal numbers 0 to *n* -1, and each digit greater than 9 is represented by a letter according to the following table.

```c
10	11	12	13	14	15	16	17	18	19	20	21	22	23	24	25	26	27	28	29	30	31	32	33	34	35
↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕   ↕
a	b	c	d	e	f	g	h	i	j	k	l	m	n	o	p	q	r	s	t	u	v	w	x	y	z
```

#### Examples

```ocaml
2^^101.101
(* 5.625 *)

35^^wolframlanguage
(* 135376476330464607218449 *)

16^^dead.beef
(* 57005.7 *)
```

#### Non Examples

```ocaml
1^^0.00
(* $Failed *)

3.5^^12
(* Syntax::sntxf: "3.5^" cannot be followed by "^12". *)

6^^1972
(* General::digit: Digit at position 2 in 1972 is too large to be used in base 6. *)

99^^123abc
(* $Failed *)
```

The output in the non examples above are those given by Mathematica v11.3.0. Implementations are encouraged to provide more consistently helpful error messages.

### Specifying numeric precision and accuracy.

Precision and accuracy are related concepts in Wolfram Language. See the section *Semantics* for a detailed discussion. A number literal may either specify a precision or an accuracy, but not both. A single backtick `` ` `` after a number specifies _machine precision_. A number followed by a single backtick and a `DecimalNumber` specifies a precision of `DecimalNumber`. 

```bison
fragment
numberLiteralPrecision
	:	'`' DecimalNumber?  // Precision
	|	'``' DecimalNumber  // Accuracy
	;
```





```bison
fragment
numberLiteralExponent
	:	(ASTERISKCARET (PLUS|MINUS)? DIGITS)
	;
```

```bison
numberLiteral
	:	DIGITS NumberInBase numberLiteralPrecision? numberLiteralExponent? 	#NumberBaseN		// Number in any base.
	|	(DIGITS | DecimalNumber) numberLiteralPrecision? numberLiteralExponent? 			#NumberBaseTen	// Number in base ten.
	;
```

## Semantics

### Integers (`Integer`)

### Approximate Numbers (`Real`)

<hr>

<b id="letters"><sup>1</sup></b> Letters in the [ISO basic Latin alphabet](https://en.wikipedia.org/wiki/ISO_basic_Latin_alphabet), not to be confused with letter-like forms. [↩](#a1)
