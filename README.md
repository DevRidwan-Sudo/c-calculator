#include <stdio.h>

int main() {
    int choice;
    double num1, num2, result;

    printf("=== Simple C Calculator ===\n");

    while (1) {
        printf("\nChoose an operation:\n");
        printf("1. Addition (+)\n");
        printf("2. Subtraction (-)\n");
        printf("3. Multiplication (*)\n");
        printf("4. Division (/)\n");
        printf("5. Exit\n");

        printf("Enter your choice: ");
        scanf("%d", &choice);

        if (choice == 5) {
            printf("Exiting calculator...\n");
            break;
        }

        if (choice < 1 || choice > 5) {
            printf("Invalid choice! Try again.\n");
            continue;
        }

        printf("Enter two numbers: ");
        scanf("%lf %lf", &num1, &num2);

        switch (choice) {
            case 1:
                result = num1 + num2;
                printf("Result: %.2lf\n", result);
                break;

            case 2:
                result = num1 - num2;
                printf("Result: %.2lf\n", result);
                break;

            case 3:
                result = num1 * num2;
                printf("Result: %.2lf\n", result);
                break;

            case
