#include <stdio.h>

int main() {
    int n;
    printf("Enter number of students: ");
    scanf("%d", &n);
    int marks[n], total = 0, max, min;

    printf("Enter marks: ");
    for (int i = 0; i < n; i++) {
        scanf("%d", &marks[i]);
        total += marks[i];
        if (i == 0 || marks[i] > max) max = marks[i];
        if (i == 0 || marks[i] < min) min = marks[i];
    }
    printf("Total: %d, Avg: %.2f, Highest: %d, Lowest: %d\n", total, (float)total / n, max, min);

    int r = 2, c = 2, A[2][2], B[2][2], Sum[2][2];
    printf("Enter 2x2 Matrix A:\n");
    for (int i = 0; i < r; i++)
        for (int j = 0; j < c; j++)
            scanf("%d", &A[i][j]);

    printf("Enter 2x2 Matrix B:\n");
    for (int i = 0; i < r; i++)
        for (int j = 0; j < c; j++)
            scanf("%d", &B[i][j]);

    printf("Matrix Addition:\n");
    for (int i = 0; i < r; i++) {
        for (int j = 0; j < c; j++) {
            Sum[i][j] = A[i][j] + B[i][j];
            printf("%d ", Sum[i][j]);
        }
        printf("\n");
    }
    return 0;
}