
![main_module](https://github.com/user-attachments/assets/47fde551-585a-4ee1-8a7e-6b9a07f27a5b)
# Idea
The firmware that runs on the Main Module microcontroller contains a runtime environment that interprets the commands given as input to do different things with the Pads. This way, everybody can develop their own games by sending the necessary GameCode files to the Main Module via our smartphone app.

***

# How it works
Every time a user sends a program to the Main Module, the following things will be done:
1. The Main Module (the microcontroller the Interpreter runs on) receives an input via Bluetooth Low Energy (BLE)
2. The Lexer then searches the code for keywords and splits the program into tokens
3. The Parser then analyzes the code for syntactical errors and builds an Abstract Syntax Tree (AST)
4. The code gets executed based on the AST, and if an error occurs, the Interpreter sends an error message to the connected app on your smartphone via BLE.

