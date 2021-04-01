# Text manipulation library - cText

** cText ** is a library written in C language with a focus on text manipulation (strings) using methods whose use is similar to object-oriented programming using structures.

The present tool was built from the existing libraries in the C language: `stdio`, `stdlib`, `string` and `ctype`. Therefore, its limitations can affect the functioning of the library.

## The Builder

The construction of the structure is done from the macro `new_String`:

```c
#define new_String(var, str)
```

- `var`: (required) Defines the name of the variable where the structure will be defined.
- `str`: (required) Initial text to be assigned to the variable.

It is not necessary to define the type of the variable. The macro `new_String` will define the type of the variable as being `NewTextObject`, the difference given by the macro `CTEXT_MAIN_TYPE`.

```c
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
myString.set("My new text");
```

_`"My new text"` was defined as the new string value._


<!--.........................................................................-->

### get

Tool that gets the pointer to the defined String.

```c
char * get(void);
```

Returns a pointer to the defined String.

```c
printf(">> %s <<\n", myString.get());
```

_The String pointer was passed to the printf function._

<!--.........................................................................-->

### add

Tool that adds the informed value to the defined String, joining them.

```c
char * add(char *str);
```

- `str`: (required) String to be added to the end of the current value.

Returns a pointer to the new string.

```c
myString.set("My text");
myString.add(" is beautiful!");
```

_The new value of the String went from `"My text"` to `"My text is beautiful!"`._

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
myString.read("Enter a new String: ");
```

_The phrase `"Enter a new String:"` will be displayed on standard output and will wait for user input._

<!--.........................................................................-->

### fwrite

Tool to write the value of the String in the specified text file.

```c
int fwrite(char *file);
```

- `file`: (required) Path of the text file.

Returns 0 if no problems were found.

```c
myString.set("Hello...");
myString.fwrite("myFile.txt");
```

_The contents of the text file `"myFile.txt"` will be set to the value `"Hello..."`._ 

<!--.........................................................................-->

### fread

Tool that defines the value of the String from the contents of a text file.

```c
int fread(char *file);
```

- `file`: (required) Path of the text file.

Returns 0 if no problems were found.

```c
myString.fread("myFile.txt");
```

_The value of the String was defined with the textual content of the file `"myFile.txt"`._


<!--.........................................................................-->

### ltrim

Tool to remove the blanks to the left of the String.

```c
char * ltrim(void);
```

Returns a pointer to the String after handling it.

```c
myString.set("  My    New   Text   ");
myString.ltrim();
```

_Change the String from `"  My    New   Text   "` to `"My    New   Text   "`._

<!--.........................................................................-->

### rtrim

Tool to remove the blanks to the right of the String.

```c
char * rtrim(void);
```

Returns a pointer to the String after handling it.

```c
myString.set("  My    New   Text   ");
myString.rtrim();
```

_Change the String from `"  My    New   Text   "` to `"  My    New   Text"`._

<!--.........................................................................-->

### trim

Tool to remove the blanks to the right and left of the String.

```c
char * trim(void);
```

Returns a pointer to the String after handling it.

```c
myString.set("  My    New   Text   ");
myString.trim();
```

_Change the String from `"  My    New   Text   "` to `"My    New   Text"`._

<!--.........................................................................-->

### clear

Tool to remove excess blanks.

```c
char * clear(void);
```

Returns a pointer to the String after handling it.

```c
myString.set("  My    New   Text   ");
myString.clear();
```

_Change the String from `"  My    New   Text   "` to `"My New Text"`._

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
myString.set("my TEXT!");
myString.title();
```

_Converts the string `"my TEXT!"` to `"My Text!"`._

<!--.........................................................................-->

### len

Tool that informs the size of the String.

```c
unsigned long int len(void);
```
Returns an integer that represents the number of characters

```c
myString.set("My text");
myString.len();
```

_It will return the whole number 7._

<!--.........................................................................-->

### match

Tool that compares the value of the String with the given argument.

```c
int match(char *str);
```

- `str`: (required) Text to compare.

Returns 1 if the String is equal to the given argument or 0 otherwise.

```c
myString.set("Hello...");
myString.match("hello...");
```

_It will return 0 since the String and the argument are not the same._ 

<!--.........................................................................-->

### index

Tool that returns the index of the first occurrence of the attribute informed in the String.

```c
unsigned long int index(char *str);
```

- `str`: (required) Text to be found.

Returns an integer indicating the occurrence index or -1 if not found.

```c
myString.set("Hello...");
myString.index("ll");
```

_Number 2 will return._ 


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
myString.set("Hello...");
myString.index("ll", "LL");
```

_It will return 0 and the new String value will be `"HeLLo..."`._ 

<!--.........................................................................-->

## Additional Notes

<!--.........................................................................-->

### Source Code

- [libctext.h](https://wdonadelli.github.io/libctext/libctext.h)
- [libctext.c](https://wdonadelli.github.io/libctext/libctext.c)

<!--.........................................................................-->

### Compilation (GCC) 

To compile the source code it is necessary to use the `-l sqlite3` flag.

```sh
gcc -c libctext.c
```

<!--.........................................................................-->

### Versions

<!--.........................................................................-->

### v0.0.0 (2021-04-04)

- Initial release.

<!--.........................................................................-->

### Authors

- Willian Donadelli (<wdonadelli@gmail.com>)
