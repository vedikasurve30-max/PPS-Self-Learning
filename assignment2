
#include <stdio.h>

/*
   Assignment 2: Writing & Reading Your First File
   (File I/O Basics)

   Changes Made:
   1. Declared variables to store Roll Number and Name.
   2. Used fopen("student.txt", "w") to create
      and open a file in write mode.
   3. Used fprintf() to save Roll Number and Name
      into the text file.
   4. Used fclose() to close the file after writing.
   5. Reopened the same file using read mode ("r").
   6. Used fgets() to read the saved information.
   7. Displayed the file contents on the terminal.
*/

int main() {

    int rollNo;
    char name[50];
    char buffer[100];

    // STEP 1: Write data into the file

    FILE *file = fopen("student.txt", "w");

    if (file == NULL) {
        printf("Error opening file for writing!\n");
        return 1;
    }

    // Get input from the user

    printf("Enter Roll Number: ");
    scanf("%d", &rollNo);

    printf("Enter Name: ");
    scanf("%49s", name);

    // Write data into student.txt

    fprintf(file, "Roll Number: %d\nName: %s\n",
            rollNo, name);

    // Close the file

    fclose(file);

    printf("Data successfully written to student.txt!\n\n");

    // STEP 2: Read data from the file

    file = fopen("student.txt", "r");

    if (file == NULL) {
        printf("Error opening file for reading!\n");
        return 1;
    }

    // Display the saved information

    printf("--- Reading from student.txt ---\n");

    while (fgets(buffer, sizeof(buffer), file) != NULL) {
        printf("%s", buffer);
    }

    // Close the file again

    fclose(file);

    return 0;
}
