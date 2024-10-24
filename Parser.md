
![main_module](https://github.com/user-attachments/assets/47fde551-585a-4ee1-8a7e-6b9a07f27a5b)
# Idea
The parser interprets the given input to execute code on the mats. It gets the input from the server (the data holder) and loads it.

***

# Logic
The parser consists of two parts:
* The tokenizer is like an encyclopedia, that only searches for keywords.
* The interpreter checks the code and runs it in C++.

***

# Implementation

    Note: For the sake of readability, scope resolutions (::) have been omitted in this documentation, the code might look slightly different.

## InputStream
### `string getFileLocation()`

**Description**

The `getFileLocation` method within the `InputStream` class prompts the user to input a file name through the console (`cin`). It reads the user-provided file path and returns it as a `string`.

**Parameters**

This method does not take any parameters.

**Return value**

`string`: Returns the file path entered by the user.

### `void readFile()`

**Description**

The `readFile` method in the `InputStream` class manages the process of reading and processing a file. It utilizes the `getFileLocation` method to retrieve a file path from the user and then attempts to read and interpret the contents of the file.

**Parameters**

This method does not take any parameters.

**Return value**

This method does not return a value but performs file reading and parsing operations.

The code functionality includes:

* Obtaining a file path from the user via `getFileLocation`.
* Opening and reading the specified file using `ifstream`.
* Validating the file signature and its initial line length.
* Extracting information from the file, such as a file signature and the number of pads.
* Determining the number of lines in the file and storing them in an array.
* Invoking a Parser object to interpret the content read from the file.
* Properly handling exceptions related to file reading, validation, and parsing errors.

The `readFile` method incorporates the following supporting functions:

* `getFileLocation`: Retrieves the file path from the user.
* `validateFileSignature`: Verifies the correctness of the file signature.

Error handling involves throwing exceptions (`invalid_argument` or `exception`) when encountering issues such as an invalid file name, file signature, or length mismatch in the first line of the file. It ensures proper cleanup by closing the file stream and de-allocating memory for the inputArray after use.

Overall, this code section manages the reading of a file, validates its content, and delegates the interpretation of the file's content to a Parser object, ensuring proper error handling and cleanup throughout the process.

## Parser
### `void interpret(size_t len, string* code)`
**Description**

The interpret function within the Parser class analyzes and executes a sequence of instructions provided as an array of strings (`code`). It parses specific keywords and executes corresponding actions or controls the program flow based on the input.

The code provided performs the following tasks:

* Iterates through the input lines of code.
* Tokenizes each line to identify instructions and parameters.
* Recognizes keywords like `if`, `goto`, `reset` and various function calls to manage a set of `Pad` objects.

The functionality breakdown:

* Handles conditional statements (`if`) to determine program flow based on specific conditions.
* Processes statements related to controlling program execution (`goto`, `reset`).
* Executes functions associated with managing `Pad` objects like speaking (`say`), playing music (`play_music`), triggering alarms (`alarm`), waiting (`wait`, `wait_until_pads_occupied`), and deactivating pads (`deactivate`).

The interpret function is supported by auxiliary methods:

* `tokenize`: Splits a line of code into tokens for further processing.
* `stripComments`: Removes comments from a line of code.
* `parseIfStatement`: Parses and evaluates conditional statements.
* `parseGotoStatement`: Parses and evaluates the target line number for goto statements.
* `parseOperator`: Extracts operands from a statement based on an operator.
* `deactivateActivePad`: Deactivates a specific Pad object and updates the list of active pads.

The code ensures error handling by throwing exceptions when encountering invalid statements, missing tokens, or incorrect syntax in the input code. It maintains control flow by manipulating the loop index and provides console outputs for certain actions.

The overall design aims to interpret a simplified programming language, executing commands based on keywords while managing and manipulating `Pad` objects within the program.

**Parameters**

`size_t len`: The length of the code array.

`string* code`: A pointer to an array of strings representing the program instructions.

**Return value**

This function does not return a value.

## Expression

### `int parseExpression(string input)`

#### **Description**

The `parseExpression` method in the `Expression` class processes an input expression by removing whitespaces and then calls the expression method to evaluate the expression, returning the result as an `int`.

#### **Parameters**

`string input`: The expression to be parsed and evaluated.

**Return value**

`int`: Result of the evaluated expression.

### `int expression(string input, size_t offset)`

**Description**
The expression method in the Expression class evaluates arithmetic expressions by handling addition and subtraction operations. It identifies operators (`+`, `-`) and parentheses to perform calculations and returns the resulting value as an `int`.

**Parameters**

`string input`: The expression to be evaluated.
`size_t offset`: The starting position in the expression (default: `0`).

**Return value**

`int`: Result of the evaluated expression.

The expression method facilitates the following functionalities:

* Identifying the positions of addition (`+`) and subtraction (`-`)operators within the expression.
* Managing parentheses and nested expressions for addition and subtraction.
* Utilizing the term method to handle multiplication and division operations.
* Displaying intermediate results for debugging purposes.

This method is crucial for evaluating mathematical expressions and operates recursively based on operator precedence and parentheses.

### `int term(string input, size_t offset)`

**Description**
The term method in the `Expression` class handles multiplication and division operations within an expression. It identifies the positions of multiplication (`*`) and division (`/`) operators to perform calculations and returns the resulting value as an int.

**Parameters**

`string input`: The expression segment involving multiplication and division.
`size_t offset`: The starting position in the expression (default: 0).

**Return value**

`int`: Result of the evaluated term.

The term method manages the following actions:

* Locating the positions of multiplication and division operators.
* Calling the factor method to handle factors within the term.
* Outputting intermediate results to the console for debugging purposes.

This method contributes to evaluating arithmetic expressions by managing multiplication and division operations according to their precedence.
### `int factor(string input, size_t offset)`

**Description**
The factor method in the `Expression` class handles factors within an expression, including parentheses and numerical values. It identifies and evaluates factors like expressions enclosed in parentheses or numerical values, returning the result as an `int`.

**Parameters**

`string input`: The expression segment containing factors.
`size_t offset`: The starting position in the expression (default: `0`).

**Return value**

`int`: Result of the evaluated factor.

The factor method accomplishes the following tasks:

* Locating and evaluating expressions enclosed within parentheses.
* Processing numerical values or calling the `parseNumber` method for further evaluation.
* Throwing exceptions for syntax errors or missing parentheses.

This method plays a vital role in handling different factors within an arithmetic expression, enabling nested calculations and error handling.

### `int parseNumber(string numberAsString, bool requiredPositive)`

**Description**

The `parseNumber` method in the `Expression` class converts a string representation of a number or specific expressions into an int. It handles various scenarios like accessing variables, generating random numbers, and parsing numerical values, validating their positivity if required.

**Parameters**

`string numberAsString`: The string representation of a number or expression.
`bool requiredPositive`: Indicates if the number must be positive (default: `false`).

**Return value**

`int`: Parsed numerical value based on the input.

The `parseNumber` method performs the following actions:

* Processing special expressions (`ACTIVE_COUNT`, variables, `random()`).
* Handling leading/trailing spaces and unwanted characters in numerical strings.
* Validating positivity if required and handling exceptions for invalid inputs.

This method provides versatility in parsing numerical expressions or accessing predefined values within the arithmetic context.

### `int parseNumber(string number, bool requiredPositive, int maxValue)`

**Description**

The overloaded `parseNumber` method in the Expression class parses a number or expression and ensures the parsed value does not exceed a specified maximum value.

**Parameters**

`string number`: The string representation of a number or expression.
`bool requiredPositive`: Indicates if the number must be positive (default: false).
`int maxValue`: The maximum allowable value for the parsed number.

**Return value**

`int`: Parsed numerical value based on the input within the specified maximum limit.

This method extends the functionality of `parseNumber` by incorporating a maximum value constraint, throwing an exception if the parsed value exceeds the specified limit.
