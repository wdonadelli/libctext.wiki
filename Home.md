# Text Manipulation Library - cText

**cText** is a library written in C language with a focus on text manipulation (strings) using methods whose use is similar to object-oriented programming using structures.

The present tool was built from the existing libraries in the C language: `stdio`, `stdlib`, `string` and `ctype`. Therefore, its limitations can affect the functioning of the library.

### Links

- [GitHub](https://github.com/wdonadelli/libctext)
- [libctext.h](https://wdonadelli.github.io/libctext/libctext.h)
- [libctext.c](https://wdonadelli.github.io/libctext/libctext.c)

## The Builder

The construction of the structure is done from the macro `new_String`:

```c
#define new_String(var, str)
```

- `var`: (required) Defines the name of the variable where the structure will be defined.
- `str`: (required) Initial text to be assigned to the variable.

It is not necessary to define the type of the variable. The macro `new_String` will define the type of the variable as being `NewTextObject`, the difference given by the macro `CTEXT_MAIN_TYPE`.

```c
//Example:
new_String(myString, "My initial text!");
```

`myString` is the name of the variable that will receive the structure of type `NewTextObject` and "_My initial text!_" is the initial defined string.

<!--.........................................................................-->

## Methods

The structure has methods that encompass definition, obtaining, manipulation, reading, writing and String properties, as follows.

<!--.........................................................................-->

### set

Tool to define a new value for the String.

```c
char * set(char *str);
```

- `str`: (required) String to be defined.

Returns a pointer to the defined String.

```c
//Example:
myString.set("My new text");
//"My new text" was defined as the new string value.
```


<!--.........................................................................-->

### get

Tool that gets the pointer to the defined String.

```c
char * get(void);
```

Returns a pointer to the defined String.

```c
//Example:
printf(">> %s <<\n", myString.get());
//The String pointer was passed to the printf function.
```

<!--.........................................................................-->

### add

Tool that adds the informed value to the defined String, joining them.

```c
char * add(char *str);
```

- `str`: (required) String to be added to the end of the current value.

Returns a pointer to the new string.

```c
//Example:
myString.set("My text");
myString.add(" is beautiful!");
//The new value of the String went from "My text" to "My text is beautiful!".
```

<!--.........................................................................-->

### write

Tool to print (with line break) the value of the String in standard output (screen).

```c
int write(void);
```

Returns 0 if no problems were found.

<!--.........................................................................-->

### read

Tool to define a new String value from standard input.

```c
int read(char *msg);
```

- `msg`: (required) Explanatory message to be displayed on standard output when receiving the new value.

Returns 0 if no problems were found.

```c
//Example:
myString.read("Enter a new String: ");
//The phrase "Enter a new String:" will be displayed on standard output and will wait for user input.
```

<!--.........................................................................-->

### fwrite

Tool to write the value of the String in the specified text file.

```c
int fwrite(char *file);
```

- `file`: (required) Path of the text file.

Returns 0 if no problems were found.

```c
//Example:
myString.set("Hello...");
myString.fwrite("myFile.txt");
//The contents of the text file "myFile.txt" will be set to the value "Hello...".
```

<!--.........................................................................-->

### fread

Tool that defines the value of the String from the contents of a text file.

```c
int fread(char *file);
```

- `file`: (required) Path of the text file.

Returns 0 if no problems were found.

```c
//Example:
myString.fread("myFile.txt");
//The value of the String was defined with the textual content of the file "myFile.txt".
```

<!--.........................................................................-->

### ltrim

Tool to remove the blanks to the left of the String.

```c
char * ltrim(void);
```

Returns a pointer to the String after handling it.

```c
//Example:
myString.set("  My    New   Text   ");
myString.ltrim();
//Change the String from "  My    New   Text   " to "My    New   Text   ".
```

<!--.........................................................................-->

### rtrim

Tool to remove the blanks to the right of the String.

```c
char * rtrim(void);
```

Returns a pointer to the String after handling it.

```c
//Example:
myString.set("  My    New   Text   ");
myString.rtrim();
//Change the String from "  My    New   Text   " to "  My    New   Text".
```

<!--.........................................................................-->

### trim

Tool to remove the blanks to the right and left of the String.

```c
char * trim(void);
```

Returns a pointer to the String after handling it.

```c
//Example:
myString.set("  My    New   Text   ");
myString.trim();
//Change the String from "  My    New   Text   " to "My    New   Text".
```

<!--.........................................................................-->

### clear

Tool to remove excess blanks.

```c
char * clear(void);
```

Returns a pointer to the String after handling it.

```c
//Example:
myString.set("  My    New   Text   ");
myString.clear();
//Change the String from "  My    New   Text   " to "My New Text".
```

<!--.........................................................................-->

### lower

Tool to convert the String to lowercase (may have limitations).

```c
char * lower(void);
```

Returns a pointer to the String after handling it.

<!--.........................................................................-->

### upper

Tool to convert the String to uppercase (may have limitations).

```c
char * upper(void);
```

Returns a pointer to the String after handling it.

<!--.........................................................................-->

### title

Tool that converts characters to lowercase, leaving only the first letter of each word in uppercase. (may have limitations).

```c
char * title(void);
```

Returns a pointer to the String after handling it.

```c
//Example:
myString.set("my TEXT!");
myString.title();
//Converts the string "my TEXT!" to "My Text!".
```

<!--.........................................................................-->

### len

Tool that informs the size of the String.

```c
unsigned long int len(void);
```
Returns an integer that represents the number of characters

```c
//Example:
myString.set("My text");
myString.len();
//It will return the whole number 7.
```

<!--.........................................................................-->

### match

Tool that compares the value of the String with the given argument.

```c
int match(char *str);
```

- `str`: (required) Text to compare.

Returns 1 if the String is equal to the given argument or 0 otherwise.

```c
//Example:
myString.set("Hello...");
myString.match("hello...");
//It will return 0 since the String and the argument are not the same.
```

<!--.........................................................................-->

### index

Tool that returns the index of the first occurrence of the attribute informed in the String.

```c
unsigned long int index(char *str);
```

- `str`: (required) Text to be found.

Returns an integer indicating the occurrence index or -1 if not found.

```c
//Example:
myString.set("Hello...");
myString.index("ll");
//Number 2 will return.
```

<!--.........................................................................-->

### replace

Tool that replaces one part of the string with another.

```c
int replace(char *str1,char *str2);
```

- `str1`: (required) Text to be replaced.
- `str2`: (required) Text that will replace the value entered.

Returns 0 if no problems were found.

```c
//Example:
myString.set("Hello...");
myString.index("ll", "LL");
//It will return 0 and the new String value will be "HeLLo...".
```
