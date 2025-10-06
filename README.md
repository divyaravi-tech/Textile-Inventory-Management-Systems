# Textile-Inventory-Management-Systems
This project helps manage textile items in a factory or a shop.
#include <stdio.h>
#include <string.h>

struct Textile {
    int id;
    char name[50];
    int quantity;
    float price;
};

int main() {
    struct Textile items[100];
    int n = 0, choice, i, searchID;
    float totalValue = 0;

    while (1) {
        printf("\n---- TEXTILE INVENTORY MANAGEMENT ----\n");
        printf("1. Add New Product\n");
        printf("2. Display All Products\n");
        printf("3. Search Product by ID\n");
        printf("4. Calculate Total Stock Value\n");
        printf("5. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
        case 1:
            printf("Enter Product ID: ");
            scanf("%d", &items[n].id);
            printf("Enter Product Name: ");
            scanf("%s", items[n].name);
            printf("Enter Quantity: ");
            scanf("%d", &items[n].quantity);
            printf("Enter Price per unit: ");
            scanf("%f", &items[n].price);
            n++;
            printf("Product added successfully!\n");
            break;

        case 2:
            printf("\n--- Product List ---\n");
            for (i = 0; i < n; i++) {
                printf("ID: %d | Name: %s | Qty: %d | Price: %.2f\n",
                       items[i].id, items[i].name, items[i].quantity, items[i].price);
            }
            break;

        case 3:
            printf("Enter Product ID to search: ");
            scanf("%d", &searchID);
            for (i = 0; i < n; i++) {
                if (items[i].id == searchID) {
                    printf("Product Found!\n");
                    printf("ID: %d | Name: %s | Qty: %d | Price: %.2f\n",
                           items[i].id, items[i].name, items[i].quantity, items[i].price);
                    break;
                }
            }
            if (i == n)
                printf("Product not found.\n");
            break;

        case 4:
            totalValue = 0;
            for (i = 0; i < n; i++)
                totalValue += items[i].quantity * items[i].price;
            printf("Total Stock Value = %.2f\n", totalValue);
            break;

        case 5:
            printf("Exiting... Thank you!\n");
            return 0;

        default:
            printf("Invalid choice. Try again.\n");
        }
    }
}
