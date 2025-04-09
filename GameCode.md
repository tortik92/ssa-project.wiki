## What is GameCode?
GameCode is a self-written programming language to control our pads. Its syntax is largely the same as JavaScript's, a very easy-to-learn web programming language.

## Getting started
The runtime environment should already be loaded on the microcontroller. To start running games, simply send the GameCode to the main module via our smartphone application.

If the runtime is not installed, pull this repository, open the `/interpreter` section with Visual Studio Code and PlatformIO installed, and upload it via PlatformIO.

[Note: for PlatformIO not to confuse microcontrollers, only one microcontroller should be plugged in when uploading the runtime]

## Syntax
As already said, the GameCode syntax resembles JavaScript, but there are some key differences:
1. Only objects are supported. Arrays and any kind of custom data structures are not planned.
2. Values of different types cannot be compared.
3. Floating point numbers are not supported. Divisions return the quotient, any remainder is lost.
4. Functions cannot be declared, the only ones to call are the ones built in.
5. Logical operators are different: `&&` is `and` and `||` is `or` (there is no `!`).
6. There is no ASI (automatic semicolon injection), and a semicolon is expected at the end of every statement.

Here is an example of how the GameCode language looks like:
```js
let something;
something = "anything";
const three = 3;

if (something == null) {
  print("hello");
} else {
  let obj = {
    num:5,
    boolVal
  };
  obj.boolVal = true;

  let i = 0;
  while (i < 3) {
    print(obj.num);
    i = i + 1;
    if (i = 2) {
      print("i = 2");
      break;
    }
  }
}
```

## Variables & Data types
There are two keywords to declare variables, `let` and `const`.
Supported types are `null`, `boolean`, `number`, `string`, and `object`. `Object`s will be discussed in their own section

Note that variable names cannot be the same as function names, so `let print = 5;` will throw an error because the function `print()` already exists. See below for available functions. Other unavailable names are `true`, `false` and `null`.

```js
let a = 5;
let b;
b = a;

let trueVal = true;
const nullVal = null;

const hello = "world!";
```

## Arrays
`Array`s are containers for sequentially stored data of the same type, which are called elements. In the example seen below, the `array` `arr` has three elements, which can be accessed by their index: `arr[0]`, `arr[1]` and `arr[2]`. `Array`s are declared by a `[` and `]`. The end of a element value is marked by a `,` except the last element. 

```js
const arr = ["Hello", " ", "World", "!"];

arr[1] = ", ";
```

## Objects
`Object`s are containers for data values, which are called properties. In the example seen below, the `object` `obj` has three properties: `x`, `y` and `z`. `Object`s are declared by a `{` and `}`. The end of a property is marked by a `,` except the last property. 

There are two ways of defining a property: `key: value` or just `key`.

```js
const obj = {
  x: 5,
  y,
  z: "Z"
};

obj.y = false;
```


## Operators
There are four groups of operators in GameCode:
1. Logical operators (`and`, `or`)
2. Relational operators (`<`, `<=`, `>`, `>=`, `==`, `!=`)
3. Assignment operator (`=`) [already seen above]
4. Arithmetic operators (`+`, `-`, `*`, `/`, `%`)
```js
if (3 + 1 <= 5 and 5 % 2 != 6) {
  const result = 6 / 3 == 2;
}
```

## If...Else
To check if a condition is met, an `if` clause is needed. If this condition evaluates to `true`, the statements in the block following the parentheses are executed. If an `else` statement is found after the closing brace and the condition evaluates to `false`, the `else` block is instead executed. After that, the program continues normally.

```js
if (CONDITION) {
  [STATEMENTS IF CONDITION TRUE]
}

if (CONDITION) {
  [STATEMENTS IF CONDITION TRUE]
} else {
  [STATEMENTS IF CONDITION FALSE]
}
```

## Loop
There is only one loop in the GameCode programming language: the `while` loop. It loops over the statements in the braces below as long as the condition in its parentheses is met. If an early exit is needed, the loop can be broken instantly with the `break` statement.

```js
while(CONDITION) {
  [STATEMENTS]
  if(SPECIAL_CONDITION) {
    break;
  }
}
```

## Functions
### `print`
`print` takes one argument and prints it out onto the Serial communication port.
```js
print(5);
print("Hello, world!");
print({key1: 1, key2: "value"});
```

### `random`
`random` generates a random integer between `min` (inclusive) and `max` (exclusive). If only one argument is provided, it is treated as `max` with `min` defaulting to `0`.
```js
random(10);      // Generates a random number between 0 and 10
random(5, 15);   // Generates a random number between 5 and 15
```

### `playSound`
`playSound` plays a sound given a `soundVal`, `soundLen`, and an optional `padIndex`. If `padIndex` is omitted, the sound is played on any available pad.
```js
playSound(3, 500);      // Plays sound 3 for 500ms
playSound(2, 1000, 1);  // Plays sound 2 for 1000ms on pad 1
```

### `playCorrectActionJingle`
`playCorrectActionJingle` plays a jingle indicating a correct action. Optionally, a `padIndex` can be provided.
```js
playCorrectActionJingle();     // Plays the jingle on any pad
playCorrectActionJingle(2);    // Plays the jingle on pad 2
```

### `playWrongActionJingle`
`playWrongActionJingle` plays a jingle indicating a wrong action. Optionally, a `padIndex` can be provided.
```js
playWrongActionJingle();    // Plays the jingle on any pad
playWrongActionJingle(3);   // Plays the jingle on pad 3
```

### `playWinnerJingle`
`playWinnerJingle` plays a winner jingle. Optionally, a `padIndex` can be provided.
```js
playWinnerJingle();    // Plays the winner jingle on any pad
playWinnerJingle(4);   // Plays the winner jingle on pad 4
```

### `playLoserJingle`
`playLoserJingle` plays a loser jingle. Optionally, a `padIndex` can be provided.
```js
playLoserJingle();    // Plays the loser jingle on any pad
playLoserJingle(1);   // Plays the loser jingle on pad 1
```

### `waitForPlayerOnPad`
`waitForPlayerOnPad` waits for a player to step on a specific pad. If no `padIndex` is provided, it defaults to any pad.
```js
waitForPlayerOnPad();   // Waits for a player on any pad
waitForPlayerOnPad(2);  // Waits for a player on pad 2
```

### `waitForPlayerOnAnyPad`
`waitForPlayerOnAnyPad` waits for a player to step on any active pad. This function does not take any arguments.
```js
waitForPlayerOnAnyPad();  // Waits for a player on any pad
```

### `waitForPlayersOnAllActivePads`
`waitForPlayersOnAllActivePads` waits for players to step on all active pads. This function does not take any arguments.
```js
waitForPlayersOnAllActivePads();  // Waits for all active pads to be occupied
```

### `isPadOccupied`
`isPadOccupied` checks whether a specific pad is occupied and returns a boolean value.
```js
isPadOccupied(2);  // Returns true if pad 2 is occupied, false otherwise
```


