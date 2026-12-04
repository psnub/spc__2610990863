#include <stdio.h>

struct Employee {
    int id;
    char name[50];
    float salary[3]; // Array within structure (e.g., 3 months salary)
};

int main() {
    struct Employee emp[5]; // Array of structure

    for (int i = 0; i < 5; i++) {
        printf("Employee %d - Enter ID and Name: ", i + 1);
        scanf("%d %s", &emp[i].id, emp[i].name);
        printf("Enter 3 months salaries: ");
        for (int j = 0; j < 3; j++)
            scanf("%f", &emp[i].salary[j]);
    }

    printf("\n--- Employee Details ---\n");
    for (int i = 0; i < 5; i++) {
        printf("ID: %d | Name: %s | Salaries: %.2f, %.2f, %.2f\n",
               emp[i].id, emp[i].name, emp[i].salary[0], emp[i].salary[1], emp[i].salary[2]);
    }
    return 0;
}