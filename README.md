# Project-10
Snake-Water-Gun Game
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

const char *opt[] = {"Snake", "Water", "Gun"};

int result(int p, int c) {
    if (p == c) return 0;
    if ((p == 0 && c == 1) ||
        (p == 1 && c == 2) ||
        (p == 2 && c == 0))
        return 1;
    return -1;
}

int main() {
    int p, c, r;

    srand(time(0));

    printf("0: Snake\n1: Water\n2: Gun\n");
    printf("Enter your choice: ");
    scanf("%d", &p);

    if (p < 0 || p > 2) {
        printf("Invalid\n");
        return 0;
    }

    c = rand() % 3;

    printf("You: %s\n", opt[p]);
    printf("Computer: %s\n", opt[c]);

    r = result(p, c);

    if (r == 0) printf("Draw\n");
    else if (r == 1) printf("You Win\n");
    else printf("You Lose\n");

    return 0;
}
