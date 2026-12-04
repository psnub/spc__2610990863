#include <stdio.h>

int globalVar = 100;

int main() {
    int local_int = 25;
    float studentMarks = 89.5f;
    char grade = 'A';

    printf("Global: %d\n", globalVar);
    printf("Local int: %d\n", local_int);
    printf("Float: %.2f\n", studentMarks);
    printf("Char: %c\n", grade);

    {
        int blockVar = 50;
        printf("Block scope variable: %d\n", blockVar);
    }
    return 0;
}