## Declaring variables
Variables in pseudocode require no type, as this will be inferred during the interpretation.

The syntax is
`name <- value`
for storing a value into the variable name.

Thus, for storing the value 5 into the variable a, use:
`a <- 5`
This will work similarly to other languages, however, do note that **EVERYTHING** returns a variable in pseudocode, even if it is null (i.e. 0)

## Data types
There are three main data types: number, string and list.

### Number
Declared using e.g. `a <- 5`
Stores a floating point value in the range -3.4028235E+38 to 3.4028235E+38, with a precision of 6 or 7 decimal places.
To change a number into a string, add an empty string to it. i.e. `a <- a + “”` makes number a its string counterpart.

### String
Declared using e.g. `a <- “hello world"`
Stores an array of characters of length x >= 0.
To change a string into a number, use special function toNum(a). (see functions)
To change a string into a list of its characters, use the \_string\_ toList(a) function. (see standard library)

### List
Declared using e.g. `a <- [1,”hi”,[2,”ho”]]`
Stores an array of Strings, Numbers or other Lists of size x >= 0.
It can be turned into a string as long as its elements are all strings or numbers by using the \_list\_ toString(a) function. (see standard library)

## Operators
They will respect BIDMAS/PEMDAS ORDER

### Add
In the form `a + b`
Different forms (a column, b row):

|         a + b        | Number                            | String                           | List                           |
|----------------------|-----------------------------------|----------------------------------|--------------------------------|
| Number               | Arithmetic operation a+b          | Appends number to back of string | Appends number to back of list |
| String               | Appends number to front of string | Concatenates strings             | Appends string to back of list |
| List                 | Appends number to front of list   | Appends string to front of list  | Appends list to back of list   |

### Subtract
In the form `a - b`
Different forms (a column, b row):

|  a - b | Number                                    | String                                                                                                 | List                                   |
|--------|-------------------------------------------|--------------------------------------------------------------------------------------------------------|----------------------------------------|
| Number | Arithmetic operation a-b                  | Invalid operation                                                                                      | Takes b elements out of the back       |
| String | Invalid operation                         | Removes all substrings b from a                                                                        | Invalid operation                      |
| List   | Removes the first a numbers from the list | As long as all values in list are string, it will remove all substrings b<sub>i</sub> for values in b. | Remove any element from b that is in a |

### Multiply
In the form `a * b`
Different forms (a column, b row):

|  a * b | Number                                   | String                 | List (these might change) |
|--------|------------------------------------------|------------------------|---------------------------|
| Number | Arithmetic operation a*b                 | Repeats string b times | Invalid operation         |
| String | Repeats string a times                   | Invalid operation      | Invalid operation         |
| List   | Invalid operation (returns empty string) | Invalid operation      | Invalid operation         |

### Divide
In the form `a / b`
Different forms (a column, b row):

|  a / b | Number                   | String                            | List                            |
|--------|--------------------------|-----------------------------------|---------------------------------|
| Number | Arithmetic operation a/b | Takes character a<sub>b</sub> out | Takes element a<sub>b</sub> out |
| String | Invalid operation        | Invalid operation                 | Invalid operation               |
| List   | Invalid operation        | Invalid operation                 | Invalid operation               |

### Index/exponentiate
In the form `a ^ b`
Different forms (a column, b row):

|  a ^ b | Number                             | String                            | List                            |
|--------|------------------------------------|-----------------------------------|---------------------------------|
| Number | Arithmetic operation a<sup>b</sup> | Takes character a<sub>b</sub> out | Takes element a<sub>b</sub> out |
| String | Invalid operation                  | Invalid operation                 | Invalid operation               |
| List   | Invalid operation                  | Invalid operation                 | Invalid operation               |

## Binary operations
EQ (=) and NEQ (!=) used as follows:
NUMBER = STRING -> converts NUMBER to STRING
NUMBER = NUMBER -> returns one if they are the same value
STRING = STRING -> returns one if all their chars are the same value at same index
LIST = LIST -> returns one if all their elements are the same value at same index
NEQ will return NOT EQ (see below)

>,<,>=,<= are all used with numbers only and work as intended.

NOT a -> returns one if a = 0 else zero
a AND b -> returns one if a = b = 1 else zero
a OR b -> returns zero if a = b = 0 else one