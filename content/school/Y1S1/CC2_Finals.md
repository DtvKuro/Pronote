# CC2 Fundamentals of Programming — Finals

> Covers: Midterm recap (history of Java, sequence, selection, iteration, problem-solving tools, parsing, ASCII) · Characters (char, ASCII casting, operators on char, Character class methods, char comparison) · String methods (length, charAt, substring, equals / equalsIgnoreCase, contains, toUpperCase / toLowerCase, trim, replace, looping through a String) · Performance Task 11 (String problems) · 1D arrays (declare, create, initialize, index, .length, loops) · 2D arrays (rows and columns, [row][col], nested loops, row and column sums) · Performance Task: 1D and 2D arrays · The final exam menu program and model written answers

> **How to use this:** The final covers **everything from the history of Java to 2D arrays**. Section 1 is a short recap of the midterm (the full notes are in the Midterm reviewer). Sections 2–7 are the new finals lessons. Every code block shows its **expected output**, and every output in this reviewer was checked by running the code. Items marked **📌** are worked problems from your performance tasks or are very likely on the exam. Section 8 is the actual final exam: the menu program skeleton and a **model answer for every "Display your answer" item**. One mixed **Quick Check** quiz is at the very end. Anything marked **(added)** is not in the slides but you need it to write working code.

---

## 1. Midterm Recap (the final covers these too)

The final exam program has one menu choice per topic, so you still need the midterm topics. This is the short version.

| Topic | What to remember |
|---|---|
| **Java history** | **James Gosling**, early 1990s, **Green Project**. Names: **Greentalk (.gt) → Oak → Java** (Oak was trademarked by Oak Technologies; Java = espresso bean). Java 1.0 in **1995**. **Sun Microsystems** made it; **Oracle** bought Sun in **2010** |
| **How Java runs** | `.java` → **javac** → `.class` (**bytecode**) → **JVM** → output. "Write once, run anywhere" |
| **Sequence** | Statements run **one after another, top to bottom**. No skipping, no repeating |
| **Selection** | Choose a path with a condition: **if, if-else, if-else-if ladder, nested if, switch** |
| **Iteration** | Repeat while a condition is true: **for, while, do-while** (and nested loops) |
| **Problem-solving tools** | **Algorithm** (steps in plain English), **Pseudocode** ("false code"), **Flowchart** (shapes + arrows) |
| **Flowchart symbols** | Oval = start/end · Rectangle = process · Parallelogram = input/output · Diamond = decision · Circle = connector · Arrows = flow |
| **Scanner** | `import java.util.Scanner;` · `nextInt()`, `nextDouble()`, `nextLine()` (whole line), `next()` (one word) |
| **Parsing** | String → number: `Integer.parseInt`, `Double.parseDouble`, `Float.parseFloat`, `Boolean.parseBoolean` |
| **ASCII** | `(int) 'A'` = **65**, `(int) 'a'` = **97**, `(int) '0'` = **48**, space = **32**. `(char) 65` = `'A'` |
| **Integer division** | `7 / 2` = **3** (decimal is cut off). `(double) 7 / 2` = **3.5** |

> 🔑 The **nextLine() after nextInt()** problem from the midterm matters a lot in the final exam program. See Section 8.

---

## 2. Characters in Java (Week 10–11)

### The `char` Data Type
**Character manipulation** is the process of **accessing, converting, checking, and comparing** single characters in a Java program.

A `char` stores **one** character: a letter, a digit, or a symbol.

```java
char letter = 'A';
char number = '5';
char symbol = '@';
```

> 🔑 A **char** uses **single quotes** `'A'`. A **String** uses **double quotes** `"A"`. This is how you tell them apart.

| | `char` | `String` |
|---|---|---|
| Quotes | Single `'A'` | Double `"A"` |
| Holds | Exactly **one** character | A **sequence** of characters (0 or more) |
| Kind | **Primitive** type | **Object** (a class) |
| Example | `char grade = 'B';` | `String name = "John Paul";` |

> ⚠️ `'5'` (a char) is **not** the number 5. Its ASCII value is **53**. `'0'` is **48**.

### Operators on `char` 📌
**Yes, you can use Java operators on char variables.** Java treats a char as its **number (Unicode/ASCII value)** when you do math or comparisons with it.

```java
char a = 'A';
char b = 'C';

System.out.println("Arithmetic Operator: " + (a + b));
System.out.println("Comparison Operator: " + (a > b));
System.out.println("Unary Operator: " + (-a));
System.out.println("Logical Operator: " + (!(a > b)));
```
Output:
```
Arithmetic Operator: 132
Comparison Operator: false
Unary Operator: -65
Logical Operator: true
```
- `a + b` = 65 + 67 = **132** (a number, not "AC").
- `a > b` = 65 > 67 = **false**.
- `-a` = **-65**.
- `!(a > b)` = !false = **true**.

**char + char vs String + String**
```java
char a = 'A';       char b = 'C';
System.out.println(a + b);      // 132  (adds the ASCII numbers)

String x = "A";     String y = "C";
System.out.println(x + y);      // AC   (joins the text)
```

> ⚠️ `'A' + 'B'` prints **131**, but `"" + 'A' + 'B'` prints **AB**. Once a String appears on the left, `+` means **join**.

### Converting Between char and ASCII
**ASCII** = **American Standard Code for Information Interchange**. It gives every character a number so computers can store text.
- Original ASCII: **128** characters (**0–127**).
- **Extended ASCII** adds **128–255** (special symbols, accented letters).
- Java stores chars as **Unicode**. **Unicode** is a standard that represents characters from **many languages and symbol systems** using number codes. It matches ASCII for the standard characters.

**char → ASCII number:** cast to `int`
```java
char c = 'A';
int ascii = (int) c;                    // cast char to int
System.out.println("ASCII value of " + c + " is " + ascii);
// ASCII value of A is 65
```

**ASCII number → char:** cast to `char`
```java
int ascii = 65;
char c = (char) ascii;
System.out.println("Character for ASCII " + ascii + " is " + c);
// Character for ASCII 65 is A
```

**Values worth memorizing**

| Character | ASCII | Character | ASCII |
|---|---|---|---|
| `'A'` | **65** | `'a'` | **97** |
| `'Z'` | **90** | `'z'` | **122** |
| `'0'` | **48** | `'9'` | **57** |
| space `' '` | **32** | | |

> 🔑 Lowercase = uppercase **+ 32**. `(char) ('A' + 32)` = `'a'`. The next letter is **+ 1**: `(char) ('A' + 1)` = `'B'`.

### Character Class: Converting Case
`Character` is a **built-in Java class** for working with **single characters**.

| Method | Purpose | Example | Result |
|---|---|---|---|
| `Character.toUpperCase()` | Converts to uppercase | `'a'` | `'A'` |
| `Character.toLowerCase()` | Converts to lowercase | `'B'` | `'b'` |

```java
char letter = 'j';
System.out.println(Character.toUpperCase(letter));
System.out.println(Character.toLowerCase('P'));
```
Output:
```
J
p
```

> ⚠️ A char that is not a letter stays the same: `Character.toUpperCase('5')` is still `'5'`.

### Character Class: Checking Characters
These methods **return a boolean** (`true` or `false`).

| Method | Checks whether the character is… | Example | Result |
|---|---|---|---|
| `Character.isLetter()` | a **letter** | `'A'` | `true` |
| `Character.isDigit()` | a **digit** (0–9) | `'7'` | `true` |
| `Character.isWhitespace()` | **whitespace** (space, tab, new line) | `' '` | `true` |

```java
char a = 'K';
char b = '8';
char c = ' ';

System.out.println(Character.isLetter(a));
System.out.println(Character.isDigit(b));
System.out.println(Character.isWhitespace(c));
```
Output:
```
true
true
true
```

> ⚠️ `Character.isLetter('5')` is **false** and `Character.isDigit('A')` is **false**. A symbol like `'@'` is neither a letter nor a digit.

### Character Comparison
**Character comparison** checks whether two characters are **equal**, or **which one comes first**, by comparing their **Unicode values**. For chars, `==` works fine because char is a primitive.

| Operator | Meaning | Example |
|---|---|---|
| `==` | Equal to | `'A' == 'A'` → true |
| `!=` | Not equal to | `'A' != 'B'` → true |
| `>` | Greater than | `'B' > 'A'` → true |
| `<` | Less than | `'A' < 'B'` → true |

```java
char first = 'A';
char second = 'B';

System.out.println(first == second);
System.out.println(first != second);
System.out.println(first < second);
```
Output:
```
false
true
true
```

> ⚠️ Lowercase letters have **bigger** numbers than uppercase ones. `'a' > 'Z'` is **true** (97 > 90).

### Parsing (Week 10–11 lesson, review)
**Parsing** = converting a **String** into another data type (int, double, float, boolean). User input often comes in as text, so you parse it to do math.

| Method | Converts a String into |
|---|---|
| `Integer.parseInt(s)` | `int` |
| `Double.parseDouble(s)` | `double` (decimal number) |
| `Float.parseFloat(s)` | `float` (single-precision decimal) |
| `Boolean.parseBoolean(s)` | `boolean` (true / false) |

```java
String str = "50";
String str1 = "50";
int num = Integer.parseInt(str);
int num1 = Integer.parseInt(str1);
int result = num + num1;
System.out.println(result);                 // 100   ("50" + "50" without parsing = 5050)

String price = "150.75";
double convertedPrice = Double.parseDouble(price);
System.out.println(convertedPrice + 50);    // 200.75

String temperature = "36.5";
float convertedTemperature = Float.parseFloat(temperature);
System.out.println(convertedTemperature + 1.5f);   // 38.0

boolean flag = Boolean.parseBoolean("true");
System.out.println(flag);                   // true
```

> ⚠️ **(added)** `Integer.parseInt("12.5")` or `Integer.parseInt("abc")` crashes with a **NumberFormatException**. `Boolean.parseBoolean` returns **true** only for "true" (any case); anything else, like "yes", gives **false**.

> 🔑 **Parsing vs casting:** use **parse** to turn a **String** into a number. Use a **cast** like `(int)` to turn a **char** into its ASCII number, or a double into an int.

---

## 3. String Methods (Week 10–11)

A **String** is a **sequence of characters** used to store text: names, words, sentences, usernames, passwords. Java gives built-in String methods to **access, search, compare, and modify** text.

```java
String name = "John Paul";
String course = "BSIT";
String password = "Java123";
```

### Quick Reference

| Method | Returns | Example | Result |
|---|---|---|---|
| `length()` | Number of characters (**spaces and symbols count**) | `"John Michael".length()` | `12` |
| `charAt(i)` | The char at index `i` (**starts at 0**) | `"HELLO".charAt(3)` | `'L'` |
| `substring(start, end)` | Text from `start` **up to but not including** `end` | `"PROGRAMMING".substring(0, 4)` | `"PROG"` |
| `substring(start)` | Text from `start` **to the end** | `"PROGRAMMING".substring(4)` | `"RAMMING"` |
| `equals(s)` | true if same text, **case-sensitive** | `"Java".equals("java")` | `false` |
| `equalsIgnoreCase(s)` | true if same text, **ignores case** | `"Java".equalsIgnoreCase("java")` | `true` |
| `contains(s)` | true if the text is found inside | `"PROGRAMMING".contains("GRAM")` | `true` |
| `toUpperCase()` | A **new** String in capitals | `"Java Programming".toUpperCase()` | `"JAVA PROGRAMMING"` |
| `toLowerCase()` | A **new** String in small letters | `"Java Programming".toLowerCase()` | `"java programming"` |
| `trim()` | Removes spaces at the **start and end only** | `"   John Paul   ".trim()` | `"John Paul"` |
| `replace(old, new)` | Replaces **every** match | `"banana".replace('a', 'o')` | `"bonono"` |

### A. `length()`: Number of Characters
```java
String name = "John Michael";
System.out.println(name.length());     // 12
```
There are **12** characters, **including the space** between John and Michael.

### B. `charAt()`: One Character by Index
The **first** character is at index **0**, not 1.

| J | A | V | A |
|---|---|---|---|
| index 0 | index 1 | index 2 | index 3 |

```java
String word = "HELLO";
System.out.println(word.charAt(0));    // H
System.out.println(word.charAt(3));    // L
```

> 🔑 First character: `s.charAt(0)`. **Last** character: `s.charAt(s.length() - 1)`. For "HELLO", length is 5, so the last index is **4**.

> ⚠️ **(added)** `"HELLO".charAt(5)` crashes with **StringIndexOutOfBoundsException**. Valid indexes are 0 to length − 1.

### C. `substring()`: Part of a String
```java
String word = "PROGRAMMING";
System.out.println(word.substring(0, 4));   // PROG
System.out.println(word.substring(4));      // RAMMING
```
- `substring(0, 4)` takes indexes **0, 1, 2, 3**. Index 4 is **not included**.
- `substring(4)` takes index 4 **to the end**.

> 🔑 Number of characters taken = **end − start**. `substring(0, 4)` gives 4 characters.

### D. `equals()` and `equalsIgnoreCase()`: Comparing Strings
```java
String a = "Java";
String b = "java";
System.out.println(a.equals(b));             // false (case matters)
System.out.println(a.equalsIgnoreCase(b));   // true  (case ignored)
```

> ⚠️ **Do not use `==` to compare String text.** For Strings, `==` checks if both variables point to the **same object in memory**, not whether the text is the same. Always use `equals()` or `equalsIgnoreCase()`.
> ```java
> String x1 = "java";
> String x2 = new String("java");
> System.out.println(x1 == x2);        // false (different objects)
> System.out.println(x1.equals(x2));   // true  (same text)
> ```
> Text typed by the user through Scanner is a new object, so `input == "yes"` is usually **false** even when the user typed yes.

### E. `contains()`: Is This Text Inside?
Returns **true** if the text is found, **false** if not. It is **case-sensitive**.
```java
String word = "PROGRAMMING";
if (word.contains("GRAM")) {
    System.out.println("The word contains GRAM.");
} else {
    System.out.println("The word does not contain GRAM.");
}
// The word contains GRAM.
```
`word.contains("gram")` would be **false** because of the lowercase letters.

### F. `toUpperCase()` and `toLowerCase()`: Change Case
They **return a new String**.
```java
String word = "Java Programming";
System.out.println(word.toUpperCase());   // JAVA PROGRAMMING
System.out.println(word.toLowerCase());   // java programming
```

> ⚠️ **(added)** Strings **cannot be changed** (they are immutable). `s.toUpperCase();` alone does nothing to `s`. You must store the result: `s = s.toUpperCase();`
> ```java
> String s = "code";
> s.toUpperCase();
> System.out.println(s);    // code  (unchanged)
> ```

### G. `trim()`: Remove Spaces at Both Ends
```java
String name = "   John Paul   ";
System.out.println(name.trim());    // John Paul
```
It removes leading and trailing spaces, but **not** the space **between** words.

### H. `replace()`: Swap Characters or Text
```java
String word = "banana";
System.out.println(word.replace('a', 'o'));             // bonono
System.out.println(word.replace("banana", "apple"));    // apple
```
It replaces **every** occurrence, not just the first.

### Two More Useful Methods (added)
| Method | What it does | Example | Result |
|---|---|---|---|
| `indexOf(x)` | Index of the **first** match, or **-1** if not found | `"BANANA".indexOf('N')` | `2` |
| `concat(s)` | Joins two Strings (same as `+`) | `"Hello".concat(" World")` | `"Hello World"` |

### Accessing Every Character with a Loop 📌
```java
String character = "LEBRON JAMES";

System.out.println("Size of character: " + character.length());

for (int i = 0; i < character.length(); i++) {
    System.out.print(character.charAt(i) + "    ");
}
```
Output:
```
Size of character: 12
L    E    B    R    O    N         J    A    M    E    S
```
How it works:
1. `int i = 0` starts at the **first** index.
2. `i < character.length()` stops **before** index 12 (the last index is 11).
3. `character.charAt(i)` gets one letter each time. The first one printed is **L**.
4. `i++` moves to the next index.

> 🔑 Loop pattern for any String: `for (int i = 0; i < s.length(); i++)`. Use **`<`**, not `<=`. Using `<=` goes one step too far and crashes.

---

## 4. Performance Task 11: String Problems 📌

These come straight from the Week 12–13 slides. They practice everything in Sections 2 and 3. Each snippet goes inside `main` with `Scanner sc = new Scanner(System.in);` already created.

### 1. Count the Characters in a Sentence
```java
System.out.print("Enter a sentence: ");
String sentence = sc.nextLine();
System.out.println("Total number of characters: " + sentence.length());
```
Input `I love Java` → `Total number of characters: 11` (the 2 spaces count).

> ⚠️ Use `nextLine()`, not `next()`. `next()` only reads the **first word**.

### 2. Username (at least 5 characters) and Password (at least 8)
```java
System.out.print("Enter username: ");
String username = sc.nextLine();
System.out.print("Enter password: ");
String password = sc.nextLine();

if (username.length() >= 5 && password.length() >= 8) {
    System.out.println("Valid username and password.");
} else {
    System.out.println("Invalid. Username needs 5+ characters and password needs 8+.");
}
```
"At least 5" means **`>= 5`**, not `> 5`.

### 3. Count Vowels and Consonants (ignore spaces, digits, symbols)
```java
System.out.print("Enter a word or sentence: ");
String text = sc.nextLine().toLowerCase();
int vowels = 0, consonants = 0;

for (int i = 0; i < text.length(); i++) {
    char ch = text.charAt(i);
    if (Character.isLetter(ch)) {              // skip spaces, digits, symbols
        if (ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u') {
            vowels++;
        } else {
            consonants++;
        }
    }
}
System.out.println("Vowels: " + vowels);
System.out.println("Consonants: " + consonants);
```
Input `Hello World 2!` → `Vowels: 3`, `Consonants: 7`.

### 4. Display a Word in Reverse
Loop from the **last** index down to **0**.
```java
System.out.print("Enter a word: ");
String word = sc.nextLine();
String reversed = "";

for (int i = word.length() - 1; i >= 0; i--) {
    reversed = reversed + word.charAt(i);
}
System.out.println("Reversed: " + reversed);
```
Input `CODE` → `Reversed: EDOC`.

### 5. Palindrome, Ignoring Case
A **palindrome** reads the same forward and backward (level, radar, madam).
```java
System.out.print("Enter a word: ");
String word = sc.nextLine();
String reversed = "";

for (int i = word.length() - 1; i >= 0; i--) {
    reversed = reversed + word.charAt(i);
}

if (word.equalsIgnoreCase(reversed)) {
    System.out.println(word + " is a palindrome.");
} else {
    System.out.println(word + " is not a palindrome.");
}
```
`Level` → reversed `leveL` → `equalsIgnoreCase` → **is a palindrome**.

### 6–10. One Word, Many Methods
```java
System.out.print("Enter a word: ");
String word = sc.nextLine();

System.out.println("Number of characters: " + word.length());
System.out.println("First character: " + word.charAt(0));
System.out.println("Last character: " + word.charAt(word.length() - 1));
System.out.println("Uppercase: " + word.toUpperCase());
System.out.println("Contains letter a: " + word.toLowerCase().contains("a"));

String reversed = "";
for (int i = word.length() - 1; i >= 0; i--) {
    reversed = reversed + word.charAt(i);
}
System.out.println("Reversed: " + reversed);
System.out.println("Palindrome: " + word.equalsIgnoreCase(reversed));
```
Input `Banana`:
```
Number of characters: 6
First character: B
Last character: a
Uppercase: BANANA
Contains letter a: true
Reversed: ananaB
Palindrome: false
```

> 🔑 "Contains a, **ignoring case**" = lower the word first, then check: `word.toLowerCase().contains("a")`.

---

## 5. One-Dimensional (1D) Arrays (Week 12–13)

### What Is an Array?
An **array** is a special kind of **object** used to **store a collection of data**.
- **All the data in an array must be the same type** (all int, all double, all String…).
- An array has only a **small number of predefined features**. The one you will use is **`.length`**.
- Each value is an **element**. Each element has a numbered position called an **index**.
- **The index always starts at 0.**

```
numbers    = {111, 123, 145, 167, 168, 190}
names      = {"pedro", "juan", "miguel", "jose"}
characters = {'A', 'B', 'C', '1', '%', '0'}
sizeFeet   = {5.2, 6.0, 5.0, 4.5, 5.4, 6.2}
```

**Picture of an array**

| index | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| value | 126 | 32 | 230 | 21 | 200 |

Here index **4** holds the value **200**. There are 5 elements, so the indexes go from **0 to 4**.

> 🔑 Array with **n** elements → indexes **0 to n − 1**. Last index = `length − 1`.

### Declaring and Creating an Array
**Syntax:**
```java
Base_Type[] Array_Name = new Base_Type[Length];
```
```java
char[] symbol     = new char[80];
int[] num         = new int[20];
double[] reading  = new double[100];
char[] letters    = new char[10];
String[] names    = new String[5];
```
- `[]` after the type means **"array of"**.
- `new` **creates** the array.
- The number in `[ ]` is the **length** (how many elements). It **cannot change** later.

### Way 1: Declare First, Then Assign
```java
int[] numbers;               // declares an array variable
numbers = new int[5];        // allocates space for 5 integers

numbers[0] = 10;
numbers[1] = 20;
numbers[2] = 30;
numbers[3] = 40;
numbers[4] = 50;
```
You created an array that can hold **5 integers**. Before you assign anything, **all elements are 0 by default**, because they are integers. Index 0 to index 4 means **5 elements**.

**Default values (added)**

| Array type | Default value of each element |
|---|---|
| `int[]` | `0` |
| `double[]` | `0.0` |
| `boolean[]` | `false` |
| `char[]` | the empty character `'\u0000'` (code 0) |
| `String[]` | `null` (no object yet) |

### Way 2: Declare and Initialize at the Same Time
```java
int[] numbers = {10, 20, 30, 40, 50};
```
Shorter and easier. Java **counts the values** and makes the size **5** for you.

| index | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| value | 10 | 20 | 30 | 40 | 50 |

The **last index is 4**, and the array has a **length (size) of 5**.

> ⚠️ The `{ }` list (called an **initializer list**) only works **on the same line as the declaration**. `int[] a; a = {1, 2};` is a compile error.

### Accessing Elements
```java
System.out.println(numbers[0]);   // prints 10
System.out.println(numbers[4]);   // prints 50
```

### The `.length` Keyword
`.length` tells you **how many elements** an array has.
```java
System.out.println(numbers.length);   // 5
```
This is helpful when you don't know the size, and in loops.

> ⚠️ **Arrays:** `numbers.length` (**no parentheses**). **Strings:** `name.length()` (**with parentheses**). Mixing them up is a compile error.

> ⚠️ **(added)** Using an index that doesn't exist, like `numbers[5]` or `numbers[-1]`, compiles but **crashes when it runs** with **ArrayIndexOutOfBoundsException**.

### Operators on Array Elements 📌
**Yes, you can use Java operators on array elements.** An element like `numbers[1]` acts like a normal variable.

```java
int[] numbers = {10, 20, 30, 40, 50};

System.out.println("Arithmetic operator: " + (numbers[1] + numbers[2]));
System.out.println("Comparision operator: " + (numbers[3] > numbers[2]));
System.out.println("Logical operator: " + !(numbers[3] > numbers[2]));
System.out.println("Assignment operator: " + (numbers[3] += 10));
System.out.println("Unary operator: " + (++numbers[4]));
```
Output:
```
Arithmetic operator: 50
Comparision operator: true
Logical operator: false
Assignment operator: 50
Unary operator: 51
```
- `numbers[1] + numbers[2]` = 20 + 30 = **50**
- `numbers[3] > numbers[2]` = 40 > 30 = **true**
- `!(40 > 30)` = !true = **false**
- `numbers[3] += 10` → numbers[3] becomes **50** (and stays 50)
- `++numbers[4]` → numbers[4] becomes **51**

> ⚠️ **Slide correction:** one slide shows `sum = numbers[1] + numbers[3] = 20 + 30 = 50`. That is wrong. `numbers[3]` is **40**, so the sum is **20 + 40 = 60**. Always look up the index carefully: index 3 is the **4th** value.

### Arrays and Loops
Arrays are usually used with **for loops**, so you can go through every element without writing one line per element.
```java
for (int i = 0; i < numbers.length; i++) {
    System.out.println(numbers[i]);
}
```

**Example: grades**
```java
int[] grades = {90, 85, 88, 92, 80};

System.out.println("Number of students: " + grades.length);
System.out.println("First student's grade: " + grades[0]);

System.out.println("All grades:");
for (int i = 0; i < grades.length; i++) {
    System.out.println("Student " + (i + 1) + ": " + grades[i]);
}
```
Output:
```
Number of students: 5
First student's grade: 90
All grades:
Student 1: 90
Student 2: 85
Student 3: 88
Student 4: 92
Student 5: 80
```

> 🔑 `i` is the **index** (starts at 0). `(i + 1)` is the **human number** (starts at 1). Put `(i + 1)` in **parentheses**, or Java joins "Student " + i + 1 as text and prints `Student 01`.

### 📌 Worked Example: Enter 5 Numbers, Show Sum and Average
```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        int[] numbers = new int[5];
        int sum = 0;
        double average;

        for (int i = 0; i < numbers.length; i++) {
            System.out.print("Enter number " + (i + 1) + ": ");
            numbers[i] = input.nextInt();
            sum += numbers[i];
        }

        average = (double) sum / numbers.length;

        System.out.println("\nSum: " + sum);
        System.out.println("Average: " + average);
    }
}
```
Sample run:
```
Enter number 1: 5
Enter number 2: 10
Enter number 3: 15
Enter number 4: 20
Enter number 5: 15

Sum: 65
Average: 13.0
```
Step by step:
1. `new int[5]` makes room for 5 numbers.
2. `int sum = 0;` starts the total at zero. **Always initialize a running total.**
3. The loop reads each number into `numbers[i]` and adds it to `sum`.
4. `(double) sum / numbers.length` = 65.0 / 5 = **13.0**.

> ⚠️ Without `(double)`, `sum / numbers.length` is **integer division**. With a sum of 66, you would get **13** instead of **13.2**.

### Common 1D Array Patterns (added)
```java
int[] arr = {4, 7, 2, 9};

// Find the largest
int max = arr[0];
for (int i = 1; i < arr.length; i++) {
    if (arr[i] > max) {
        max = arr[i];
    }
}
System.out.println(max);                     // 9

// Last element
System.out.println(arr[arr.length - 1]);     // 9
```

---

## 6. Two-Dimensional (2D) Arrays (Week 12–13)

### What Is a 2D Array?
A **2D array** is a collection of data organized in **rows and columns**, like a **table, spreadsheet, or matrix**.
- A **1D array** is a single line of elements (like **a row of lockers**).
- A **2D array** is a **grid** made of several rows and columns.
- Each element is found using **two indexes**:
  - the **row index** (which row), then
  - the **column index** (which column inside that row).

| | col 0 | col 1 | col 2 |
|---|---|---|---|
| **row 0** | 1 | 2 | 3 |
| **row 1** | 4 | 5 | 6 |
| **row 2** | 7 | 8 | 9 |

- **Row** = goes **across** (1, 2, 3).
- **Column** = goes **down** (1, 4, 7).
- `[1][2]` = row 1, column 2 = **6**.

> 🔑 Always **[row][column]**. Think "**R**ow before **C**olumn", like "**R**oman **C**atholic".

### Declaration with Size
```java
dataType[][] variableName = new dataType[row][col];
```
```java
int[][] numbers = new int[3][4];      // 3 rows, 4 columns = 12 elements
String[][] names = new String[1][5];  // 1 row, 5 columns
```
- `dataType[][] variableName` = declares a 2D array variable (**two** pairs of brackets).
- `new dataType[row][col]` = creates it with that many rows and columns.

Then assign one element at a time:
```java
numbers[0][0] = 1;
numbers[0][1] = 2;
```

> ⚠️ The slides also show `new char[0][10]` and `new double[0][0]`. These compile, but **0 rows means the array has no elements at all**, so you cannot store anything in it. Use sizes of at least 1.

### Declaration and Initialization (nested braces)
Each **inner `{ }` is one row**.
```java
String[][] fruits = {
    {"Apple", "Banana", "Cherry"},       // row 0
    {"Mango", "Orange", "Grapes"},       // row 1
    {"Pineapple", "Melon", "Kiwi"}       // row 2
};
```

### Accessing and Displaying Elements 📌
```java
System.out.println(fruits[0][0]);   // Apple
System.out.println(fruits[0][1]);   // Banana
System.out.println(fruits[1][1]);   // Orange
System.out.println(fruits[2][2]);   // Kiwi
```

**Operators on 2D elements** (from the slides)
```java
int[][] numbers = {{10, 20, 30, 40, 40},
                   {20, 30, 40, 50, 60},
                   {30, 40, 50, 60, 70},
                   {80, 90, 100, 120, 130}};

System.out.println(numbers[3][4] + numbers[0][0]);
System.out.println(numbers[3][1] - numbers[2][3]);
System.out.println(numbers[2][4] > numbers[0][1]);
System.out.println(!(numbers[1][2] >= numbers[1][1]));
System.out.println(numbers[2][3] += 20);
System.out.println(++numbers[3][4]);
```
Output:
```
140
30
true
false
80
131
```
| Line | Work it out |
|---|---|
| `numbers[3][4] + numbers[0][0]` | 130 + 10 = **140** |
| `numbers[3][1] - numbers[2][3]` | 90 − 60 = **30** |
| `numbers[2][4] > numbers[0][1]` | 70 > 20 = **true** |
| `!(numbers[1][2] >= numbers[1][1])` | !(40 >= 30) = !true = **false** |
| `numbers[2][3] += 20` | 60 + 20 = **80** |
| `++numbers[3][4]` | 130 + 1 = **131** |

> 🔑 To find `[r][c]`: count down **r** rows starting from 0, then across **c** columns starting from 0.

### Lengths in a 2D Array
| Expression | Means | For `new int[3][4]` |
|---|---|---|
| `arr.length` | number of **rows** | **3** |
| `arr[0].length` | number of **columns in row 0** | **4** |
| `arr[i].length` | number of columns in **row i** | 4 |

### Displaying All Elements with Nested Loops
The **outer loop** goes through the **rows**. The **inner loop** goes through the **columns** of that row.
```java
for (int i = 0; i < fruits.length; i++) {             // rows
    for (int j = 0; j < fruits[i].length; j++) {      // columns
        System.out.print(fruits[i][j] + " ");
    }
    System.out.println();                             // new line after each row
}
```
Output:
```
Apple Banana Cherry
Mango Orange Grapes
Pineapple Melon Kiwi
```

> ⚠️ The `System.out.println();` goes **after the inner loop**, **inside the outer loop**. If you forget it, all 9 fruits print on **one line**.

### 📌 Example Program: Students and Subjects
```java
public class string2DArrayExample {
    public static void main(String[] args) {
        // Declare and initialize
        String[][] students = {
            {"Alice", "Math"},
            {"Bob", "Science"},
            {"Charlie", "English"}
        };

        // Display
        System.out.println("Student Subjects:");
        for (int i = 0; i < students.length; i++) {
            for (int j = 0; j < students[i].length; j++) {
                System.out.print(students[i][j] + " ");
            }
            System.out.println();
        }
    }
}
```
Output:
```
Student Subjects:
Alice Math
Bob Science
Charlie English
```
- `students.length` = **3** rows. `students[i].length` = **2** columns.
- The highlighted pieces in the slides: the **outer loop** (rows), the **inner loop** (columns), the **print** of one element, and the **println** that ends each row.

### Row Sums, Column Sums, and the Total 📌
For a matrix `m`:
- **Row sum:** keep the **row fixed**, move across the columns → `m[i][j]` with `j` in the inner loop.
- **Column sum:** keep the **column fixed**, move down the rows → `m[j][i]` (or swap the loops).

| | col 0 | col 1 | col 2 | **Row sum** |
|---|---|---|---|---|
| row 0 | 1 | 2 | 3 | **6** |
| row 1 | 4 | 5 | 6 | **15** |
| row 2 | 7 | 8 | 9 | **24** |
| **Column sum** | **12** | **15** | **18** | **Total 45** |

> 🔑 **Reset the sum to 0 inside the outer loop**, before each new row or column. If you declare it once outside, each sum keeps adding the previous ones.

---

## 7. Performance Task: 1D and 2D Arrays 📌

**PERFORMANCE TASK INDIVIDUAL: 1D AND 2D ARRAY.** It covers char → int, int → char, and arrays. These are clean versions of the solutions you submitted. Each program was compiled and run.

### Problem 1: Even and Odd Numbers (1D int array)
> Ask for **10 integers**, store them in an array, display the even and odd numbers separately, and count each.

```java
import java.util.Scanner;

public class one {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int[] nums = new int[10];
        int even = 0, odd = 0;

        for (int i = 0; i < nums.length; i++) {
            System.out.print("Enter number " + (i + 1) + ": ");
            nums[i] = sc.nextInt();
        }

        System.out.print("\nEven numbers: ");
        for (int i = 0; i < nums.length; i++) {
            if (nums[i] % 2 == 0) {
                System.out.print(nums[i] + " ");
                even++;
            }
        }

        System.out.print("\nOdd numbers: ");
        for (int i = 0; i < nums.length; i++) {
            if (nums[i] % 2 != 0) {
                System.out.print(nums[i] + " ");
                odd++;
            }
        }

        System.out.println("\n\nTotal Even Number: " + even);
        System.out.println("Total Odd Number: " + odd);
    }
}
```
Input `12 7 4 9 20 15 6 3 8 11`:
```
Even numbers: 12 4 20 6 8
Odd numbers: 7 9 15 3 11

Total Even Number: 5
Total Odd Number: 5
```
> 🔑 Even test: `n % 2 == 0`. Odd test: `n % 2 != 0`. (Use `!= 0`, not `== 1`, because a negative odd number like −3 gives `-3 % 2` = **−1**.)

### Problem 2: Character Array + Type Casting, Sum and Average
> Ask for **5 single characters** using a for loop, store them in a `char[]`, cast each to `int`, then show the sum and average.

```java
import java.util.Scanner;

public class two {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        char[] ch = new char[5];
        int sum = 0;

        for (int i = 0; i < ch.length; i++) {
            System.out.print("Enter character " + (i + 1) + ": ");
            ch[i] = sc.nextLine().charAt(0);      // first character of what was typed
        }

        System.out.println();
        for (int i = 0; i < ch.length; i++) {
            int val = (int) ch[i];                // type casting char -> int
            System.out.println(ch[i] + " = " + val);
            sum += val;
        }

        double average = (double) sum / ch.length;
        System.out.println("\nSum: " + sum);
        System.out.println("Average: " + average);
    }
}
```
Input `a b c d e` (one per line):
```
a = 97
b = 98
c = 99
d = 100
e = 101

Sum: 495
Average: 99.0
```
> ⚠️ **Scanner has no `nextChar()`.** Read a String, then take `.charAt(0)`: `sc.nextLine().charAt(0)` or `sc.next().charAt(0)`.

### Problem 3: 3 × 3 Matrix, Row Sums, Column Sums, Total
```java
import java.util.Scanner;

public class three {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int[][] matrix = new int[3][3];
        int total = 0;

        for (int i = 0; i < 3; i++) {                 // rows
            for (int j = 0; j < 3; j++) {             // columns
                System.out.print("Enter row " + (i + 1) + ", column " + (j + 1) + ": ");
                matrix[i][j] = sc.nextInt();
            }
        }

        System.out.println();
        for (int i = 0; i < 3; i++) {                 // each row
            int rowSum = 0;
            for (int j = 0; j < 3; j++) {
                rowSum += matrix[i][j];
            }
            System.out.println("Row " + (i + 1) + " sum: " + rowSum);
            total += rowSum;
        }

        System.out.println();
        for (int j = 0; j < 3; j++) {                 // each column
            int colSum = 0;
            for (int i = 0; i < 3; i++) {
                colSum += matrix[i][j];
            }
            System.out.println("Column " + (j + 1) + " sum: " + colSum);
        }

        System.out.println("\nTotal sum: " + total);
    }
}
```
Input `1 2 3 4 5 6 7 8 9`:
```
Row 1 sum: 6
Row 2 sum: 15
Row 3 sum: 24

Column 1 sum: 12
Column 2 sum: 15
Column 3 sum: 18

Total sum: 45
```
> 🔑 Total = sum of all row sums = sum of all column sums. Add it up **once** (rows **or** columns), not both, or you get 90.

### Problem 4: 2D char Array A–Z, Word Sum
> Store **A to Z** (no Ñ) in a 2D char array. Ask for **one word of 4–5 capital letters**. Find each letter in the 2D array, cast it to `int`, and show the sum.

```java
import java.util.Scanner;

public class four {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        char[][] letters = {
            {'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M'},
            {'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z'}
        };
        String word;
        boolean valid;
        int sum = 0;

        do {                                          // repeat until the input is valid
            System.out.print("Enter a word (4-5 capital letters): ");
            word = sc.nextLine();
            valid = word.length() >= 4 && word.length() <= 5;
            for (int i = 0; i < word.length(); i++) {
                if (word.charAt(i) < 'A' || word.charAt(i) > 'Z') {
                    valid = false;                    // not a capital letter
                }
            }
            if (!valid) {
                System.out.println("Invalid input. Try again.");
            }
        } while (!valid);

        for (int i = 0; i < word.length(); i++) {     // each letter of the word
            for (int r = 0; r < letters.length; r++) {
                for (int c = 0; c < letters[r].length; c++) {
                    if (letters[r][c] == word.charAt(i)) {
                        int val = (int) letters[r][c];
                        System.out.println(letters[r][c] + " = " + val);
                        sum += val;
                    }
                }
            }
        }
        System.out.println("\nSum: " + sum);
    }
}
```
Input `JAVA`:
```
J = 74
A = 65
V = 86
A = 65

Sum: 290
```
> 🔑 `word.charAt(i) < 'A' || word.charAt(i) > 'Z'` works because chars compare by their ASCII numbers (65–90 are the capital letters).

### Performance Task 12: Spell Your Name from a 2D Letter Array
The slide gives this array (5 letters per row, and **Z alone** in the last row):
```java
char[][] letters = {
    {'A', 'B', 'C', 'D', 'E'},     // row 0
    {'F', 'G', 'H', 'I', 'J'},     // row 1
    {'K', 'L', 'M', 'N', 'O'},     // row 2
    {'P', 'Q', 'R', 'S', 'T'},     // row 3
    {'U', 'V', 'W', 'X', 'Y'},     // row 4
    {'Z'}                          // row 5 (only 1 element)
};

System.out.println("" + letters[1][4] + letters[4][0] + letters[0][0] + letters[2][3]);
// JUAN
```
> ⚠️ Start with `""` so `+` **joins** the chars. Without it, Java **adds** their ASCII numbers and prints **302** (74 + 85 + 65 + 78) instead of JUAN.

> 🔑 **Shortcut (added):** for a capital letter `ch`, its position is `ch - 'A'` (A = 0 … Z = 25). In this 5-wide array, **row = position / 5**, **column = position % 5**. J → 9 → row **1**, column **4**.

> ⚠️ Rows in this array are **not all the same length** (row 5 has only 1). This is called a **jagged array (added)**. That is why loops should use `letters[r].length`, not a fixed 5.

---

## 8. The Final Exam (Lecture and Laboratory, Set A)

### Format
| Part | Points |
|---|---|
| **Written examination** (the "Display your answer" items) | **50** |
| **Practical examination** (the working program) | **100** |
| **Time limit** | **2 hours** |

- You build **one selection-based (menu) program**. The user picks **1 to 6** to run a task, and **7** to exit.
- All tasks working with the correct output = **100 points**. If incomplete, each working task is worth **10–15 points**.
- You may use **Notepad, Notepad++, or any IDE**.
- **No phones, no notes, no comfort room** once the exam starts. **Memorize the skeleton below.**

| Task | Topic | Practical | Written | What the program must do |
|---|---|---|---|---|
| 1 | The Java Programming | 10 | 5 (history) | a. Show what Java is · b. **Display** Java history · c. Ask for any message and display it |
| 2 | Sequence statement | 10 | 5 | a. **Display** what a sequence statement is · b. **Two** programs with user input + arithmetic |
| 3 | Selection statement | 10 | 10 | a. **Display** definition + types · b. **Two** programs: one **if-else / if-else-if**, one **nested if-else**, with input |
| 4 | Iteration statement | 15 | 10 | a. **Display** definition + types · b. **Two** programs: one **loop** (for/while/do-while), one **nested loop**, with input |
| 5 | Problem-solving tools + conversion | 10 | 10 | a. **Display at least 3** problem-solving tools · b. **Two** programs using **parsing or ASCII**, with input |
| 6 | Array and 2D array | 15 | 10 | a. **Display** what an array is + types · b. **Two** programs: one **1D**, one **2D**, with input |

### The Sample Output You Must Match
```
NAME: JOHN PAUL A. OLEA
SECTION: BSIT 1-9

--------------------------------------------------
 FUNDAMENTAL OF PROGRAMMING FINAL EXAMINATION
--------------------------------------------------
CHOOSE A NUMBER FROM 1 TO 7
1. THE JAVA PROGRAMMING
2. THE SEQUENCE STATEMENT / SEQUENCE STRUCTURE
3. THE SELECTION STATEMENT / SELECTION STRUCTURE
4. THE ITERATION STATEMENT / ITERATION STRUCTURE
5. PROBLEM-SOLVING TOOLS AND JAVA CONVERSION (ASCII)
6. THE JAVA ARRAY AND 2D ARRAY
7. EXIT THE PROGRAM
Enter your choice:
```
- After each task finishes, the **menu shows again** (that's the loop).
- Choice **0** (or anything outside 1–7) → `Invalid choice! Enter 1 and 7 only.`
- Choice **7** → `Exiting program... Goodbye!` and the program ends.
- The sample Case 2 reads **two numbers as doubles**, so the output looks like `Addition: 24.0`, `Division: 1.0`.

### 📌 The Menu Skeleton (do-while + switch + Scanner)
```java
import java.util.Scanner;

public class exam {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int choice;

        System.out.println("NAME: YOUR NAME");
        System.out.println("SECTION: YOUR SECTION");

        do {
            System.out.println("\n--------------------------------------------------");
            System.out.println(" FUNDAMENTAL OF PROGRAMMING FINAL EXAMINATION");
            System.out.println("--------------------------------------------------");
            System.out.println("CHOOSE A NUMBER FROM 1 TO 7");
            System.out.println("1. THE JAVA PROGRAMMING");
            System.out.println("2. THE SEQUENCE STATEMENT / SEQUENCE STRUCTURE");
            System.out.println("3. THE SELECTION STATEMENT / SELECTION STRUCTURE");
            System.out.println("4. THE ITERATION STATEMENT / ITERATION STRUCTURE");
            System.out.println("5. PROBLEM-SOLVING TOOLS AND JAVA CONVERSION (ASCII)");
            System.out.println("6. THE JAVA ARRAY AND 2D ARRAY");
            System.out.println("7. EXIT THE PROGRAM");
            System.out.print("Enter your choice: ");
            choice = sc.nextInt();
            sc.nextLine();          // eat the leftover Enter so later nextLine() calls work

            switch (choice) {
                case 1:
                    System.out.println("\nCASE 1: THE JAVA PROGRAMMING");
                    // a. what is Java, b. history (println lines)
                    System.out.print("c. Enter any message: ");
                    String msg = sc.nextLine();
                    System.out.println("Output: " + msg);
                    break;
                case 2:
                    // sequence: definition + 2 arithmetic programs
                    break;
                case 3:
                    // selection: definition + if-else-if program + nested if program
                    break;
                case 4:
                    // iteration: definition + loop program + nested loop program
                    break;
                case 5:
                    // tools + parsing program + ASCII program
                    break;
                case 6:
                    // array definition + 1D program + 2D program
                    break;
                case 7:
                    System.out.println("\nExiting program... Goodbye!");
                    break;
                default:
                    System.out.println("Invalid choice! Enter 1 and 7 only.");
            }
        } while (choice != 7);

        sc.close();
    }
}
```
Why each part is there:

| Part | Why |
|---|---|
| `do { … } while (choice != 7);` | A **do-while** shows the menu **at least once**, then repeats until the user picks 7 |
| `switch (choice)` with `case 1` … `case 7` | One case per menu item |
| `break;` at the end of **every** case | Without it the program **falls through** into the next case and runs that task too |
| `default:` | Catches any number that is not 1–7 |
| `sc.nextLine();` right after `nextInt()` | See below |

### ⚠️ The `nextLine()` after `nextInt()` Trap
When you type `1` and press **Enter**, `nextInt()` takes the **1** but leaves the **Enter** in the input. The next `nextLine()` grabs that leftover Enter and returns an **empty String**. Your "Enter any message" prompt would be **skipped**.

**Fix:** put one extra `sc.nextLine();` right after `choice = sc.nextInt();` (as in the skeleton). Do the same after any `nextInt()` / `nextDouble()` that is followed by a `nextLine()` inside a case.

### Model Written Answers ("Display your answer")
Put each line in a `System.out.println("...");`. Keep each one short and accurate.

**Task 1a. What is Java programming?** *(given in the exam paper)*
> Java is a programming language and a platform. Java is a high-level, robust, object-oriented, and secure programming language. James Gosling is known as the father of Java. Before Java, its name was Oak. Since Oak was already a registered company, James Gosling and his team changed the name from Oak to Java.

**Task 1b. History of Java (5 pts)**
> Java was created by James Gosling and his team at Sun Microsystems in the early 1990s under the Green Project. It was first made for digital devices like set-top boxes and TVs. It was first called Greentalk (file extension .gt), then renamed Oak after an oak tree outside Gosling's office. Oak was already trademarked by Oak Technologies, so it was renamed Java, after a type of espresso coffee bean. Java 1.0 was released in 1995 with the idea "Write Once, Run Anywhere," and TIME Magazine named it one of the Ten Best Products of 1995. In 2010, Oracle bought Sun Microsystems, so Java is now owned by Oracle.

> ⚠️ Your lesson says Java 1.0 came out in **1995**. Some sources say **January 1996** (Sun announced Java in 1995 and released JDK 1.0 in January 1996). Write **1995**, as your lesson does. If you also want to name the latest version, your midterm notes list **Java 26 (August 2026)**. A new version comes out every 6 months, so check the current one before the exam.

**Task 2a. What is a sequence statement? (5 pts)**
> A sequence statement (sequence structure) is the simplest control structure. The statements run one after another, from top to bottom, in the exact order they are written. No statement is skipped and no statement is repeated.

**Task 3a. What is a selection statement, and its types? (10 pts)**
> A selection statement (decision structure) lets the program choose which block of code to run, based on a condition that is either true or false.
> Types:
> 1. **if**: runs a block only if the condition is true.
> 2. **if-else**: runs one block if true, and another block if false.
> 3. **if-else-if ladder**: checks several conditions one by one and runs the first one that is true.
> 4. **nested if**: an if or if-else inside another if or if-else.
> 5. **switch**: compares one variable against a list of constant values (cases) and runs the matching case.

**Task 4a. What is an iteration statement, and its types? (10 pts)**
> An iteration statement (looping structure) repeats a block of code as long as its condition is true. When the condition becomes false, the loop stops.
> Types:
> 1. **for loop**: used when the number of repetitions is known. It has initialization, condition, and update.
> 2. **while loop**: checks the condition first, so it may run zero times.
> 3. **do-while loop**: runs the body first, then checks the condition, so it always runs at least once.
> (A **nested loop** is a loop inside another loop.)

**Task 5a. At least 3 problem-solving tools (10 pts)**
> 1. **Algorithm**: a step-by-step list of instructions in plain English to solve a problem.
> 2. **Pseudocode**: the steps written in plain English mixed with code-like words (START, INPUT, IF, DISPLAY, END). It is also called "false code."
> 3. **Flowchart**: a diagram that shows the steps of a program using symbols (oval, rectangle, parallelogram, diamond) connected by arrows.

**Task 6a. What is a Java array, and its types? (10 pts)**
> An array is a special kind of object that stores a collection of values of the same data type under one name. Each value is called an element and is accessed by its index, which starts at 0. The size of an array is fixed once it is created.
> Types:
> 1. **One-dimensional (1D) array**: elements stored in a single line (one row), accessed with one index, like `arr[2]`.
> 2. **Two-dimensional (2D) / multidimensional array**: elements stored in rows and columns like a table, accessed with two indexes, like `arr[1][2]` (row, column).

### Small Program Ideas for Each Task (all need user input)
| Task | Program 1 | Program 2 |
|---|---|---|
| 1c | `String msg = sc.nextLine();` then print it | |
| 2 | Read two numbers → show +, −, ×, ÷ | Area of a rectangle (length × width) |
| 3 | **if-else-if:** grade → Excellent / Very Good / Passed / Failed | **nested if:** number → positive and even / positive and odd / not positive |
| 4 | **for loop:** sum from 1 to N | **nested loop:** multiplication table N × N |
| 5 | **Parsing:** read two numbers with `nextLine()`, `Double.parseDouble`, show the sum | **ASCII:** read a character, show `(int) ch` |
| 6 | **1D:** read 5 numbers into an array, show the sum | **2D:** read a 2 × 2 matrix, display it and its sum |

> ⚠️ In Case 2, **check for division by zero** with doubles: `10.0 / 0` does not crash, it prints **Infinity**. An `if (num2 != 0)` check looks cleaner.

> ⚠️ Variable names must be **unique across the whole switch** (all cases share one block). If Case 2 declares `double num1`, Case 5 cannot declare another `num1`. Use different names like `parsed1`.

---

## 9. Exam Traps / Easy to Confuse

| Confusing pair | How to tell them apart |
|---|---|
| `'A'` vs `"A"` | Single quotes = **char** (one character) · Double quotes = **String** |
| `'5'` vs `5` | `'5'` is a char with ASCII **53** · `5` is the int five |
| `'A' + 'C'` vs `"A" + "C"` | char + char **adds numbers** (132) · String + String **joins** ("AC") |
| `(int) 'A'` vs `(char) 65` | char → number = **65** · number → char = **'A'** |
| `'A'` vs `'a'` | **65** vs **97**. Lowercase = uppercase **+ 32** |
| Parsing vs casting | **parse** turns a **String** into a number · **cast** `(int)` turns a char or double into an int |
| `Character.toUpperCase(c)` vs `s.toUpperCase()` | First works on **one char** · second works on a **String** and returns a new String |
| `isLetter` vs `isDigit` | `'5'` → isDigit **true**, isLetter **false** |
| `==` vs `equals()` on Strings | `==` compares **memory location** · `equals()` compares the **text**. Use `equals()` |
| `equals()` vs `equalsIgnoreCase()` | `equals` is **case-sensitive** · `equalsIgnoreCase` is not |
| `length()` vs `length` | String: `s.length()` **with ()** · Array: `arr.length` **no ()** |
| First vs last index | First = **0** · Last = **length − 1** |
| `substring(0, 4)` | End index is **not included** → 4 characters (0–3) |
| `substring(4)` | From index 4 **to the end** |
| `trim()` | Removes spaces at the **ends only**, not between words |
| `s.toUpperCase();` alone | Does **nothing** to `s`. Write `s = s.toUpperCase();` |
| `next()` vs `nextLine()` | `next()` = **one word** · `nextLine()` = **whole line** with spaces |
| `nextInt()` then `nextLine()` | Add an extra `sc.nextLine();` to eat the leftover **Enter** |
| `int[] a;` vs `a = new int[5];` | First only **declares** · second **creates** room for 5 |
| `new int[5]` | Indexes **0–4**. `a[5]` → **ArrayIndexOutOfBoundsException** |
| Default values | `int` **0** · `double` **0.0** · `boolean` **false** · `String` **null** |
| `{1, 2, 3}` initializer | Only allowed **on the declaration line** |
| `numbers[1] + numbers[3]` in {10,20,30,40,50} | 20 + **40** = **60** (the slide's "50" is a mistake) |
| `(i + 1)` in a print | Needs **parentheses**, or it joins as text ("Student 01") |
| `sum / length` | **Integer division** cuts decimals. Use `(double) sum / length` |
| 2D `[row][col]` | **Row first**, then column |
| `arr.length` vs `arr[0].length` (2D) | Number of **rows** vs number of **columns** |
| Row sum vs column sum | Row: `m[i][j]`, **j** moves · Column: `m[j][i]` (or `m[i][j]` with **i** in the inner loop) |
| Where to reset `rowSum = 0` | **Inside** the outer loop, before the inner loop |
| `println()` in nested loops | **After** the inner loop, so each row ends with a new line |
| `while` vs `do-while` for a menu | do-while shows the menu **at least once**. Use **do-while** |
| Missing `break;` | **Fall-through**: the next case runs too |
| Menu 1–7 | **1–6** = tasks · **7** = exit · anything else = **default** |
| Scanner and chars | No `nextChar()`. Use `sc.next().charAt(0)` |

---

## Quick Check

```quiz
Q: Which of these is a valid char literal in Java?
* 'A'
- "A"
- 'AB'
- A
> A char uses single quotes and holds exactly one character. "A" is a String.

Q: How can you tell if a value assigned to a variable is a char or a String?
* char uses single quotes, String uses double quotes
- char uses double quotes, String uses single quotes
- Both use double quotes; only the variable name differs
- A char always has a number in it
> 'A' is a char. "A" is a String.

Q: What is printed by: char a = 'A'; char b = 'C'; System.out.println(a + b);
* 132
- AC
- 65
- A+C
> char + char adds the ASCII values: 65 + 67 = 132.

Q: What is printed by: String a = "A"; String b = "C"; System.out.println(a + b);
* AC
- 132
- A C
- 65
> With Strings, + joins (concatenates) the text.

Q: What is printed by: char a = 'A'; System.out.println(-a);
* -65
- -A
- 65
- Compile error
> Unary minus works on the char's number value, 65, so the result is -65.

Q: What is printed by: char a = 'A'; char b = 'C'; System.out.println(!(a > b));
* true
- false
- 132
- Compile error
> 65 > 67 is false, and !false is true.

Q: What is the ASCII value of 'A'?
* 65
- 97
- 48
- 1
> Capital A is 65. Lowercase a is 97. The digit '0' is 48.

Q: What is the ASCII value of 'a'?
* 97
- 65
- 122
- 32
> Lowercase letters start at 97. Lowercase = uppercase + 32.

Q: What is the ASCII value of the character '0'?
* 48
- 0
- 30
- 65
> The digit character '0' is stored as 48, not as zero.

Q: What is printed by: System.out.println((char) 66);
* B
- 66
- A
- b
> Casting the int 66 to char gives 'B'.

Q: Which statement correctly gets the ASCII value of char c?
* int ascii = (int) c;
- int ascii = Integer.parseInt(c);
- int ascii = c.toInt();
- int ascii = (ascii) c;
> Cast the char to int. parseInt is for Strings, not chars.

Q: How many characters does the original (standard) ASCII have?
* 128 (0 to 127)
- 256 (0 to 255)
- 26
- 100
> Standard ASCII has 128 characters. Extended ASCII adds 128 to 255.

Q: What does Unicode do?
* Represents characters from many languages and symbol systems using number codes
- Converts a String into an int
- Removes spaces from a String
- Compiles Java code into bytecode
> Java stores chars as Unicode, which matches ASCII for standard characters.

Q: What is printed by: System.out.println((char) ('A' + 32));
* a
- 97
- A
- B
> 'A' is 65. 65 + 32 = 97, which is 'a'.

Q: What is printed by: System.out.println('A' + 1);
* 66
- B
- A1
- Compile error
> 'A' + 1 is int math (65 + 1). Without a (char) cast it prints the number 66.

Q: What is printed by: System.out.println(Character.toUpperCase('j'));
* J
- j
- 74
- true
> Character.toUpperCase converts one char to uppercase.

Q: What does Character.isDigit('8') return?
* true
- false
- 8
- 56
> '8' is a digit character, so isDigit returns true.

Q: What does Character.isLetter('5') return?
* false
- true
- 5
- Compile error
> '5' is a digit, not a letter.

Q: Which method checks whether a character is a space?
* Character.isWhitespace()
- Character.isSpace()
- Character.isEmpty()
- Character.isBlank()
> isWhitespace returns true for a space, tab, or new line.

Q: What is 'B' > 'A'?
* true
- false
- 1
- Compile error
> Characters compare by Unicode value: 66 > 65.

Q: What is 'a' > 'Z'?
* true
- false
- Compile error
- It depends on the computer
> 'a' is 97 and 'Z' is 90, so lowercase a is greater.

Q: What is character manipulation?
* Accessing, converting, checking, and comparing individual characters
- Converting a String into an int
- Storing many values in rows and columns
- Repeating code while a condition is true
> The lesson defines character manipulation with these four actions.

Q: What is parsing in Java?
* Converting a String into another data type like int, double, or boolean
- Converting a char into its ASCII value
- Joining two Strings together
- Changing a String to uppercase
> Parsing turns text like "50" into a number you can do math with.

Q: What is printed by: System.out.println("50" + "50");
* 5050
- 100
- 50
- Compile error
> Two Strings joined with + are concatenated, not added.

Q: What is printed by: System.out.println(Integer.parseInt("50") + Integer.parseInt("50"));
* 100
- 5050
- 50
- 50 + 50
> Both Strings are parsed to ints first, so + adds them.

Q: What is printed by: System.out.println(Double.parseDouble("150.75") + 50);
* 200.75
- 150.7550
- 200
- 200.0
> parseDouble gives 150.75, and 150.75 + 50 = 200.75.

Q: Which method converts the String "true" into a boolean?
* Boolean.parseBoolean("true")
- Integer.parseInt("true")
- (boolean) "true"
- Boolean.toBoolean("true")
> Boolean.parseBoolean returns true for "true" (any case) and false for anything else.

Q: What happens with Integer.parseInt("12.5")?
* It crashes with a NumberFormatException
- It returns 12
- It returns 13
- It returns 12.5
> parseInt only accepts whole-number text. Use Double.parseDouble for decimals.

Q: What is printed by: System.out.println("John Michael".length());
* 12
- 11
- 2
- 10
> length() counts every character, including the space.

Q: What is printed by: System.out.println("HELLO".charAt(3));
* L
- H
- O
- E
> Indexes start at 0: H=0, E=1, L=2, L=3, O=4.

Q: In "JAVA", what is the index of the letter V?
* 2
- 3
- 1
- 4
> J=0, A=1, V=2, A=3.

Q: What does "HELLO".charAt(5) cause?
* StringIndexOutOfBoundsException
- It prints O
- It prints a space
- It prints nothing
> "HELLO" has indexes 0 to 4. Index 5 does not exist.

Q: Which expression gets the LAST character of String s?
* s.charAt(s.length() - 1)
- s.charAt(s.length())
- s.charAt(-1)
- s.charAt(0)
> The last index is always length - 1.

Q: What is printed by: System.out.println("PROGRAMMING".substring(0, 4));
* PROG
- PROGR
- ROGR
- RAMMING
> substring(0, 4) takes indexes 0 to 3. Index 4 is not included.

Q: What is printed by: System.out.println("PROGRAMMING".substring(4));
* RAMMING
- GRAMMING
- PROG
- AMMING
> substring(4) starts at index 4 (R) and goes to the end.

Q: What is printed by: System.out.println("Hello".substring(1, 3));
* el
- ell
- He
- llo
> Indexes 1 and 2: e and l. Index 3 is excluded.

Q: What is printed by: System.out.println("Java".equals("java"));
* false
- true
- 0
- Compile error
> equals() is case-sensitive, so J and j are different.

Q: What is printed by: System.out.println("Java".equalsIgnoreCase("java"));
* true
- false
- 1
- java
> equalsIgnoreCase ignores uppercase and lowercase.

Q: Why should you use equals() instead of == to compare Strings?
* == checks if both point to the same object in memory; equals() checks the text
- == is slower but more accurate
- equals() only works on numbers
- == ignores letter case
> For objects like String, == compares references, not the characters.

Q: What is printed by: String x1 = "java"; String x2 = new String("java"); System.out.println(x1 == x2);
* false
- true
- java
- Compile error
> new String creates a separate object, so == is false even though the text matches.

Q: What does "PROGRAMMING".contains("gram") return?
* false
- true
- 4
- gram
> contains() is case-sensitive. "GRAM" is inside, but lowercase "gram" is not.

Q: What is printed by: System.out.println("Java Programming".toUpperCase());
* JAVA PROGRAMMING
- Java Programming
- java programming
- JAVA programming
> toUpperCase returns a new String with every letter capitalized.

Q: What is printed by: String s = "code"; s.toUpperCase(); System.out.println(s);
* code
- CODE
- Code
- Compile error
> Strings cannot change. The uppercase result was never stored back in s.

Q: What does trim() remove?
* Spaces at the beginning and end of a String only
- Every space in the String
- Only the spaces between words
- The first and last characters
> trim() keeps the spaces between words.

Q: What is printed by: System.out.println("banana".replace('a', 'o'));
* bonono
- bonana
- banano
- obnono
> replace() changes every 'a' to 'o', not just the first one.

Q: What is printed by: System.out.println("BANANA".indexOf('N'));
* 2
- 3
- 1
- -1
> B=0, A=1, N=2. indexOf returns the first match.

Q: What does indexOf return when the text is NOT found?
* -1
- 0
- null
- It crashes
> -1 means "not found," because 0 is a real index.

Q: In a loop through String s, which condition is correct?
* i < s.length()
- i <= s.length()
- i < s.length
- i <= s.length() + 1
> The last index is length - 1, so stop before length. Strings use length() with parentheses.

Q: What is the FIRST character printed by: String c = "LEBRON JAMES"; for (int i = 0; i < c.length(); i++) System.out.print(c.charAt(i) + " ");
* L
- E
- S
- 12
> The loop starts at index 0, which is L.

Q: Which loop header prints the word s in reverse?
* for (int i = s.length() - 1; i >= 0; i--)
- for (int i = 0; i < s.length(); i++)
- for (int i = s.length(); i > 0; i--)
- for (int i = s.length() - 1; i > 0; i++)
> Start at the last index and count down to 0.

Q: What is the reverse of the word "CODE"?
* EDOC
- CODE
- DOCE
- EDCO
> Reading C-O-D-E from the end gives E-D-O-C.

Q: Which check correctly tests if word is a palindrome, ignoring case (reversed holds the reversed word)?
* word.equalsIgnoreCase(reversed)
- word == reversed
- word.equals(reversed.toUpperCase())
- word.length() == reversed.length()
> Compare the text, ignore case. == compares memory, and equal lengths prove nothing.

Q: A username must have AT LEAST 5 characters. Which condition is correct?
* username.length() >= 5
- username.length() > 5
- username.length() == 5
- username.length >= 5
> "At least 5" includes 5, so use >=. Strings need length().

Q: In the vowel and consonant counter, why check Character.isLetter(ch) first?
* So spaces, digits, and symbols are not counted as consonants
- So uppercase letters are skipped
- Because vowels are not letters
- To convert the character to lowercase
> Only letters should be counted. Everything else is ignored.

Q: What is printed by: System.out.println("Java".charAt(0) + "Java".charAt(3));
* 171
- Ja
- J a
- Compile error
> charAt returns chars, and char + char adds the numbers: 'J' (74) + 'a' (97) = 171.

Q: What is an array?
* A special object that stores a collection of data of the same type
- A single variable that holds one value
- A method that converts Strings to numbers
- A loop that repeats code
> All elements of an array must be the same data type.

Q: An array always starts at index:
* 0
- 1
- -1
- Any number you choose
> The first element of every Java array is at index 0.

Q: Which line correctly declares and creates an array for 5 integers?
* int[] numbers = new int[5];
- int numbers = new int[5];
- int[] numbers = int[5];
- int[5] numbers = new int[];
> Syntax: Base_Type[] Array_Name = new Base_Type[Length];

Q: After int[] numbers = new int[5]; what is the value of numbers[2]?
* 0
- null
- 5
- It is random garbage
> int array elements start at 0 by default.

Q: What is the default value of each element in a new String[3]?
* null
- "" (empty String)
- 0
- " "
> Object arrays like String start with null (no object yet).

Q: For int[] numbers = {10, 20, 30, 40, 50}; what is numbers.length?
* 5
- 4
- 50
- 6
> There are 5 elements. The last index is 4, but the length is 5.

Q: For int[] numbers = {10, 20, 30, 40, 50}; what is printed by System.out.println(numbers[4]);
* 50
- 40
- ArrayIndexOutOfBoundsException
- 4
> Index 4 is the 5th and last element, 50.

Q: For int[] numbers = {10, 20, 30, 40, 50}; what is numbers[1] + numbers[3]?
* 60
- 50
- 40
- 70
> numbers[1] is 20 and numbers[3] is 40. (One slide wrongly says 20 + 30 = 50.)

Q: For int[] numbers = {10, 20, 30, 40, 50}; what does System.out.println(numbers[3] += 10); print?
* 50
- 40
- 10
- true
> += adds 10 to numbers[3] (40) and stores 50.

Q: For int[] numbers = {10, 20, 30, 40, 50}; what does System.out.println(++numbers[4]); print?
* 51
- 50
- 5
- 6
> Pre-increment adds 1 first, then prints the new value.

Q: For int[] numbers = {10, 20, 30, 40, 50}; what is !(numbers[3] > numbers[2])?
* false
- true
- 10
- Compile error
> 40 > 30 is true, and !true is false.

Q: What happens when a program uses numbers[5] on an array of length 5?
* It crashes at run time with ArrayIndexOutOfBoundsException
- It returns 0
- It returns the last element
- The compiler adds a new element
> Valid indexes are 0 to 4. Java checks this when the program runs.

Q: How do you get the number of elements in an array called arr?
* arr.length
- arr.length()
- arr.size()
- length(arr)
> Arrays use the .length property with no parentheses.

Q: Which is a compile error?
* int[] a; a = {1, 2, 3};
- int[] a = {1, 2, 3};
- int[] a = new int[3];
- int[] a; a = new int[3];
> The { } initializer list only works on the same line as the declaration.

Q: Which loop correctly visits every element of array arr?
* for (int i = 0; i < arr.length; i++)
- for (int i = 1; i <= arr.length; i++)
- for (int i = 0; i <= arr.length; i++)
- for (int i = 1; i < arr.length; i++)
> Start at index 0 and stop before length.

Q: In the grades example, what is printed by System.out.println("Student " + (i + 1) + ": " + grades[i]); when i is 0 and grades[0] is 90?
* Student 1: 90
- Student 0: 90
- Student 01: 90
- Student 1: 85
> (i + 1) turns index 0 into the human number 1.

Q: Five numbers 5, 10, 15, 20, 15 are entered into an array. What are the sum and average using (double) sum / numbers.length?
* Sum 65, Average 13.0
- Sum 65, Average 13
- Sum 60, Average 12.0
- Sum 65, Average 13.5
> 5+10+15+20+15 = 65, and 65.0 / 5 = 13.0.

Q: Why write average = (double) sum / numbers.length; instead of sum / numbers.length?
* To avoid integer division, which cuts off the decimal part
- Because arrays can only hold doubles
- Because length is a double
- To round the answer up
> int / int drops the decimal. Casting one side to double keeps it.

Q: Why must int sum = 0; be set before the loop that adds array elements?
* A local variable must have a value before += can use it
- Because arrays start at index 0
- Because sum is a keyword
- It is optional; Java sets it to 0 automatically
> Local variables have no default value. Using sum += x without initializing it is a compile error.

Q: Which condition tests if nums[i] is even?
* nums[i] % 2 == 0
- nums[i] / 2 == 0
- nums[i] % 2 == 1
- nums[i] == 2
> An even number has no remainder when divided by 2.

Q: Scanner has no nextChar(). How do you read one character from the user?
* sc.next().charAt(0)
- sc.nextChar()
- (char) sc.nextLine()
- sc.nextInt().charAt(0)
> Read a String, then take its first character with charAt(0).

Q: What is a 2D array?
* A collection of data organized in rows and columns, like a table
- An array that can only hold two elements
- Two separate 1D arrays with the same name
- An array of characters only
> A 2D array is a grid. A 1D array is like a single row of lockers.

Q: When you access arr[1][2] in a 2D array, the numbers mean:
* row 1, column 2
- column 1, row 2
- element 1 to element 2
- 1 row and 2 columns in total
> Row index first, then column index.

Q: How many elements does new int[3][4] create?
* 12
- 7
- 3
- 4
> 3 rows times 4 columns = 12 elements.

Q: For int[][] t = new int[3][4]; what is t.length?
* 3
- 4
- 12
- 7
> In a 2D array, arr.length is the number of rows.

Q: For int[][] t = new int[3][4]; what is t[0].length?
* 4
- 3
- 12
- 0
> arr[0].length is the number of columns in row 0.

Q: For String[][] fruits = {{"Apple","Banana","Cherry"},{"Mango","Orange","Grapes"},{"Pineapple","Melon","Kiwi"}}; what is fruits[2][2]?
* Kiwi
- Orange
- Cherry
- Pineapple
> Row 2 is Pineapple, Melon, Kiwi. Column 2 of that row is Kiwi.

Q: For the same fruits array, what is fruits[1][1]?
* Orange
- Mango
- Banana
- Melon
> Row 1 is Mango, Orange, Grapes. Column 1 is Orange.

Q: For int[][] n = {{10,20,30,40,40},{20,30,40,50,60},{30,40,50,60,70},{80,90,100,120,130}}; what is n[3][4] + n[0][0]?
* 140
- 130
- 90
- 50
> n[3][4] is 130 (last row, last column) and n[0][0] is 10.

Q: For the same array n, what is n[3][1] - n[2][3]?
* 30
- 40
- -30
- 20
> n[3][1] is 90 and n[2][3] is 60. 90 - 60 = 30.

Q: For the same array n, what is !(n[1][2] >= n[1][1])?
* false
- true
- 10
- 40
> n[1][2] is 40 and n[1][1] is 30. 40 >= 30 is true, so !true is false.

Q: For the same array n, what does System.out.println(++n[3][4]); print?
* 131
- 130
- 140
- 31
> n[3][4] is 130. Pre-increment makes it 131 and prints it.

Q: In nested loops that display a 2D array, what does the OUTER loop usually go through?
* The rows
- The columns
- Only the first row
- The characters of each String
> Outer loop = rows (i), inner loop = columns (j).

Q: Which inner loop header works even when rows have different lengths?
* for (int j = 0; j < arr[i].length; j++)
- for (int j = 0; j < arr.length; j++)
- for (int j = 0; j < 5; j++)
- for (int j = 0; j <= arr[i].length; j++)
> arr[i].length is the number of columns in the current row.

Q: In nested loops printing a 2D array, where does System.out.println(); go so each row is on its own line?
* After the inner loop, inside the outer loop
- Inside the inner loop
- Before the outer loop
- After the outer loop
> It ends the line once each row is done.

Q: For the matrix {{1,2,3},{4,5,6},{7,8,9}}, what is the sum of row 2 (the third row)?
* 24
- 18
- 15
- 12
> Row 2 is 7, 8, 9, and 7 + 8 + 9 = 24.

Q: For the matrix {{1,2,3},{4,5,6},{7,8,9}}, what is the sum of column 0 (the first column)?
* 12
- 6
- 15
- 24
> Column 0 is 1, 4, 7, and 1 + 4 + 7 = 12.

Q: When computing each row sum with nested loops, where should rowSum = 0 be set?
* Inside the outer loop, before the inner loop
- Once, before both loops
- Inside the inner loop
- After both loops
> Resetting it for every row stops the sums from piling up.

Q: In the performance task, what is the sum of the letters in the word JAVA using (int) casting?
* 290
- 286
- 302
- 260
> J 74 + A 65 + V 86 + A 65 = 290.

Q: In the 2D letter array {{'A'..'E'},{'F'..'J'},{'K'..'O'},{'P'..'T'},{'U'..'Y'},{'Z'}}, where is the letter J?
* letters[1][4]
- letters[1][5]
- letters[2][0]
- letters[0][9]
> J is position 9. Row = 9 / 5 = 1, column = 9 % 5 = 4.

Q: In that same letter array, what is letters[5].length?
* 1
- 5
- 6
- 26
> The last row only holds 'Z'. Rows with different lengths make a jagged array.

Q: What are the two types of Java arrays in this course?
* One-dimensional (1D) and two-dimensional / multidimensional (2D)
- Static and dynamic
- char arrays and String arrays
- Primitive and boolean
> A 1D array is a single row. A 2D array has rows and columns.

Q: In the final exam program, which menu number exits the program?
* 7
- 6
- 0
- 1
> 1 to 6 are the tasks and 7 is EXIT THE PROGRAM.

Q: Which loop is best for the exam's menu, so it shows at least once and repeats until the user picks 7?
* do-while
- for
- while (false)
- No loop is needed
> do-while runs the body first, then checks while (choice != 7).

Q: In the menu's switch, what happens if you forget break; at the end of case 1?
* It falls through and also runs case 2
- The program stops
- The default case is skipped
- Nothing; break is optional with no effect
> Without break, execution continues into the next case.

Q: The menu reads choice = sc.nextInt(); and Case 1 then calls sc.nextLine() for a message. The message prompt gets skipped. What is the fix?
* Add sc.nextLine(); right after sc.nextInt();
- Change nextLine() to nextInt()
- Remove the break statements
- Use System.out.print instead of println
> nextInt() leaves the Enter behind. An extra nextLine() eats it.

Q: Which is the best written definition of a sequence statement?
* Statements run one after another from top to bottom, with no skipping or repeating
- Statements that choose a path based on a condition
- Statements that repeat while a condition is true
- Statements that store values in rows and columns
> Sequence is the simplest control structure: straight-line order.

Q: Which list correctly names the types of selection statements?
* if, if-else, if-else-if ladder, nested if, switch
- for, while, do-while
- algorithm, pseudocode, flowchart
- 1D array and 2D array
> for, while, and do-while are iteration statements.

Q: Which list correctly names the types of iteration statements?
* for, while, do-while
- if, if-else, switch
- sequence, selection, iteration
- parseInt, parseDouble, parseBoolean
> These are the three loops. A nested loop is a loop inside another loop.

Q: Which are three problem-solving tools used in programming?
* Algorithm, pseudocode, flowchart
- Compiler, interpreter, JVM
- if, for, switch
- Scanner, String, Character
> These three tools plan the logic before coding.

Q: Who is known as the father of Java?
* James Gosling
- Bill Gates
- Dennis Ritchie
- Larry Ellison
> James Gosling led the Green Project at Sun Microsystems.

Q: What was Java's name right before it was called Java?
* Oak
- Greentalk
- Coffee
- C++
> Greentalk came first, then Oak. Oak was already trademarked, so it became Java.

Q: Which company bought Sun Microsystems in 2010 and now owns Java?
* Oracle
- Microsoft
- Google
- IBM
> Oracle acquired Sun Microsystems in 2010.

Q: How many points is the practical part of the final exam worth, and how long do you have?
* 100 points, 2 hours
- 50 points, 1 hour
- 150 points, 3 hours
- 100 points, 1 hour
> The written part is 50 points and the practical part is 100 points, within 2 hours.
```
