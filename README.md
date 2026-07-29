#include <stdio.h>

int main() {
    int choice;
    int light = 0, fan = 0, ac = 0;

    printf("====================================\n");
    printf("       HOME AUTOMATION SYSTEM\n");
    printf("====================================\n");

    while (1) {
        printf("\n1. Turn ON Light\n");
        printf("2. Turn OFF Light\n");
        printf("3. Turn ON Fan\n");
        printf("4. Turn OFF Fan\n");
        printf("5. Turn ON AC\n");
        printf("6. Turn OFF AC\n");
        printf("7. Show Device Status\n");
        printf("8. Exit\n");

        printf("\nEnter your choice: ");
        scanf("%d", &choice);

        switch (choice) {

            case 1:
                light = 1;
                printf("Light: ON\n");
                break;

            case 2:
                light = 0;
                printf("Light: OFF\n");
                break;

            case 3:
                fan = 1;
                printf("Fan: ON\n");
                break;

            case 4:
                fan = 0;
                printf("Fan: OFF\n");
                break;

            case 5:
                ac = 1;
                printf("AC: ON\n");
                break;

            case 6:
                ac = 0;
                printf("AC: OFF\n");
                break;

            case 7:
                printf("\n------ DEVICE STATUS ------\n");
                printf("Light : %s\n", light ? "ON" : "OFF");
                printf("Fan   : %s\n", fan ? "ON" : "OFF");
                printf("AC    : %s\n", ac ? "ON" : "OFF");
                break;

            case 8:
                printf("\nExiting Home Automation System...\n");
                return 0;

            default:
                printf("Invalid choice! Please try again.\n");
        }
    }

    return 0;
}
