#include <stdio.h>

int main() {
    char ch;
    int num;

    // (i) Vowel or Consonant
    printf("Enter an alphabet: ");
    scanf(" %c", &ch);
    switch (ch) {
        case 'a': case 'e': case 'i': case 'o': case 'u':
        case 'A': case 'E': case 'I': case 'O': case 'U':
            printf("%c is a Vowel.\n", ch);
            break;
        default:
            printf("%c is a Consonant.\n", ch);
    }

    // (ii) Positive, Negative, or Zero
    printf("Enter a number: ");
    scanf("%d", &num);
    switch (num > 0) {
        case 1:
            printf("Positive\n");
            break;
        case 0:
            switch (num < 0) {
                case 1: printf("Negative\n"); break;
                case 0: printf("Zero\n"); break;
            }
            break;
    }
    return 0;
}