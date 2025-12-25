*This activity has been created as part of the 42 curriculum by aalshoub*
# ft_printf

## Description
printf is a C standard library function used to print text and formatted data to the console.

In 42 projects, you implement ft_printf, a custom version that works like printf. It:
- Takes a format string with placeholders (specifiers) like %c, %s, %d, %x, %p, %%.
- Accepts a variable number of arguments corresponding to the placeholders.
- Prints characters, numbers, strings, hex values, pointers, and the percent sign.
- Returns the number of characters printed.
Supported Specifiers in ft_printf :
- %c : Single character.
- %s : String.
- %d, %i : Signed integer.
- %u : Unsigned integer.
- %x : Hexadecimal (lowercase).
- %X : Hexadecimal (uppercase).
- %p : Pointer address (0x...).
- %% : Literal percent sign

## Instructions
  A function  may be called with a varying number of arguments of varying types.  The include file
<stdarg.h> declares a type va_list and defines three macros for stepping through a list of  argu‐
ments whose number and types are not known to the called function.
The called  function  must  declare  an  object  of  type  va_list  which  is used by the macros
va_start(), va_arg(), and va_end().

## Algorithm and Data structure
The ft_printf function is implemented using a clear algorithm and simple data structures to handle variable arguments and format specifiers efficiently.

Algorithm Overview:
- Initialize variables:
Use a va_list to handle the variable number of arguments, Initialize a counter to track the total number of characters printed.
- Iterate over the format string
For each character in the format string:
If it is not %, print it directly and increment the counter, If it is %, check the next character for a format specifier.
- Handle format specifiers:
Use a helper function (format) to:
Retrieve the corresponding argument using va_arg, Call the appropriate function to print it (%c, %s, %d, %u, %x, %X, %p, %%), Return the number of characters printed for that argument.
- Continue until the end of the string
Move through the format string and print each character or argument.
- Return total characters printed:
Close the va_list and return the counter.

Data Structures Used :
va_list from <stdarg.h> to access variable arguments dynamically.
Primitive types (int, char *, unsigned int, void *) for counters, strings, numbers, and pointers.

## Resources
- Man pages for function behaviors
- 42 project guides
- AI for testing and explanations
- Peer collaboration
