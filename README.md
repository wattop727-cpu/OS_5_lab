# OS Lab 5 - Classification of C Functions

This lab demonstrates the four types of C functions based on arguments and return values.

## Question / Lab Sheet
- [OS_5_lab.pdf](./OS_5_lab.pdf)
- ![Question](./images/question-1.png)

## Programs

### 1. No arguments, no return value (`one.c`)
```c
#include <stdio.h>

void print_something(void) {
    printf("No arguments and No return!\n");
}

int main(void) {
    print_something();
    return 0;
}
```
**Output:**

![Output one](./images/output-one.png)

### 2. No arguments, with return value (`two.c`)
```c
#include <stdio.h>

int get_fixed_number(void) {
    return 42;
}

int main(void) {
    int n = get_fixed_number();
    printf("Got: %d\n", n);
    return 0;
}
```
**Output:**

![Output two](./images/output-two.png)

### 3. With arguments, no return value (`three.c`)
```c
#include <stdio.h>

void print_sum(int a, int b) {
    printf("Sum is: %d\n", a + b);
}

int main(void) {
    print_sum(5, 3);
    return 0;
}
```
**Output:**

![Output three](./images/output-three.png)

### 4. With arguments, with return value (`four.c`)
```c
#include <stdio.h>

int add(int a, int b) {
    return a + b;
}

int main(void) {
    int result = add(5, 3);
    printf("Result: %d\n", result);
    return 0;
}
```
**Output:**

![Output four](./images/output-four.png)

## How to compile and run
```bash
gcc one.c -o one && ./one
gcc two.c -o two && ./two
gcc three.c -o three && ./three
gcc four.c -o four && ./four
```
