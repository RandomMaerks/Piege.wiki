Every example below will have the default output to a file. The input code will be as follows:
```python
1   io{
2       output[directory; "output.txt"];
3   };
```

The `op{` math operator will start at line 4.

# Demonstrating functions and arguments

### Order of operations

Calculate `9 + 3^2 * 4 – (6 % 3)`.

> Input code:
```python
4   op{
5      do[sub(sum(9, pro(pow(3, 2), 4)), mod(6, 3)); var1];
6      return[var1];
7   };
```

> Output to file:
```
var1 = 45.0
```

In math, the convention is: (1) parentheses, (2) exponentiation, (3) multiplication and divsion, (4) addition and subtraction. When following the conventional order of operations:
1. Parentheses: 		`(6 % 3)` gets carried out first to get `0`.
2. Exponentiation:		`3^2` gets carried out to get `9`.
3. Multiplication and division:	`3^2 * 4` or `9 * 4` gets carried out to get `36`.
4. Addition and subtraction:	`9 + 3^2 * 4` or `9 + 36` gets carried out to get `45`. Then, `9 + 3^2 * 4 – (6 % 3)` or `45 - 0` gets carried out to get `45`.

However, in Piège, the order of operations starts from the most deeply-nested operator to the least. Consequently, the order of operations might look something like this:
```python
1   sub( |  |   |   |  |  |   |     |  |  | )
2       sum(|   |   |  |  |   | ), mod(|  | )
3           9, pro( |  |  |   |)       6, 3
4                  pow(|  |), 4
5                      3, 2
```

The values inside each operator have been shifted down to the next line. By the order of operations in Piège, the operator whose values are in the lowest line will be carried out first, then the second lowest will be carried out.

The process might look like this:
```python
    # Step 1
1   sub( |  |   |  |  |    |  |  | )
2       sum(|   |  |  |), mod(|  | )
3           9, pro(|  |)       6, 3
4                  9, 4

    # Step 2
1   sub( |  |  |     |  |  | )
2       sum(|  | ), mod(|  | )
3           9, 36       6, 3

    # Step 3
1   sub(|   |)
2       45, 0

    # Step 4
1   45
```

It is easily seen that `pow(3, 2)` was calculated a whole 2 steps before `mod(6, 3)` was, even though the modulo operation was technically inside the parentheses. Though, the original expression using regular math syntaxes can be rewritten as `((9 + ((3^2) * 4)) – (6 % 3))`, and the logic would be the same as in Piège.

### Assign value to variable

Calculate the circumference and area of a circle of radius `5`, given `pi` = `3.14159`.

> Input code:
```python
4   op{
5       do[3.14159; pi];
6       do[5; radius];
7   
8       do[pro(2, pi, radius); circumference];
9       do[pro(pi, pow(radius, 2)); area];
10      return[circumference];
11      return[area];
12  };
```

> Output to file:
```
circumference = 31.4159
area = 78.53975
```

The `do[]` function has two sections: operation and output. When the operation is a single float value, the function basically acts as an assignment statement, with the output variable being assigned the value in the operation section.

In this example, the variable `pi` gets assigned a value of `3.14159`, and the variable `radius` gets assigned a value of `5`. These variables are then used in the following operations.

### Assign variable to another

Swap the values of variable `a` = `5` and `b` = `6`.

> Input code:
```python
4   op{
5       do[5; a];
6       do[6; b];
7       return[a];
8       return[b];
9      
10      do[a; c];
11      do[b; a];
12      do[c; b];
13      return[a];
14      return[b];
15  };
```

> Output to file:
```
a = 5.0
b = 6.0
a = 6.0
b = 5.0
```

In addition to assigning values to a variable, you can assign the value of one variable to another just by calling the variable name.

If necessary, include `deleteVar[c];` at the end to remove the temporary variable c.

### Self-assign new values

Increase an index `i` from `1` to `5` step `2` and printing out the index after each increment.

> Input code:
```python
4   op{
5      do[1; i];
6      return[i];
7  
8      do[sum(i, 2); i];
9      return[i];
10
11     do[sum(i, 2); i];
12     return[i];    
13  };
```

> Output to file:
```
i = 1.0
i = 3.0
i = 5.0
```

In addition to assigning one variable to another, you can assign a variable to the value of itself. Well, that wouldn’t be of much use unless you use that variable in a math operator like in Example 5, where the variable `i` is assigned the value of the sum of the value of itself and `2`. Or, in programming syntax, `i = i + 2` or `i += 2`.

### Looping methods

Return the value of `2^i` for each `i` in range from `0` to `5` (including `5`) step `1`.

In this example, we’ll try to execute this using 3 methods:

* Method 1: Use `setCursor[]` with `type` = `char`
* Method 2: Use `setCursor[]` with `type` = `line`
* Method 3: Use `moveCursor[]` with `type` = `char`

_**Method 1**_

> Input code:
```python
4   op{
5       do[0; i];
6
7       getIndex[index];  
8       do[pow(2, i); a];
9       return[a];
10
11      do[sum(i, 1); i];
12      setCursor[char; index; notmore(i, 5)];
13  };
```

> Output to file:
```
a = 1.0
a = 2.0
a = 4.0
a = 8.0
a = 16.0
a = 32.0
```

Technically, the `setCursor[]` function wasn’t meant for looping. But, hey, it works.

In a way, the function works similarly to the do–while statement in many programming languages, except it doesn’t loop back to the start of the code block but instead loops to (a) a specific character index, or (b) a specific line in the whole code.

Before the parameter `type` was even implemented, `char` or character index was the default type, forcing you to know the character index of the target function, which is not always straightforward to acquire manually. Luckily, `getIndex[]` will return the exact character index of the next function and assign it to a variable.

And, when we run the code, the loop will work! Every function from line 7 to line 11 will run 6 times in total, and the output should have 6 return values for the variable `a`.

_**Method 2**_

> Input code:
```python
4   op{
5       do[0; i];
6       
7       do[pow(2, i); a];
8       return[a];
9
10      do[sum(i, 1); i];
11      setCursor[line; 7; notmore(i, 5)];
12  };
```

> Output to file:
```
a = 1.0
a = 2.0
a = 4.0
a = 8.0
a = 16.0
a = 32.0
```

When the parameter `type` was introduced, `line` was added as a second type, and the `setCursor[]` function became much more intuitive to use.

_**Method 3**_

> Input code:
```python
4   op{
5       do[0; i];
6       
7       moveCursor[line; 6; more(i, 5)];
8       do[pow(2, i); a];
9       return[a];
10
11      do[sum(i, 1); i];
12      moveCursor[line; -5; notequal(0, 1)];
13  };
```

> Output to file:
```
a = 1.0
a = 2.0
a = 4.0
a = 8.0
a = 16.0
a = 32.0
```

This is functionally similar to what the function `loop[]` would have been if it was still around... The idea is to start the exit function right at the beginning of the code block, then put the “loop back if True” function at the end.

The condition of both functions can be anything, as long as it matches with what you want the output to be or how you want the interpreter to read the code. In the example code above, the “loop back” function checks if `0` ≠ `1`, which is always True, so it will always move the cursor up to the exit function which checks if `i` > `5`. Since line 11 gets activated before the second function runs, `i` will eventually surpass `5`, and the exit function will be activated.

# General math calculations

The following examples will also include:
- Runtime from the Piègeur interpreter
- Ratio of that runtime to 1 second, or ratio of 1 to # of times the same program can be executed back-to-back in 1 second

### Fibonacci sequence

Calculate the first 20 Fibonacci numbers.

> Input code:
```python
op{
    do[20; numberToReturn];
    do[1; index];
    do[0; a];
    do[1; b];
    
    do[sum(a, b); result];
    return[result];
    do[b; a];
    do[result; b];
    
    do[sum(index, 1); index];
    moveCursor[line; -6; notmore(index, numberToReturn)];
};
```

> Output to file:
```
result = 1.0
result = 2.0
result = 3.0
result = 5.0
result = 8.0
result = 13.0
result = 21.0
result = 34.0
result = 55.0
result = 89.0
result = 144.0
result = 233.0
result = 377.0
result = 610.0
result = 987.0
result = 1597.0
result = 2584.0
result = 4181.0
result = 6765.0
result = 10946.0
```

> Runtime: `0.04797s`  
Ratio: `0.04797 : 1` or `1 : 20.84636`

### Prime numbers

Output prime numbers between 1 and 100.

> Input code:
```python
op{
    do[2; n];
    return[n];
    
    do[3; n];
    do[100; maxToCheck];
    
    do[2; i];
    do[mod(n, i); remainder];
    moveCursor[line; 6; equal(remainder, 0)];
    
    do[sum(i, 1); i];
    moveCursor[line; -4; less(i, n)];
    
    return[n];
    do[sum(n, 1); n];
    moveCursor[line; -9; notmore(n, maxToCheck)];
};
```

> Output to file:
```
n = 2.0
n = 3.0
n = 5.0
n = 7.0
n = 11.0
n = 13.0
n = 17.0
n = 19.0
n = 23.0
n = 29.0
n = 31.0
n = 37.0
n = 41.0
n = 43.0
n = 47.0
n = 53.0
n = 59.0
n = 61.0
n = 67.0
n = 71.0
n = 73.0
n = 79.0
n = 83.0
n = 89.0
n = 97.0
```

> Runtime: `0.61198s`  
Ratio: `0.61198 : 1` or `1 : 1.63404`

This one might be hard to follow, so let me explain.

`do[2; n]; return[n];` simply outputs 2, which we can consider to be a prime number.

After that, the cycle starts from the number `n = 3` and should end at `maxToCheck = 100`. For each `n`, an index `i` is set at value `2`, and then we calculate `n % i` and assign to `remainder`.

If `remainder == 0`, then the first `moveCursor[]` moves the cursor 6 lines forward to `do[sum(n, 1); n];` to increase `n` by `1`. If, however, the condition is incorrect, then that `moveCursor[]` will not be activated, and we move on to `do[sum(i, 1); i];` to increase index `i` by 1.

The second `moveCursor[]` function checks if `i < n`. If True, then it moves the cursor back 4 lines to executing the modulo operation. Otherwise, it continues to `return[n]`, which will give the supposed prime number.

Afterwards, `n` increases by 1, and the third `moveCursor[]` checks if `n ≤ maxToCheck`. If True, it moves to the line that sets `i` back to `2`, and the cycle continues. If not, the cursor will move to the end of the math operator.

Basically, if any number `n` is divisible by any number `i` from 2 to itself - 1, it is not a prime number, and we skip to the next `n` to process. Otherwise, we consider that `n` to be a prime. When we haven't reached the `maxToCheck` value, we reset `i` back to `1`, and we do all that checking once again. When we eventually reach the max value, we do nothing and let the program run to the end.


### Derivative

Calculate the derivative of `f(x) = x^2` at x from range `-4` to `4` step `1`.

> Input code:
```python
op{
    do[-4; x0];
    do[sum(x0, pow(10, -15)); x];
    
    do[pow(x0, 2); y0];
    do[pow(x, 2); y];
    
    do[round(rat(sub(y, y0), sub(x, x0)), 4); derivative];
    do[sum(x0, 1); x0];
    do[sum(x0, pow(10, -15)); x];
    return[derivative];
    moveCursor[line; -7; notmore(x0, 4)];
};
```

> Output to file:
```
derivative = -8.0
derivative = -6.0
derivative = -4.0
derivative = -2.0
derivative = 0.0
derivative = 2.0
derivative = 4.0
derivative = 6.0
derivative = 8.0
```

> Runtime: `0.03767s`  
Ratio: `0.03767 : 1` or `1 : 26.54632`

### Definite integral

Calculate the definite integral of `f(x) = x^2` from `0` to `2`.

> Input code:
```python
op{
    do[0; a];
    do[2; b];
    do[a; x];
    do[0.0001; step];
    do[0; defIntg];

    do[pow(x, 2); y];
    do[sum(pro(y, step), defIntg); defIntg];
    
    do[sum(x, step); x];
    moveCursor[line; -4; notmore(x, b)];
    
    do[round(defIntg, 3); result];
    return[result];
};
```

> Output to file:
```
result = 2.667
```

> Runtime: `26.55176s`  
Ratio: `26.55176 : 1` or `1 : 0.03766`

You might think 27 seconds is a lot, but older versions of Piègeur were less efficient, making the runtime 41 seconds.

### Approximate analytic functions

Calculate `e^0.25` using Maclaurin series to degree 10.

> Input code:
```python
op{
    do[0; n];
    do[0.25; x];
    do[0; result];
    
    do[sum(result, rat(pow(x, n), fact(n))); result];
    
    do[sum(n, 1); n];
    moveCursor[line; -3; notmore(n, 10)];
    
    return[result];
};
```

> Output to file:
```
result = 1.2840254166877356
```

> Runtime: `0.01534s`  
Ratio: `0.01534 : 1` or `1 : 65.18905`

### Pi approximation

Approximate pi by counting points inside the circle.

> Input code:
```python
op{
    do[0; points];
    do[1; radius];
    do[0.01; step];
    
    do[sub(0, radius); x];
    do[sub(0, radius); y];
    
    do[sum(pow(x, 2), pow(y, 2)); value1];
    moveCursor[line; 2; more(value1, 1)];
    do[sum(points, 1); points];
    
    do[sum(y, step); y];
    moveCursor[line; -5; notmore(y, radius)];
    
    do[sum(x, step); x];
    moveCursor[line; -10; notmore(x, radius)];
    
    do[rat(rat(points, pow(radius, 2)), 10000); piApprox];
    return[piApprox];
};
```

> Output to file:
```
piApprox = 3.1403
```

> Runtime: `52.04851s`  
Ratio: `52.04851s : 1` or `1 : 0.01921`

Yeah. 52 seconds. For 2 correct decimal places.

# Visualising with `visual[]`

The following examples are done using the Piègeur interpreter which has its own data formatting. Other interpreters might have different visual interpretation and formatting.

### Magnitude / quantity

> Input code:
```python
op{
    do[12; a];
    visual[quantity; |; 15];
    visual[quantity; ╭╮; a];
};
```

> Output to file:
```
15 |||||||||||||||
12 ╭╮╭╮╭╮╭╮╭╮╭╮╭╮╭╮╭╮╭╮╭╮╭╮
```

In Piègeur, the value will go first, and the string of characters that represents the magnitude or quantity of that value will go after.

Notice how in the second `visual[]`, there can be two characters.

### Matrix (brackets)

> Input code:
```python
op{
    visual[matrix; brackets, 2; 1, 4, 2, 6, 4, 7];
    visual[matrix; brackets, 2; 1, 4, 2, 6, 4];
};
```

> Output to file:
```
⎡ 1  4  2 ⎤
⎣ 6  4  7 ⎦
⎡ 1  4 ⎤
⎣ 2  6 ⎦
```

The first `visual[]` correctly displays a 2×3 matrix with 6 entries.

The second only has 5 input entries. Consequently, only 4 entries are accepted to make a 2×2 matrix.

### Matrix (parentheses)

> Input code:
```python
op{
    visual[matrix; parentheses, 2; 5, -2, 7, 0, 0.4, 7, 4, 6, -5, 8, -26, 1.7];
};
```

> Output to file:
```
⎛ 5    -2   7    0   ⎞
⎢ 0.4  7    4    6   ⎥
⎝ -5   8    -26  1.7 ⎠
```

The matrix is scaled based on the length of the value with the longest string representation.

### Bar graph & quantity graph

> Input code:
```python
op{
    visual[graph; bar; "2023", 70, "2024", 48, "2025", 102];
    visual[graph; quantity; "2023", 70, "2024", 48, "2025", 102];
};
```

> Output to file:
```
    ▕
2023▕███████████████████████████▍ 70
    ▕
2024▕██████████████████▊ 48
    ▕
2025▕████████████████████████████████████████ 102
    ▕
    ▕
2023▕▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌ 70
    ▕
2024▕▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌ 48
    ▕
2025▕▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌▌ 102
    ▕
```

In graph type `bar`, all values are scaled based on the biggest value. In Piègeur, the largest value will always have 40 block characters, and the other values are scaled in relation to it.

In graph type `quantity`, all values show the full quantity representation, even if it's a million.

### Table

> Input code:
```python
op{
    visual[table; row, 3; "x", 1, 2, 3, 4, "x^2", 1, 4, 9, 16, "x^3", 1, 8, 27, 64];
    visual[table; column, 3; "x", 1, 2, 3, 4, "x^2", 1, 4, 9, 16, "x^3", 1, 8, 27, 64];
};
```

> Output to file:
```
┍━━━━━┯━━━━┯━━━━┯━━━━┯━━━━┑
│ x   │ 1  │ 2  │ 3  │ 4  │
┝━━━━━┿━━━━┿━━━━┿━━━━┿━━━━┥
│ x^2 │ 1  │ 4  │ 9  │ 16 │
┝━━━━━┿━━━━┿━━━━┿━━━━┿━━━━┥
│ x^3 │ 1  │ 8  │ 27 │ 64 │
┕━━━━━┷━━━━┷━━━━┷━━━━┷━━━━┙
┍━━━━━┯━━━━━┯━━━━━┑
│ x   │ x^2 │ x^3 │
┝━━━━━┿━━━━━┿━━━━━┥
│ 1   │ 1   │ 1   │
┝━━━━━┿━━━━━┿━━━━━┥
│ 2   │ 4   │ 8   │
┝━━━━━┿━━━━━┿━━━━━┥
│ 3   │ 9   │ 27  │
┝━━━━━┿━━━━━┿━━━━━┥
│ 4   │ 16  │ 64  │
┕━━━━━┷━━━━━┷━━━━━┙
```

Object parameters should always go in the same order: `name / label` -> `variable / value`, then the next `name / label` -> `variable / value`, and so on. This way, if you change the orientation from `row` to `column`, the table will adjust accordingly.

Additionally, if the number of rows / columns chosen is different from the intended number of names / labels, the table might create an extra row / column to fit the extra values, and the formatting might break.