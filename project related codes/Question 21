#include <stdio.h>

int extVar = 50;

void demoStatic() {
    static int s = 0;
    s++;
    printf("Static var: %d\n", s);
}

int main() {
    auto int a = 10;
    register int r = 20;
    extern int extVar;

    printf("Auto: %d\n", a);
    printf("Register: %d\n", r);
    printf("Extern: %d\n", extVar);

    demoStatic();
    demoStatic();
    return 0;
}