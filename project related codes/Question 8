#include <stdio.h>

int main() {
    int a, b, c, maxTernary, maxIf;
    printf("Enter three integers: ");
    scanf("%d %d %d", &a, &b, &c);

    // Ternary operator
    maxTernary = (a > b) ? ((a > c) ? a : c) : ((b > c) ? b : c);

    // If-else statement
    if (a >= b && a >= c)
        maxIf = a;
    else if (b >= a && b >= c)
        maxIf = b;
    else
        maxIf = c;

    printf("Greatest (Ternary): %d\n", maxTernary);
    printf("Greatest (If-Else): %d\n", maxIf);

    // Type casting
    int num = 65;
    float f = (float)num / 2;
    char ch = (char)num;
    printf("Int to Float: %.2f\n", f);
    printf("Int to Char: %c\n", ch);
    printf("Float to Int: %d\n", (int)f);

    return 0;
}