#include <stdio.h>

int main() {
    int a = 0, b = 1, next;
    printf("First 10 Fibonacci: ");
    for (int i = 0; i < 10; i++) {
        printf("%d ", a);
        next = a + b;
        a = b;
        b = next;
    }
    printf("\n");

    int n, sum = 0;
    printf("Enter N: ");
    scanf("%d", &n);
    for (int i = 2; i <= n; i += 2)
        sum += i;
    printf("Sum of even numbers till %d = %d\n", n, sum);

    printf("Loop with continue & break: ");
    for (int i = 1; i <= 10; i++) {
        if (i == 3) continue;
        if (i == 6) break;
        printf("%d ", i);
    }

    printf("\nUsing goto: ");
    int k = 1;
start:
    printf("%d ", k++);
    if (k <= 3) goto start;
    printf("\n");

    return 0;
}