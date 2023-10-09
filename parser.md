## Idea
The parser interprets the given input to execute code on the mats. It gets the input from the server (the data holder) and loads it.

***

## Logic
The parser consists of two parts:
* The tokenizer is like an encyclopedia, that only searches for keywords.
* The parser checks for syntactic correctness.

***

## Usage
### `string* readFile()`
**Description**

    Asks for a filename via console input, if it finds it, it checks for following input:
    * If the file signature (the first three bytes) is not 72, 65 and 74 (as unsigned integers), it throws an invalid file signature error.
    * If the file signature is correct, it returns an array of strings, excluding the file signature.

**Parameters**

    none

**Return value**

    A reference to a string array of the input data, excluding the first line (the file signature).
