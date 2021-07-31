# Style Guide
The rules here apply unless something else is required to produce a matching rom.

## Naming
|Type|Style|
|-|-|
|Function|Snake_PascalCase|
|Struct Name|PascalCase|
|Local Variable|snake_case|
|Global Variable|gCamelCase|
|Static Variable|sCamelCase|
|Enum Variable|eCamelCase|
|Enumerators|SNAKE_CASE_CAPS|
|Define|SNAKE_CASE_CAPS|
|Const|SNAKE_CASE_CAPS|

For functions, use PascalCase if function cannot be categorized

## Indentation and Alignment
An indent is 4 spaces.

If possible, align defines, ='s, and block comment *'s with each other.
```c
/*
 * Keep things vertically aligned when possible!
 */
#define FOO    (1)
#define BAR    (2)
#define FOOBAR (3)

void FooBar(void) {
    int32_t foo    = FOO;
    int32_t bar    = BAR;
    int32_t foobar = FOOBAR;
}
```

## Braces
Keep braces on the same line with a single space. else and else if go to a new-line.
```c
if (foo) {
}
else if (bar) {
}
else {
}
```

## Pointers
Pointers are aligned with the type (left-sided)

```c
int32_t* foo;
```

