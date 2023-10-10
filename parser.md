## Idea
The parser interprets the given input to execute code on the mats. It gets the input from the server (the data holder) and loads it.

***

## Logic
The parser consists of two parts:
* The tokenizer is like an encyclopedia, that only searches for keywords.
* The just-in-time compiler checks the code and runs it in C++.

***

## Usage
### `std::string getFileLocation()`
**Description**

Asks for a file path via the CLI

**Parameters**

none

**Return value**

the file path

### `std::string* readFile(std::string filePath)`
**Description**

Reads from the file from the path provided by the function parameter, if it finds the file, it checks for following input:
* If the file signature (the first three bytes) is not 72, 65 and 74 (as unsigned integers), it throws an invalid file signature error.
* If the file signature is correct, it returns an array of strings, excluding the file signature.

**Parameters**

`std::string filePath`: the file path

**Return value**

A reference to a string array of the input data, excluding the first line (the file signature).
