#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Employee {
    int id;
    char name[50];
    float salary;
};

void addEmployee() {
    struct Employee emp;
    FILE *fp = fopen("employees.txt", "a");
    if (!fp) {
        printf("Error opening file!\n");
        return;
    }

    printf("Enter ID: ");
    scanf("%d", &emp.id);
    printf("Enter Name: ");
    scanf("%s", emp.name);
    printf("Enter Salary: ");
    scanf("%f", &emp.salary);

    fprintf(fp, "%d %s %.2f\n", emp.id, emp.name, emp.salary);
    fclose(fp);

    printf("✅ Employee added successfully!\n");
}

void viewEmployees() {
    struct Employee emp;
    FILE *fp = fopen("employees.txt", "r");
    if (!fp) {
        printf("No records found!\n");
        return;
    }

    printf("\n--- Employee List ---\n");
    while (fscanf(fp, "%d %s %f", &emp.id, emp.name, &emp.salary) != EOF) {
        printf("ID: %d | Name: %s | Salary: %.2f\n", emp.id, emp.name, emp.salary);
    }
    fclose(fp);
}

void searchEmployee() {
    int searchID;
    struct Employee emp;
    int found = 0;

    FILE *fp = fopen("employees.txt", "r");
    if (!fp) {
        printf("No records found!\n");
        return;
    }

    printf("Enter Employee ID to search: ");
    scanf("%d", &searchID);

    while (fscanf(fp, "%d %s %f", &emp.id, emp.name, &emp.salary) != EOF) {
        if (emp.id == searchID) {
            printf("Employee Found -> ID: %d | Name: %s | Salary: %.2f\n", emp.id, emp.name, emp.salary);
            found = 1;
            break;
        }
    }
    if (!found)
        printf("❌ Employee not found.\n");

    fclose(fp);
}

int main() {
    int choice;
    while (1) {
        printf("\n=== Salary Organizer Menu ===\n");
        printf("1. Add Employee\n2. View Employees\n3. Search Employee\n4. Exit\nChoose: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1: addEmployee(); break;
            case 2: viewEmployees(); break;
            case 3: searchEmployee(); break;
            case 4: exit(0);
            default: printf("Invalid choice!\n");
        }
    }
    return 0;
}
