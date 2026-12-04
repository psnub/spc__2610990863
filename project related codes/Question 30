#include <stdio.h>
#include <string.h>

void reverseStr(char *s) {
    for (int i = 0, j = (int)strlen(s) - 1; i < j; i++, j--) {
        char temp = s[i];
        s[i] = s[j];
        s[j] = temp;
    }
}

int main() {
    int choice;
    char s1[100], s2[100];

    do {
        printf("\n1. strlen\n2. strcpy\n3. strcat\n4. strcmp\n5. strrev\n6. Exit\nChoice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                printf("Enter string: ");
                scanf("%s", s1);
                printf("Length: %zu\n", strlen(s1));
                break;
            case 2:
                printf("Enter source string: ");
                scanf("%s", s1);
                strcpy(s2, s1);
                printf("Copied string: %s\n", s2);
                break;
            case 3:
                printf("Enter two strings: ");
                scanf("%s %s", s1, s2);
                strcat(s1, s2);
                printf("Concatenated: %s\n", s1);
                break;
            case 4:
                printf("Enter two strings: ");
                scanf("%s %s", s1, s2);
                if (strcmp(s1, s2) == 0) printf("Equal\n");
                else printf("Not Equal\n");
                break;
            case 5:
                printf("Enter string: ");
                scanf("%s", s1);
                reverseStr(s1);
                printf("Reversed: %s\n", s1);
                break;
            case 6:
                break;
            default:
                printf("Invalid choice\n");
        }
    } while (choice != 6);

    return 0;
}