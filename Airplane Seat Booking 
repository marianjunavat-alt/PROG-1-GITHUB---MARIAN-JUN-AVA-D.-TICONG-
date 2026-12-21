
#include <stdio.h>

int main() {
    char travelClass;
    float baggage, baseFare, allowance;
    float excessFee = 0, totalFare;

    printf("Enter travel class (E-conomy / B-usiness): ");
    scanf(" %c", &travelClass);

    if (travelClass == 'E' || travelClass == 'e') {
        baseFare = 2500.00;
        allowance = 20;
    }
    else if (travelClass == 'B' || travelClass == 'b') {
        baseFare = 6500.00;
        allowance = 40;
    }
    else {
        printf("Invalid travel class!");
        return 0;
    }

    printf("Enter baggage weight (kg): ");
    scanf("%f", &baggage);

    if (baggage > allowance) {
        excessFee = (baggage - allowance) * 150;
    }
    else {
        excessFee = 0;
    }

    totalFare = baseFare + excessFee;

    printf("\n----- BOARDING SUMMARY -----\n");

    if (travelClass == 'E' || travelClass == 'e') {
        printf("Travel Class: Economy\n");
    }
    else {
        printf("Travel Class: Business\n");
    }

    printf("Base Fare: PHP %.2f\n", baseFare);
    printf("Baggage Weight: %.1f kg (Allowance: %.0f kg)\n", baggage, allowance);
    printf("Excess Baggage Fee: PHP %.2f\n", excessFee);
    printf("Total Fare: PHP %.2f\n", totalFare);

    printf("-----------------------------");

    return 0;
}
