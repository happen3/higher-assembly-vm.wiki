# Importing libraries
You might wonder how to import libraries into your code?

Imagine you have this code:

```has
[
    "PUTS", "i+", "Hello, world!", "",
    "END DATA"
]
``` 

But want to expand it, if yes, follow this guide:

1. Add at the beginging of your code this instruction: `@INCLUDE`,
2. When this is done, add next to the newly created instruction an argument, it should be like that: `"whatever_module.hae"`.
3. Then, replace the "whatever_module.hae" with your module.
4. When finished, you have successfully imported a module and can start using its commands.

Here's an example logarithm program:

```has
[
    "@INCLUDE", "<math>",
    "LOGA", 152, 10,
    "NOP",
    "RCPY", 10, 16,
    "DEL", 16,
    "PUTSN", "i+", "Logarithm of 152 in base 10: ", "",
    "END DATA",
    "PUTS", "l+", "",
    "END DATA"
]
```
# Importing from the standard library

Now, if you have seen the previous example, you have seen in the "@INCLUDE", that there is the argument: "<math>".

It's fully normal, because when you import from the standard library, you should add a `<` at the beginging and a `>` at the end.

The standard library contains many built-in modules to be imported, and they're typically located in `lib` folder.

For instance, here's the code of sqrt.hae:

```python
# sqrt.hae
import math
if command == "SQRT":
    a = rom[position]
    reg[16] = math.sqrt(a)
```