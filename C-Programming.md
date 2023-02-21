How to compile a *.c file without a main function?
* `gcc -c -Wall -Wextra -Werror <filename1>`



How to work with pointers?
* Declaration:
```C
<Datatype> *<ptr_Name>;
unsigned char *ptr; //pointer to an unsigned char with the name ptr created - it points to nowhere!
unsigned char c; //variable of size 1 byte, unsigned char with the name c created - its content is garbage!
```
* Assignement:
```C
<ptr_Name> = &<Var_Name>
c = 'T';
ptr = &c; //the pointer ptr is pointing to c now
```
* Usage:
```C
*ptr = 'F'; //the value of c becomes 'F'
printf("%c", ptr); //will print 'F'
```

What is a void pointer?
* It can point to every other datatype
* Pointer arithmetic is not possible with void pointer due to its concrete size.
* It can’t be used as dereferenced.

What is `NULL`?
* Null is a built-in constant that has a value of zero. Its used for pointers

What is the difference of `NULL` - `0` - `\0`?
* Technically, they are all the same. All bits are 00000000, but there is a usecase for everyone The compiler will implicitly convert the type in case of a mismatch
* NULL is a pointer
* 0 is the value of a number default integer
* '\0' is string end terminator one byte size

How to close the stdio/stdout stream?
* `close(stdio);`
* `close(stdout);`

How to reopen stdio/stdout stream?
* freopen(
* `freopen("/dev/tty", "w", stdout);`
* `stdout = fdopen(open("/dev/tty", O_WRONLY), "w");`

How to copy a string in C?
* strcpy, strncpy - copy a string
```C
char *strcpy(char *dest, const char *src);
char *strncpy(char *dest, const char *src, size_t n);
```

How to read userinput?
```C
int main(void) 
{
    char c;
    scanf("%c%*c", &c); //reads one character discards buffer

    char word[100];
    scanf("%s%*c", word); //reads one word discards buffer

    char string[100];
    scanf("%[^\n]%*c", string); //reads one line till it finds '\n' discards buffer
    // [] is the scanset character
    // ^\n stands for taking input until a newline is encountered.
    // Then, with this %*c, it reads the newline character and here, the used * indicates that this newline character is discarded.

    printf("%c\n%s\n%s\n", c, word, string); 
    return (0);
}
```

How to work with function pointers?
```C
void (*moveX)(void) = NULL; // declaring function pointer and initialising with NULL
moveX = &aFunction; // assigning function to pointer
(*moveX)(); // execution of function
```

How to work with a struct?
```C
typedef struct Pos
{
    int y;
    int x;
} t_Pos;
...

t_Pos point;
point.y = 1;
point.x = 4;

```