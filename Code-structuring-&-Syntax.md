# Reading Piège codes

A Piège code is intended to be read from start to finish, through each and every character. It’s important for an interpreter to keep track of character indices.

At any main character index, if a structure, a function, or an operator (collectively called “function” for now) is detected from that index to the index a distance equal to the length of that function away, a temporary character index is created to read the content of the function.

Certain functions allow setting the main character index to a specific location in the code or moving the index a certain distance away from those functions.

The program should end when the main character index reaches the end of the code, or when an end function is called.


# Basic structures

There are two fundamental structures of any Piège code: an input-output instructor, and a math operator.

The input-output instructor tells the interpreter from which source to import data and to which destination to export. Usually, **_an input source is not necessary_** if the input values are hardcoded into the program. _**An output source**_, however, _**is required**_ and can go to the interpreter itself or an external file. This instructor must be called first using the syntax `io{ ... };`.

The math operator handles all mathematical operations. It is called using the syntax `op{ ... };` and can be called multiple times.

# Syntax

## a. Grammatical syntaxes

### `{}`

Curly braces are reserved for the input-output instructor and math operator.

### `[]`

Square brackets are reserved for every other function that is not the IO instructor and the math operator. You cannot nest functions using these brackets inside each other.

### `;`

Semicolons denote the end of a function or a series of related data. Without it, the interpreter may continue to read values of other functions or data series while not closing the previous one.

### `()`

Parentheses groups mathematical entities inside a math operation. Depending on the functions using square brackets, you may or may not be able to nest functions with parentheses.

### `,`

Commas denote a separation between mathematical entities in a multi-value math operation.

## b. Input-output instructor syntaxes

### `io{};`

Call for the input-output instructor.

### `input[directory];`

Call for input at `directory`. Not required if input values are hardcoded.
* `directory` is required, in double quotes, can be relative

```python
input["constant.txt"];
```

> Input files have to follow a specific syntax for each line: `variable` = `value`

```
pi = 3.1415926
e = 2.7182818
```

### `output[type; (directory)];`

Call for output of type `type`. Depending on this type, directory may or may not be called.
* `type` is required, can be:
    * `interpreter` to output value to interpreter
    * `directory` to output to specified file
* `directory` is optional, in double quotes, can be relative

```python
output[interpreter];
output[directory; "output.txt"];
```
## c. Math operator syntaxes

### `op{};`

Call for the math operator.

### `do[operation; output];`

Calculate the operation inside the brackets. This is used for basic calculation and assignment, and the output is a single value assigned to a new or preexisting variable.
* `operation` is required. The following syntaxes can be used inside:
    * Data types:
        * `float` 	: number
        * `string` 	: variable (doesn't include `0123456789.-`)
    * Arithmetic operators:
        * `sum(val1, val2, ...)` : sum
        * `dif(val1, val2)     ` : difference (non-negative)
        * `sub(val1, val2, ...)` : sum of val[1] and -val[>1]
        * `pro(val1, val2, ...)` : product
        * `rat(val1, val2)     ` : ratio
        * `quo(val1, val2, ...)` : product of val[1] and 1/val[>1]
        * `pow(val1, val2)     ` : power
        * `exp(val1)           ` : exponential
        * `mod(val1, val2)     ` : modulo
        * `fact(value)         ` : factorial
        * `abs(value)          ` : absolute value
        * `sign(value)         ` : sign of value (+/–/0)
        * `log(base, value)    ` : logarithm
        * `ln(value)           ` : natural logarithm
        * `sqrt(value)         ` : square root
        * `root(root, value)   ` : any nth root
        * `neg(value)          ` : negation
    * Statistical operators:
        * `squareSum(val1, val2, ...) ` : sum of values squared
        * `cubeSum(val1, val2, ...)   ` : sum of values cubed
        * `max(val1, val2, ...)       ` : maximum value
        * `min(val1, val2, ...)       ` : minimum value
        * `aMean(val1, val2, ...)     ` : arithmetic mean
        * `gMean(val1, val2, ...)     ` : geometric mean
        * `agMean(val1, val2, ...)    ` : arithmetic-geometric mean
        * `median(val1, val2, ...)    ` : median
        * `mode(val1, val2, ...)      ` : mode
        * `quart1(val1, val2, ...)    ` : first quartile
        * `quart3(val1, val2, ...)    ` : third quartile
        * `iqr(val1, val2, ...)       ` : interquartile range
        * `meanAbsDev(val1, val2, ...)` : arithmetic mean absolute deviation
        * `medianAbsDev(val1, val2, ...)` : median absolute deviation
        * `modeAbsDev(val1, val2, ...)` : mode absolute deviation
        * `popVar(val1, val2, ...)    ` : population variance
        * `popStdDev(val1, val2, ...) ` : population standard deviation
        * `samVar(val1, val2, ...)    ` : sample variance
        * `samStdDev(val1, val2, ...) ` : sample standard deviation (unbiased)
    * Rounding operators:
        * `floor(value)` : floor/ round down
        * `ceil(value) ` : ceiling/ round up
        * `round(value, decimal)` : round to the nth decimal place (can be negative)
        * `floorRat(val1, val2) ` : floor division
        * `ceilRat(val1, val2)  ` : ceiling division
    * Trigonometric operators (radian):
        * `sin(value)` : sine
        * `cos(value)` : cosine
        * `tan(value)` : tangent
        * `cot(value)` : cotangent
        * `sec(value)` : secant
        * `csc(value)` : cosecant
        * `asin(value)` : arcsine/ inverse of sine
        * `acos(value)` : arccosine/ inverse of cosine
        * `atan(value)` : arctangent/ inverse of tangent
        * `acot(value)` : arccotangent/ inverse of cotangent
        * `asec(value)` : arcsecant/ inverse of secant
        * `acsc(value)` : arccosecant/ inverse of cosecant
    * Hyperbolic operators (radian):
        * `sinh(value)` : hyperbolic sine
        * `cosh(value)` : hyperbolic cosine
        * `tanh(value)` : hyperbolic tangent
        * `coth(value)` : hyperbolic cotangent
        * `sech(value)` : hyperbolic secant
        * `csch(value)` : hyperbolic cosecant
        * `asinh(value)` : inverse of hyperbolic sine
        * `acosh(value)` : inverse of hyperbolic cosine
        * `atanh(value)` : inverse of hyperbolic tangent
        * `acoth(value)` : inverse of hyperbolic cotangent
        * `asech(value)` : inverse of hyperbolic secant
        * `acsch(value)` : inverse of hyperbolic cosecant
    * Matrix operators:
        * `detMtrx(rows, cols, val1, val2, ...)` : determinant of matrix `rows` x `cols`
    * Vector operators (dimension = # of input values / # of intended vectors):
        * `lenVect(val1, val2, ...)` : vector length
        * `dist(point1.val1, point1.val2, ..., point2.val1, point2.val2, ...)` : distance between two points
        * `dotVect(vect1.val1, vect1.val2, ..., vect2.val1, vect2.val2, ...)` : dot product of two vectors
        * `angle(vect1.val1, vect1.val2, ..., vect2.val1, vect2.val2, ...)` : angle of two vectors
    * Randomiser operators (based on fractions of a second since the epoch):
        * `rand(val1, val2)  ` : return a real number between two values
        * `randInt(val1, val2)`: return an integer between two values
* `output` is required. Enter a variable name to assign output to.

> Input values for math operators don’t need to be strictly numerical values. They can be variables or math operators.
```python
do[mod(pro(sum(9, 10), fact(2)), 4); a];
# ((9 + 10) * 2!) % 4 -> a
```

> If no math operator is used and only a single value or variable name takes place, the function is treated as an assign function.
```python
do[4; a]; # 4 -> a
do[m; n]; # m -> n
```

### `solve[type; val1, val2, ...; var1, var, ...];`

Solve for unknowns inside the brackets. The output can be multiple values assigned to multiple variables.
* `type` is required. The following syntaxes can be used inside:
    * One unknown:
        * `constant`	: x = constant
        * `linear` 	: ax + b = 0
        * `quadratic`	: ax2 + bx + c = 0
        * `cubic` 	: ax3 + bx2 + cx + d = 0
        * `ratioNum` 	: a/b = x/d
        * `ratioDenom`	: a/b = c/x
    * Two unknowns:
        * `linearSys2` 	: ax + by = c, dx + ey = f
    * Three unknowns:
        * `linearSys3` 	: ax + by + cz = d, ex + fy + gz = h, ix + jy + kz = l
* `val1, val2, ...` are required. Can be values or variables.
* `var1, var2, ...` are required. Enter one or more variable names to assign output values to.

> In the case that an operation returns less output values than input variables, this function will only use one input variable per solution it can find, and ignore the rest.

```python
solve[quadratic; 1, 2, 1; x1, x2];
# x^2 + 2x + 1 = 0 -> 1 solution (-1)
# only x1 will be assigned the value -1, x2 will be skipped
```

### `return[variable];`

Return a numerical value or the value of an assigned variable to the selected output destination.

Return format on output: `variable` = `value`
* `variable` is required. Enter an assigned variable name to return to output.

### `print[obj1; obj2; ...];`

Print a string or the value of an assigned variable to the selected output.

* `obj1, obj2, ...` are required. The following parameters can be used inside:
    * variable : reference without quotes
    * strings : put in double quotes

### `visual[type; option1, option2, ...; obj1, obj2, ...];`

Display quantities and values in various types of visualisation.

* `type` is required. The following parameters can be used inside:
    * `quantity` / `magnitude` : display 1 quantity using custom characters
    * `matrix` : display matrices using brackets / parentheses
    * `graph` : display various quantities in a graph
    * `table` : display various quantities in a table
* `option1, option2, ...` are required. Number of options and parameters depend on `type`. Order is important.
    * `quantity` / `magnitude`
        * Option 1: Character to display. Type: string
    * `matrix`
        * Option 1: Notation type. Parameters: `brackets`, `parentheses`
        * Option 2: Row number. Type: integer
    * `graph`
        * Option 1: Graph type. Parameters: `bar` (scaled), `quantity` (literal)
    * `table`
        * Option 1: Main orientation. Parameters: `row`, `column`
        * Option 2: Row / column number. Type: integer
* `obj1, obj2, ...` are required. The following types can be used inside:
    * string : put in double quotes
    * variable : use without quotes
    * values : integer, float
> Number of objects must be appropriate. For example, a 3-by-2 matrix should have 6 entries. If only 5 were found, a 2-by-2 matrix will be displayed, and the last entry is discarded.

Examples using this function are available in the sample code section. Formatting is based on the Piègeur IDE; other interpreters might use different formatting.

### `deleteVar[variable];`

Delete variable along with its value.
* `variable` is required. Enter an assigned variable name to remove from memory.

### `getIndex[variable];`

Get the starting character index of the next function and store it as variable.
* `variable` is required. Enter any variable name to assign output to.

### `setCursor[type; index; condition];`

Set interpreter's cursor to a specific character index or line at `index` in the code if `condition` is True.
* `type` is required, can be:
    * `char` for individual characters
    * `line` for line of code
* `index` is required, is an integer
* `condition` is required. `setCursor[]` executes when `condition` is True, can be:
    * Comparison operators:
        * `less(val1, val2, ...)    	: val1 < val2 < ... → True
        * `more(val1, val2, ...)`    	: val1 > val2 > ... → True
        * `equal(val1, val2, ...)`   	: val1 = val2 = ... → True
        * `notless(val1, val2, ...)` 	: val1 ≥ val2 ≥ ... → True
        * `notmore(val1, val2, ...)` 	: val1 ≤ val2 ≤ ... → True
        * `notequal(val1, val2, ...)` 	: val1 ≠ val2 ≠ ... → True

```python
setCursor[charIndex; 100; less(i, 5)] # set cursor at character index 100 if i < 5
setCursor[line; 8; notequal(i, j, 3)] # set cursor at line 8 if i != j and j != 3
```

> When using `charIndex`, to avoid index shifting, use `getIndex[]`.
```python
getIndex[index1];
do[sum(i, 1); i];
setCursor[charIndex; index1; less(i, 5)]
```

### `moveCursor[type; amount; condition];`

Move interpreter's cursor back or forth a number of character indices or lines in the code in relation to the start of the `moveCursor[]` function if `condition` is True.
* `type` is required, can be:
    * `char` for individual characters
    * `line` for line of code
* `amount` is required, is an integer. Positive value to move forwards, negative value to move backwards
* `condition` is required. `moveCursor[]` executes when `condition` is True. Can be one of 6 comparison operators

### `ignoreIndex[index1, index2];`

Ignore part of the code from `index1` to `index2`.
* `index1` is required, is an integer, must be in range 0 to end of code
* `index2` is required, is an integer, must be in range index1 to end of code

### `endCode[];`

Abruptly stop the program at the current character index.