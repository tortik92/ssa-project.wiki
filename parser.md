# parser
The readfile function asks for a filename via console input, if it finds it, it checks for following input:
* If the file signature (the first three bytes) is not 72, 65 and 74 (as unsigned integers), it throws an invalid file signature error.
* If the file signature is correct, it returns an array of strings, excluding the file signature.
