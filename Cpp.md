Here's your content formatted for clarity and consistency:

---

### Data Types

#### Common Data Types:
- **int**: Integer (no decimals)
- **string**: String of characters (must be inside double quotes)
- **char**: Single character (must be inside single quotes)
- **float**: Decimal number
- **double**: Longer decimal number


- **long**: Putting *long* in front of a data type will allow the variable to hold twice the amount of bytes.
- **const**: Putting *const* in front of a data type will disallow the variable to be changed.
In C++, the range of values for different data types is determined by the size of the data type and the system architecture (e.g., whether it is a 32-bit or 64-bit machine). The C++ standard defines minimum ranges for each data type, but the exact range can vary depending on the compiler and platform. Here's an overview of the typical ranges for common integer and floating-point types:

---

### Integer Types

#### 1. `int`
- **Size**: Typically 4 bytes (32 bits) on most systems.
- **Range**:
  - **Signed**: `-2,147,483,648` to `2,147,483,647`
  - **Unsigned**: `0` to `4,294,967,295`

#### 2. `short`
- **Size**: Typically 2 bytes (16 bits).
- **Range**:
  - **Signed**: `-32,768` to `32,767`
  - **Unsigned**: `0` to `65,535`

#### 3. `long`
- **Size**: Typically 4 bytes (32 bits) on 32-bit systems and 8 bytes (64 bits) on 64-bit systems.
- **Range**:
  - **Signed (32-bit)**: `-2,147,483,648` to `2,147,483,647`
  - **Signed (64-bit)**: `-9,223,372,036,854,775,808` to `9,223,372,036,854,775,807`
  - **Unsigned (32-bit)**: `0` to `4,294,967,295`
  - **Unsigned (64-bit)**: `0` to `18,446,744,073,709,551,615`

#### 4. `long long`
- **Size**: 8 bytes (64 bits).
- **Range**:
  - **Signed**: `-9,223,372,036,854,775,808` to `9,223,372,036,854,775,807`
  - **Unsigned**: `0` to `18,446,744,073,709,551,615`

#### 5. `char`
- **Size**: 1 byte (8 bits).
- **Range**:
  - **Signed**: `-128` to `127`
  - **Unsigned**: `0` to `255`

#### 6. `unsigned int`
- **Size**: Typically 4 bytes (32 bits).
- **Range**: `0` to `4,294,967,295`

---

### Floating-Point Types

#### 1. `float`
- **Size**: Typically 4 bytes (32 bits).
- **Range** (on most platforms):
  - **Approximate range**: `1.5 × 10^−45` to `3.4 × 10^38`
  - **Precision**: About 7 decimal digits.
  
#### 2. `double`
- **Size**: Typically 8 bytes (64 bits).
- **Range** (on most platforms):
  - **Approximate range**: `5.0 × 10^−324` to `1.7 × 10^308`
  - **Precision**: About 15 decimal digits.

#### 3. `long double`
- **Size**: Varies (typically 8 bytes on many systems, but can be 12 or 16 bytes on others).
- **Range** (on most platforms):
  - **Approximate range**: Similar to `double`, but can offer higher precision.
  - **Precision**: Often 18–19 decimal digits (varies with the platform).

---

### Summary Table

| Data Type       | Size   | Signed Range                           | Unsigned Range                        | Precision (Floating-Point) |
|-----------------|--------|----------------------------------------|---------------------------------------|----------------------------|
| `char`          | 1 byte | -128 to 127                            | 0 to 255                              | N/A                        |
| `short`         | 2 bytes| -32,768 to 32,767                      | 0 to 65,535                           | N/A                        |
| `int`           | 4 bytes| -2,147,483,648 to 2,147,483,647        | 0 to 4,294,967,295                    | N/A                        |
| `long`          | 4/8 bytes|  -2,147,483,648 to 2,147,483,647 (32-bit) | 0 to 4,294,967,295 (32-bit)          | N/A                        |
| `long long`     | 8 bytes| -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 | 0 to 18,446,744,073,709,551,615 | N/A                        |
| `float`         | 4 bytes| N/A                                    | N/A                                   | ~7 decimal digits         |
| `double`        | 8 bytes| N/A                                    | N/A                                   | ~15 decimal digits        |
| `long double`   | 8-16 bytes| N/A                                 | N/A                                   | ~18–19 decimal digits     |

---

### Notes on Floating-Point Precision

- Floating-point numbers are approximations, and their precision may be limited to a specific number of significant digits.
- `float` typically provides around 6–7 significant digits of precision, `double` around 15–16 digits, and `long double` (depending on the platform) can offer more precision, sometimes around 18–19 digits.
- The ranges mentioned for `float`, `double`, and `long double` are based on the IEEE 754 standard, which is widely adopted across platforms.

---

These ranges should give you an idea of the limits for each type on most systems. However, note that for exact ranges, you should check your system's specific implementation (e.g., using the `limits` header for integral types or `numeric_limits` for floating types).
---

### Variables

#### Global vs. Local Variables:
- **Global**: Initialized outside functions or loops, accessible anywhere in the program.
- **Local**: Initialized within a function or loop, accessible only within that scope.

#### Variable Initialization:

- To initialize a variable:
  ```cpp
  int x;  // Initializes x as an integer
  ```

- You can initialize multiple variables at once:
  ```cpp
  int x, y, z;  // Initializes x, y, and z as integers
  ```

- To initialize variables with specific values:
  ```cpp
  int x = 1;  // Initializes x as an integer with value 1
  ```

- Multiple variables with the same value:
  ```cpp
  int x, y, z = 1;  // Initializes x, y, and z to 1
  ```

---

### Declaration and Usage

**Important**: **You must declare and initialize variables before using them.**

#### Example Usage:

- Assign a value to a string variable:
  ```cpp
  x = "h";  // Assigns "h" to string x
  ```
  This applies to:
  - `char`, `string`

- Perform arithmetic operations on variables:
  - Add 3 to an integer:
    ```cpp
    x += 3;  // x = x + 3
    ```
    Applies to: `int`, `float`, `double`
    
  - Subtract 3 from an integer:
    ```cpp
    x -= 3;  // x = x - 3
    ```
    Applies to: `int`, `float`, `double`

  - Divide an integer by 3:
    ```cpp
    x /= 3;  // x = x / 3
    ```
    Applies to: `int`, `float`, `double`

  - Multiply an integer by 3:
    ```cpp
    x *= 3;  // x = x * 3
    ```
    Applies to: `int`, `float`, `double`

  - Increment an integer by 1:
    ```cpp
    x++;  // Increments x by 1
    ```
    Applies to: `int`, `float`, `double`

  - Decrement an integer by 1:
    ```cpp
    x--;  // Decrements x by 1
    ```
    Applies to: `int`, `float`, `double`

---

### Converting Between String and Integer

#### Include Libraries:
To use the following functions, include the necessary headers:
```cpp
#include <stdlib.h>  // For atoi and itoa
#include <stdio.h>   // For standard I/O
#include <string>     // For to_string (if using C++)
```

#### `atoi` (ASCII to Integer):
Converts a string to an integer.
- Example:
  ```cpp
  int num = atoi("7");  // Converts string "7" to integer 7
  ```

  If `atoi` does not work, you can use `stoi()` as an alternative.

#### `itoa` (Integer to ASCII):
Converts an integer to a string.
- Example:
  ```cpp
  char str[10];
  itoa(7, str, 10);  // Converts integer 7 to string "7"
  ```

  If `itoa` is unavailable, you can use `to_string()` in C++.

---

### Strings

#### Usage:
To use advanced string functions, include the following header:
```cpp
#include <string>  // For string operations
```

- `x.length()`: Returns the length of string `x`.
- `x[0]`: Accesses the first character of string `x` (index starts at 0).

#### External Functions:

- **String Compare** (`strcmp`):
  Compares two strings.
  - Syntax:
    ```cpp
    strcmp(var1, var2);  // Returns 0 if they are equal, 1 if they are different
    ```
  
  - Example:
    ```cpp
    if (strcmp(var1, var2) == 0) {
      // Strings are equal
    }
    ```

- **String Length** (`string.length()`):
  Returns the length of the string.

---

### Operators

| Symbol | Meaning                        |
|--------|--------------------------------|
| `==`   | Equal to                       |
| `!=`   | Not equal to                   |
| `>`    | Greater than                   |
| `<`    | Less than                      |
| `>=`   | Greater than or equal to       |
| `<=`   | Less than or equal to          |
| `&&`   | And                            |
| `||`   | Or                             |
| `!`    | Not                            |

---

Here is the content formatted for better readability and clarity:

---

### Conditional Statements

#### `IF` Condition
Run the statement(s) if the condition is met.

```cpp
if (condition) {
    block statement;
}
```

Alternatives:
```cpp
if (condition) statement;
```
or
```cpp
if (condition) {
    block statement;
}
```

---

#### `ELSE IF` Condition
Run the statement(s) if the condition is met. This must come after an `if` statement.

```cpp
else if (condition) {
    block statement;
}
```

Alternatives:
```cpp
else if (condition) statement;
```
or
```cpp
else if (condition) {
    statements;
}
```

---

#### `ELSE` Condition
Run the statement(s) if none of the `if` or `else if` conditions are met. This must come after an `if` or `else if` statement.

```cpp
else {
    statements;
}
```

Alternatives:
```cpp
else statement;
```
or
```cpp
else {
    block statement;
}
```

---

#### `SWITCH` Case
An alternative to `if-else-if` statements, useful when there are many possible conditions.

```cpp
switch (condition) {
    case output1:
        statements1;
        break;
    case output2:
        statements2;
        break;
    // More cases...
    default:
        statements;
}
```

Explanation:
- If `output1` matches the condition, `statements1` will run, and then the `break` statement stops further checks.
- If not, the next `case` is checked. If none match, the `default` section will run.

---

### Loops

#### `FOR` Loop
Run a statement a certain number of times, incrementing a variable (usually by 1).

```cpp
for (declaration; condition; increment) {
    statements;
}
```

Alternatives:
```cpp
for (declaration; condition; increment) statement;
```
or
```cpp
for (declaration; condition; increment) {
    block statement;
}
```

##### Example:
```cpp
for (int i = 0; i < 5; i++) {
    cout << i;
}
```
This will print the numbers **0 to 4** in the console.

---

#### Compressing/Shortening Loops
You can shorten `switch` statements like this:

```cpp
switch (condition) {
    case output1: statements1; break;
    case output2: statements2; break;
    // More cases...
    default: statements;
}
```

---

### Arrays

#### 1D Arrays
An array is a collection of elements of the same data type (e.g., integers, floats, strings). It can hold multiple values in a single variable.

```cpp
dataType array[length] = {Value1, Value2, ...};
```

To access a value, use the index, starting from **0**.

- Example:
```cpp
int numbers[5] = {1, 2, 3, 4, 5};
cout << numbers[0];  // Prints 1
```

#### Array Size
To determine the size of an array (in bytes), use the `sizeof` operator.

- **Example**: 
```cpp
sizeof(array);  // Returns the total size in bytes of the array
```

The size of common data types:
- `int` – 4 bytes
- `char` – 1 byte
- `float` – 4 bytes
- `double` – 8 bytes
- `string` – 32 bytes (may vary depending on implementation)
- `long` – typically doubles the size of the data type

To obtain the length of the array, use the formula:
```cpp
int length = sizeof(array) / sizeof(array[0]);
```

---

#### 2D Arrays
A 2D array is essentially an array of arrays, similar to a table or spreadsheet.

```cpp
dataType array[rows][columns] = {{first_row}, {second_row}, ...};
```

- Example:
```cpp
int numbers[2][5] = {{1, 2, 3, 4, 5}, {2, 4, 6, 8, 10}};
cout << numbers[0][0];  // Prints 1 (first value in the first row)
```

---

### Standard (STD)

#### Definition and Declaration
- **STD**: Standard in C++ where `cout` and `cin` reside.
  
- `cout` is used to print variables or text:
  ```cpp
  cout << "h";  // Prints "h" in the console
  ```

#### Abbreviations
- `\n` – New line
- `\r` – Carriage return (moves cursor to the beginning of the line)
- `\t` – Horizontal tab
- `\v` – Vertical tab
- `\'` – Single quotation mark
- `\"` – Double quotation mark
- `\?` – Question mark
- `\\` – Backslash

#### `cin`
`cin` is used to ask for user input, which is then assigned to a variable.

- Example:
  ```cpp
  cin >> d;  // The input value is stored in variable 'd'
  ```
  **Note**: If there’s whitespace in the input (e.g., `"Hello World"`), only the first word (`"Hello"`) will be captured. 

To handle whitespace properly, use `getline`:
```cpp
getline(cin, d);  // Captures input with whitespace
```

If using `getline` in a function, use `getchar()` before it to clear the input buffer.

---

#### Newline After `cin`
To add a blank line in the console after a `cin` statement, use:
```cpp
cin >> d;
cout << endl;  // Adds a blank line
```

---

### Using `std::` Namespace
You can either use the full `std::` prefix or use the `using` directive:

- Without `using`:
  ```cpp
  std::cout << "Hello";
  ```

- With `using`:
  ```cpp
  using namespace std;
  cout << "Hello";
  ```

---

Here is the content formatted for readability and clarity:

---

### IOStream

#### IOStream Definition
IOStream refers to the **standard input-output stream** and includes all the functions used in C++ for input and output operations. It is part of the C++ standard library, which provides functionality for reading from and writing to standard streams. A stream represents a sequence of bytes.

#### Declaration
To use IOStream in your program, include the library at the beginning of your code:

```cpp
#include <iostream>
```

This declares objects that control reading from and writing to the standard streams. The **iostream** library is object-oriented and offers input/output functionality using streams.

---

### Structures

#### Definition and Declaration
A **structure** is a collection of variables (data members) that can hold different types of data. Each member of the structure can be of a different data type.

```cpp
struct StudentsInfo {
    int studentID;
    string name;
    string section;
    int gradelvl;
} student;
```

- To access or modify a structure’s members, use the **dot (`.`)** operator:

```cpp
struct StudentsInfo student1;
student1.name = "Bob";  // Accessing and assigning a value to a member
```

- If you have multiple instances, use array-like indexing:

```cpp
struct StudentsInfo student[5];  // Declare 5 student objects
student[0].name = "Bob";  // Accessing the first student's name
student[1].name = "Joe";  // Accessing the second student's name
```

---

### Functions

#### Programming Paradigms
- **Procedural Programming**: Code is written as a sequence of statements. Often uses loops and conditional structures to repeat tasks.
- **Functional Programming**: Focuses on the use of functions to achieve more efficient and reusable code.
- **Concurrent Programming**: Programs that execute multiple tasks simultaneously.
  
#### Function Declaration
To declare a function, specify the **return type**, **function name**, and **parameter list**.

```cpp
returnType FunctionName(parameterList);
```

- **Return types**:
  - `void`: Function doesn't return a value.
  - `int`, `float`, `double`, `string`, etc.: The return type should match the data type of the value returned by the function.

Example:
```cpp
int sum(int a, int b) {
    return a + b;
}
```

- **Function Definition**:
You must declare the function before it is used and define it after.

---

#### Recursion
Recursion occurs when a function calls itself. This can be useful for problems that can be broken down into smaller sub-problems.

Example of recursion:
```cpp
void multiply() {
    multiply();  // This will cause infinite recursion unless there's a stopping condition
}
```

**Note**: Infinite recursion may cause stack overflow and is not recommended without a base case.

---

### Math

#### `cmath` / `math.h`
To use built-in math functions in C++, include the `<cmath>` header:

```cpp
#include <cmath>
```

##### Common Mathematical Functions

- **Trigonometric Functions**:
  - `cos`: Compute cosine
  - `sin`: Compute sine
  - `tan`: Compute tangent
  - `acos`: Compute arc cosine
  - `asin`: Compute arc sine
  - `atan`: Compute arc tangent
  - `atan2`: Compute arc tangent with two parameters
  
- **Hyperbolic Functions**:
  - `cosh`: Hyperbolic cosine
  - `sinh`: Hyperbolic sine
  - `tanh`: Hyperbolic tangent
  - `acosh`: Area hyperbolic cosine
  - `asinh`: Area hyperbolic sine
  - `atanh`: Area hyperbolic tangent
  
- **Exponential and Logarithmic Functions**:
  - `exp`: Compute exponential
  - `log`: Compute natural logarithm
  - `log10`: Compute base-10 logarithm
  - `log2`: Compute binary logarithm
  - `pow`: Compute power
  - `sqrt`: Compute square root
  
- **Rounding and Remainder Functions**:
  - `ceil`: Round up value
  - `floor`: Round down value
  - `round`: Round to nearest integer
  - `trunc`: Truncate value
  - `fmod`: Compute remainder of division
  
- **Other Functions**:
  - `fabs`: Compute absolute value
  - `abs`: Compute absolute value

---

### Macros / Functions

These are implemented as macros in C and as functions in C++:

#### Classification Macros / Functions
- `fpclassify`: Classify floating-point value
- `isfinite`: Check if value is finite
- `isinf`: Check if value is infinity
- `isnan`: Check if value is NaN (Not a Number)

#### Comparison Macros / Functions
- `isgreater`: Is greater than
- `isless`: Is less than
- `islessequal`: Is less than or equal
- `islessgreater`: Is less or greater

#### Macro Constants
- `INFINITY`: Represents infinity
- `NAN`: Represents Not-A-Number
- `HUGE_VAL`: Represents a large value

---

### Built-in Math Operators

Here are common arithmetic operators available in C++:

- `+` : Addition
- `-` : Subtraction
- `*` : Multiplication
- `/` : Division
- `%` : Modulus (Remainder)

---

### Additional Resources

For more information on **cmath** functions, visit [cplusplus.com reference on cmath](https://cplusplus.com/reference/cmath/).

For additional C++ libraries, visit [cplusplus.com reference](https://cplusplus.com/reference/).

---

Here is the content formatted for clarity and ease of reading:

---

### User-Defined Data Types

#### Definition
User-Defined Data Types (UDTs) are types that you, as a programmer, create to suit the needs of your program. These are the opposite of **Primitive Data Types**, which are built into the language (e.g., `int`, `char`, `float`).

---

### Enumeration

#### What is an Enumeration?
An **Enumeration** allows you to define a data type with a limited set of values. It is useful when you need to represent a specific set of options.

#### Syntax:

```cpp
enum enumeratedName {
    Value1,
    Value2,
    ... 
    ValueN
};
```

#### Example 1: Gender (2 values)

```cpp
enum Gender { Male, Female };

Gender malefemale = Male;
```

- **Gender** is the **data type**.
- **malefemale** is the **variable** that stores the value.
- **Male** is one of the **enumerated values**.

#### Example 2: Days of the Week (7 values)

```cpp
enum dotw { 
    Monday, 
    Tuesday, 
    Wednesday, 
    Thursday, 
    Friday, 
    Saturday, 
    Sunday 
};
```

- **dotw** stands for "Days of the Week."
- You can use abbreviations for enumeration names unless it's a name with 2 or fewer words.

---

### Union

#### Definition
A **Union** is similar to a structure, but with a key difference: it can only store **one value** at a time, even though it can hold multiple variables of different types. This means that a union's memory is shared among its members.

#### Syntax:
```cpp
union UnionName {
    type1 var1;
    type2 var2;
    ...
};
```

- In **unions**, the memory is allocated only for the largest data member, and all other members share this memory space.

---

### TypeDef

#### Definition
A **TypeDef** allows you to create an alias or synonym for an existing data type. It does not create a new type, but simply provides a new name for an existing one.

#### Syntax:
```cpp
typedef existingType newName;
```

- **existingType** is the original data type.
- **newName** is the alias or placeholder for the original type.

#### Example:

```cpp
typedef int score;  // 'score' is now an alias for 'int'

score x = 10;  // Equivalent to: int x = 10;
```

---

### Comments

#### Definition
Comments are used to explain and describe code. They do not affect how the code runs.

#### Syntax:
```cpp
// This is a single-line comment
```

You can also use **multi-line comments**:
```cpp
/* 
   This is a 
   multi-line comment 
*/
```

---

### Pointers

#### Background Information
Pointers are variables that store the **memory address** of another variable. Every variable is stored at a specific memory location, and the pointer holds the address of that location.

#### Memory Address
To find the memory address of a variable, use the **`&`** operator:

```cpp
int num = 22;
cout << &num;  // Prints the memory address of num
```

#### Pointers in Use
A pointer is a variable whose data type is a **pointer type**. Pointers must be initialized, and they hold addresses of other variables.

```cpp
int* piVal = nullptr;  // Declaring a pointer to an integer
piVal = &num;          // Storing the address of num in piVal
```

- `&` gives you the memory address.
- `*` is used to dereference a pointer, meaning it retrieves the value stored at the address.

#### Passing Parameters by Reference
When passing by reference, the function receives the memory address of a variable, allowing it to modify the original value.

```cpp
void swapNums(int &x, int &y) {
    int temp = x;
    x = y;
    y = temp;
}
```

- `&` means "pass by reference," i.e., pass the actual memory address.
- You can also use `*` to dereference and access values from pointers.

#### Passing by Reference vs. Passing by Value
- Passing by **value** creates a copy of the argument in the function.
- Passing by **reference** uses the original argument's memory address and modifies the value directly.

Passing by reference is typically more efficient, especially for large data structures.

#### Example:

```cpp
int i = 9;
cout << *(&i);  // Prints 9. &i gives the address, * dereferences it to get the value.
```

- **`&i`** is the address of `i`.
- **`*(&i)`** dereferences the address to return the value.

---

### FStream

#### Definition
**FStream** is a C++ library that allows you to access and manipulate files on the system. It enables reading from and writing to files.

To use **FStream**, include the header file:
```cpp
#include <fstream>
```

---

### Storage Devices

1. **Cache** - High-speed memory used to store frequently accessed data.
2. **RAM (Primary Storage)** - Temporary memory used by the CPU.
3. **Local Drive (Secondary Storage)** - Permanent storage like hard drives or SSDs.

---

### Ifstream vs. Ofstream

- **`ifstream`**: Used to **read** from files.
  ```cpp
  ifstream file;
  file.open("input.txt");
  ```

- **`ofstream`**: Used to **write** to files.
  ```cpp
  ofstream file;
  file.open("output.txt");
  ```

---

### Opening Files

To work with files, you must first **open** them. Use the `.open()` function.

```cpp
name.open("path/to/file.extension");
```

- This returns a boolean indicating whether the file exists. If it doesn't exist, **`ofstream`** will create the file.

#### Example:

```cpp
ifstream file;
file.open("input.txt");  // Opens the file to read

if (!file) {
    cout << "Error: file not found!";
}
```

- **`file.eof()`** returns `true` when the end of the file is reached.

---

### File Operations

#### Reading from Files

```cpp
string line;
while (!file.eof()) {
    getline(file, line);  // Reads a line from the file
    cout << line << endl;  // Prints the line
}
```

#### Writing to Files

```cpp
ofstream file;
file.open("output.txt");
file << "This is a new line." << endl;  // Write to file
file.close();  // Always close the file when done
```

#### File Opening Modes:

- **`ios::in`**: Open for reading.
- **`ios::out`**: Open for writing.
- **`ios::app`**: Open to append to the end of the file.

---

Here is the content formatted for clarity and readability:

---

### `#define`

#### Definition:
The `#define` preprocessor directive is used to define a **macro** or **constant**. It allows you to create a placeholder for a value or expression that can be used throughout your code.

#### Usage:
```cpp
#define x 3
```

- Now, you can use `x` in place of `3` anywhere in the code.
- This is commonly used to define constants or values that you need to use repeatedly in your program.

Example:

```cpp
if (x == 3) {
    // Perform some action
}
```

In this example, `x` represents `3`.

---

### Vectors

#### Definition:
A **vector** is a dynamic array, meaning it can grow or shrink in size as needed. Unlike arrays, the size of a vector is not fixed. 

#### Syntax:
```cpp
vector <datatype> name;
```
- The **datatype** represents the type of elements stored in the vector (e.g., `int`, `float`, etc.).

#### Header File:
To use vectors, include the header:
```cpp
#include <vector>
```

#### Operations:
Vectors support various operations, such as inserting elements, deleting elements, accessing elements, and getting the size of the vector.

##### Common Functions:

1. **`push_back(v)`**  
   Adds the value `v` to the end of the vector.  
   ```cpp
   vectorname.push_back(v);
   ```

2. **`pop_back()`**  
   Removes the last element from the vector.  
   ```cpp
   vectorname.pop_back();
   ```

3. **`size()`**  
   Returns the number of elements in the vector.  
   ```cpp
   vectorname.size();
   ```

4. **`insert(p, v)`**  
   Inserts the value `v` at position `p` (index).  
   ```cpp
   vectorname.insert(p, v);
   ```

5. **`clear()`**  
   Removes all elements from the vector.  
   ```cpp
   vectorname.clear();
   ```

6. **`assign(s, v)`**  
   Assigns the value `v` `s` times to the vector.  
   ```cpp
   vectorname.assign(s, v);  // 's' is the number of times 'v' is assigned
   ```

7. **Access Elements Using Indexing:**
   You can access elements in the vector just like an array using the index.  
   ```cpp
   vectorname[index];
   ```

   Example of printing all elements in the vector using a loop:
   ```cpp
   for(int i = 0; i < vectorname.size(); i++) {
       std::cout << vectorname[i] << std::endl;
   }
   ```

#### Initializing a Vector:
To initialize a vector with values, use the following syntax:
```cpp
vector <datatype> name({ v1, v2, v3, ... });
```

Example:
```cpp
vector<int> numbers({1, 2, 3, 4});
```

#### Erasing Elements:
You can remove elements from a vector using `erase`:

1. **Erase a single element:**
   ```cpp
   vectorname.erase(vectorname.begin() + i);
   ```
   This removes the element at index `i`.

2. **Erase a range of elements:**
   ```cpp
   vectorname.erase(vectorname.begin() + i, vectorname.begin() + j);
   ```
   This removes elements from index `i` (inclusive) to index `j` (exclusive).  
   Example:
   ```cpp
   vectorname.erase(vectorname.begin() + 0, vectorname.begin() + 3);
   ```
   This removes the elements at indexes `0, 1, 2`.

---

### 2D Vectors

#### Declaration:
A **2D vector** is a vector of vectors. The size of each row in a 2D vector can vary, which makes it more flexible than a 2D array.

To declare a 2D vector, use the following syntax:
```cpp
vector<vector<dataType>> vectorname;
```

You can also declare a 2D vector like this:
```cpp
vector<vector<dataType>> v;
```

#### Adding Values:
1. First, create a 1D vector (row).
   ```cpp
   vector<int> row;
   ```

2. Add elements to the row.
   ```cpp
   row.push_back(1);
   row.push_back(2);
   ```

3. Add the row to the 2D vector.
   ```cpp
   v.push_back(row);
   ```

The first row of the 2D vector will now be `{1, 2}`.

---

### Sets

#### Definition:
A **set** is similar to a vector, but it **does not allow duplicates**. If you try to insert a duplicate value, it will be ignored without causing an error.

#### Header File:
To use sets, include the following header:
```cpp
#include <set>
```

#### Syntax for Declaration:
```cpp
set<int> name;
```

#### Common Operations:

1. **Insertion:**
   ```cpp
   name.insert(value);
   ```

2. **Deletion:**
   ```cpp
   name.erase(value);
   ```

3. **Size:**
   ```cpp
   name.size();
   ```

4. **Find:**
   ```cpp
   name.find(value);  // Returns an iterator to the found value
   ```

5. **Clear:**
   ```cpp
   name.clear();
   ```

6. **Check if Empty:**
   ```cpp
   name.empty();
   ```

---

### Set Operations: Difference, Union, and Intersection

1. **Union**: The union of two sets combines all elements from both sets without duplicates.
   ```cpp
   set_union(setA.begin(), setA.end(), setB.begin(), setB.end(), inserter(result, result.begin()));
   ```
   - `result` is the set that will store the union of `setA` and `setB`.

2. **Intersection**: The intersection of two sets includes only the elements that are present in both sets.
   ```cpp
   set_intersection(setA.begin(), setA.end(), setB.begin(), setB.end(), inserter(result, result.begin()));
   ```

3. **Difference**: The difference of two sets contains elements present in the first set but not in the second.
   ```cpp
   set_difference(setA.begin(), setA.end(), setB.begin(), setB.end(), inserter(result, result.begin()));
   ```

These set operations use iterators to perform the operation on the sets and store the result in a third set (`result`).

---

Here's your content organized with clear headings, explanations, and examples:

---

### Iterators

#### Usage:
Iterators are used to traverse and print elements of containers like sets and vectors. They provide a flexible way to access elements in any standard container.

#### Initialization:
To initialize an iterator, the syntax is:
```cpp
type<dataType>::iterator name;
```
- `type` is either `set` or `vector`, depending on the container you're using.
- `dataType` is the type of the elements stored in the container (e.g., `int`, `string`, etc.).
- `name` is the variable name for the iterator.

#### Example:
To print elements of a set or vector using an iterator:
```cpp
for (itr = name.begin(); itr != name.end(); itr++) {
    cout << *itr << " ";
}
```
- `itr` is the iterator.
- `name` is the container (set or vector).
- `*itr` dereferences the iterator to get the current element.

#### Functions of Iterator:

| Operation   | Description |
|-------------|-------------|
| `*itr`      | Returns the element at the current position of the iterator. |
| `itr->m`    | Accesses the member `m` of the object pointed to by the iterator. Equivalent to `(*itr).m`. |
| `++itr`     | Moves the iterator to the next position. |
| `--itr`     | Moves the iterator to the previous position. |
| `itr + i`   | Moves the iterator by `i` positions. |

#### Example Code:
```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> numbers = {1, 2, 3, 4, 5};
    vector<int>::iterator itr;

    for (itr = numbers.begin(); itr != numbers.end(); itr++) {
        cout << *itr << " ";
    }
    cout << endl;

    return 0;
}
```
This will output: `1 2 3 4 5`

---

### Beginning the Code

#### Information:
To start a C++ program, you need to include the necessary header files, use the `std` namespace (optional), and define the `main()` function.

#### Basic Structure:
```cpp
#include <iostream>
using namespace std;

int main() {
    // Your code goes here
}
```

- The `#include <iostream>` directive includes the standard input-output stream library.
- `using namespace std;` allows you to avoid writing `std::` before standard library functions and objects like `cout`, `cin`, etc.

Alternatively, you can use `printf()` instead of `cout` for output:
```cpp
#include <cstdio>
int main() {
    printf("Hello, World!\n");
}
```

---

### Control Flow: `Pass`, `Break`, `Continue`, and `Null`

#### `Break`:
The `break` statement is used to exit a loop or switch statement prematurely.

Example:
```cpp
for (int i = 0; i < 10; i++) {
    if (i == 5) {
        break; // Breaks out of the loop when i equals 5
    }
    cout << i << " ";
}
```
Output: `0 1 2 3 4`

#### `Continue`:
The `continue` statement skips the current iteration of the loop and proceeds with the next iteration.

Example:
```cpp
for (int i = 0; i < 10; i++) {
    if (i == 5) {
        continue; // Skips the iteration when i equals 5
    }
    cout << i << " ";
}
```
Output: `0 1 2 3 4 6 7 8 9`

#### `Pass`:
In C++, there is no `pass` statement like in Python. However, you can define your own `pass` using a macro:
```cpp
#define pass (void)0
```
This effectively does nothing and is often used as a placeholder in loops or functions.

#### `NULL`:
`NULL` is a constant that represents the integer value `0`. It can be used to initialize pointers.

Example:
```cpp
int* ptr = NULL;  // ptr is a null pointer, pointing to nothing
```

---

### Other Containers

#### Stack (LIFO - Last In, First Out)

A **stack** works like a stack of plates where the last plate added is the first one to be removed.

#### Usage:
```cpp
#include <stack>
```

#### Stack Operations:

| Operation                | Description |
|--------------------------|-------------|
| `stack<dataType> name;`   | Creates a stack. |
| `name.push(value);`       | Adds `value` to the stack. |
| `name.pop();`             | Removes the top element of the stack. |
| `name.empty();`           | Checks if the stack is empty. |
| `name.size();`            | Returns the number of elements in the stack. |
| `name.top();`             | Returns the top element of the stack. |

Example:
```cpp
stack<int> s;
s.push(1);
s.push(2);
cout << s.top() << endl;  // Outputs: 2
s.pop();
cout << s.top() << endl;  // Outputs: 1
```

---

#### Queue (FIFO - First In, First Out)

A **queue** works like a line at a checkout counter: the first person in line is the first one served.

#### Usage:
```cpp
#include <queue>
```

#### Queue Operations:

| Operation                | Description |
|--------------------------|-------------|
| `queue<dataType> name;`   | Creates a queue. |
| `name.push(value);`       | Adds `value` to the queue. |
| `name.pop();`             | Removes the element from the front of the queue. |
| `name.front();`           | Accesses the front element of the queue. |
| `name.back();`            | Accesses the back element of the queue. |
| `name.size();`            | Returns the number of elements in the queue. |

Example:
```cpp
queue<int> q;
q.push(1);
q.push(2);
cout << q.front() << endl;  // Outputs: 1
q.pop();
cout << q.front() << endl;  // Outputs: 2
```

---

#### Map (Associative Container)

A **map** is a collection of key-value pairs, where keys are unique, and each key is associated with a value. This is similar to Python dictionaries.

#### Usage:
```cpp
#include <map>
```

#### Map Operations:

| Operation                    | Description |
|------------------------------|-------------|
| `map<KeyType, ValueType> name;` | Creates a map. |
| `name["key"] = "value";`      | Adds a key-value pair to the map. |
| `name.insert({key, value});`  | Inserts a key-value pair into the map. |
| `name.find(key);`             | Finds the key in the map. |
| `name.size();`                | Returns the number of key-value pairs. |
| `name.clear();`               | Removes all elements from the map. |

#### Iterators for Map:
```cpp
for (itr = name.begin(); itr != name.end(); itr++) {
    cout << itr->first << " " << itr->second << endl;
}
```

Alternatively, you can use a range-based for loop:
```cpp
for (const auto& pair : name) {
    cout << pair.first << " " << pair.second << endl;
}
```

---

### Preprocessing Instructions

C++ Preprocessing Instructions are directives used by the compiler to perform actions before the actual compilation begins.

#### Common Directives:

- **`#include`**: Includes a header file.
- **`#define`**: Defines a macro or constant.
- **`#ifdef` / `#ifndef`**: Conditional compilation based on whether a macro is defined.
- **`#if` / `#else` / `#elif`**: Conditional compilation based on expressions.
- **`#endif`**: Ends a conditional block.
- **`#error`**: Generates a compilation error.
- **`#pragma`**: Provides special instructions to the compiler.

#### Example of Conditional Compilation:
```cpp
#ifdef DEBUG
    #define LOG_LEVEL 3
#else
    #define LOG_LEVEL 1
#endif
```

---

### Classes

#### Definition:
A **class** is a blueprint for creating objects (instances). It defines properties and methods that the objects will have.

Example:
```cpp
class MyClass {
public:
    int myVar;
    void myFunction() {
        cout << "Hello, World!" << endl;
    }
};

int main() {
    MyClass obj;
    obj.myVar = 5;
    obj.myFunction();
    return 0;
}
```

---

### Auto Data Type

The `auto` keyword automatically determines the data type of a variable.

Example:
```cpp
auto x = 10;      // x is of type int
auto y = 3.14;    // y is of type double
auto z = "text";  // z is of type const char*
```

---

### Splitting Words of Strings

You can split a string into words using `istringstream` from the `<sstream>` library.

```cpp
#include <sstream>
#include <iostream>
using namespace std;

int main() {
    string text = "Hello World";
    istringstream iss(text);
    string

 word;

    while (iss >> word) {
        cout << word << endl;
    }

    return 0;
}
```

---

### Header Files

Header files have the `.h` or `.hpp` extension and contain declarations that are shared across multiple source files.

---

### Namespaces

Namespaces help organize code and prevent naming conflicts.

#### Example:
```cpp
namespace MyNamespace {
    int myVar = 0;
}

int main() {
    cout << MyNamespace::myVar << endl;
    return 0;
}
```

#### Nested Namespaces:
```cpp
namespace A {
    namespace B {
        int x = 5;
    }
}

int main() {
    cout << A::B::x << endl;  // Accessing x from nested namespaces
    return 0;
}
```

---

### Additions Required

- **Quiz (A)**: In Progress
- **Class (A)**: In Progress
- **Header Files**: In Progress

---

### Change Requests
To request a change or addition, please fill out the form at: [Change Request Form](https://forms.gle/EgJdm79RtZKafHUk7).

---