# c-programming-language


Understanding C Pointers
A pointer in C is a variable that stores the memory address of another variable.
Key Operators
 * & (Address-of operator): Used to get the memory address of a variable.
 * * (Dereference operator): Used to access or modify the value at a specific memory address.
Example
#include <stdio.h>

int main() {
    int num = 10;
    int *ptr = &num;
    printf("Value of num: %d\n", num);
    printf("Address of num: %p\n", ptr);
    printf("Value using pointer: %d\n", *ptr);
    return 0;
}
