# Great Lakes Ice Concentration Data Analysis

# Developed as a course project for CPS188 at Toronto Metropolitan University.

CODE:

#include <stdio.h>
#include <string.h>
#include <stdlib.h>

#define MAX 1000 //define max records
#define lake_num 6
#define max_rows 730

// Declare the function new_max. This function is used to reset the maximum ice concentration for a lake.
void new_max(double years[max_rows][6], double days[max_rows][6], double values[max_rows][9], int i, int j, int count[6]);

// Declare the function add_day. This function is used to add the days with the same maximum ice concentration for a lake.
void add_day(double years[max_rows][6], double days[max_rows][6], double values[max_rows][9], int i, int j, int count[6]);

// Declare the function find_day. This function is used to find the date given the day number in the file.
int find_day(double number, char month[10]);

// Declare the function lake_name. It gets the name of the lake based on the number entered as a parameter.
void lake_name(int x, char name[10]);

typedef struct {//write the structure to store data ice
   int year;
   int day;
   int index;//new value to be indexed
   double superior,michigan,huron,erie,ontario,stclair;
} ice;


int compare(const void *a, const void *b) {
    ice *recordA = (ice *)a;//used later for qsort
    ice *recordB = (ice *)b;//passes to pointer

   return recordA->index - recordB->index;//compares index andsort
}


int main()
{
    // Open the file "g2023_2024_ice.dat.txt" to read from it.
    FILE *in;
    in = fopen("g2023_2024_ice.dat.txt", "r");
    
    // Create an array values to hold all of the data in the file arranged in columns.
    double values[max_rows][9];
    
    // Create a string str to get input from the file.
    char str[10000];
    
    // Declare a char* endptr used for conversion from string to double.
    // It stores the pointer to the first non-numerical character.
    char *endptr;
    
    // Declare a double variable number. It stores the double value of the string inputted from the file.
    double number;
    
    // Declare an integer i_23_24 to input numbers into values based on the row.
    int i_23_24 = 0;
 
    // A while loop that runs until the end of the file in is met.
    while (!feof(in)) {
        
        // Read a string of a maximum length of 10000 from the file and store it in str.
        fgets(str, 10000, in);
        
        // A pointer to the space delimiter in str.
        char *token = strtok(str, " ");
        
        // Declare an integer j_23_24 to input numbers into values based on the column.
        int j_23_24 = 0;
        
        // A while loop that runs while there are spaces in str.
        while(token != NULL) {
            
            // If the last character of token is the newline character, and the string is longer than 1, replace \n by \0.
            if (token[strlen(token)-1] == '\n' && strlen(token) != 1) {
                token[strlen(token)-1] = '\0';
            }
            
            // Convert the string token to a double and store it in num.
            number = strtod(token, &endptr);
            
            // If the pointer to endptr is not the ending of the string, then it is not a number.
            if (*endptr != '\0' || endptr == str) {
                break;
            }
            
            // Store number in the ith row and jth column of values.
            values[i_23_24][j_23_24] = number;
            
            // Get the next token.
            token = strtok(NULL, " ");
            
            // Increment j_23_24 by 1.
            j_23_24++;
            
        }
        
        // If token is a number, increment i_23_24 by 1. 
        if (endptr != str && *endptr == '\0') {
            i_23_24++;
        }
        
    }
    
    fclose(in);
    
    /* QUESTION 1 */
    printf("**QUESTION 1**\n\n");
    
    // Create arrays for the sums and averages of each year.
    double sum_2023[7] = {0};
    double sum_2024[7] = {0};
    double avg_2023[7] = {0};
    double avg_2024[7] = {0};
    
    // Create counter variables for the number of days in 2023 and 2024.
    int count_2023 = 0;
    int count_2024 = 0;
    
    // Add the number from values into the appropriate array according to the year and appropriate column according to the lake
    for (int a = 2; a < 9; a++) {
        count_2023 = 0;
        count_2024 = 0;
        
        for (int b = 0; b < i_23_24; b++) {
            if (values[b][0] == (double) 2023) {
                sum_2023[a-2] += values[b][a];
                count_2023++;
                
            } else if (values[b][0] == (double) 2024) {
                sum_2024[a-2] += values[b][a];
                count_2024++;
            }
        }
        
        avg_2023[a-2] = sum_2023[a-2]/count_2023;
        avg_2024[a-2] = sum_2024[a-2]/count_2024;
        
    }
    
    // Print the yearly average ice concentration percentage for 2023 and 2024 in a table format.
    printf("Yearly Average Ice Concentration Percentage for 2023 and 2024: \n");
    printf("------------------------------------------------------------------\n");
    printf("Lake\t\t2023 Average (%%)\t 2024 Average (%%)\t\n");
    printf("------------------------------------------------------------------\n");
    for (int c = 0; c < 7; c++) {
        char name[10];
        lake_name(c, name);
        
        printf("%-10s\t%lf\t\t %lf\t\t\n", name, avg_2023[c], avg_2024[c]);
    }
    printf("\n------------------------------------------------------------------");
    
    
    /* QUESTION 2 */
    printf("\n\n**QUESTION 2**\n\n");

    // Find the highest and lowest ice concentration for 2023
    int max_ice_concen_2023 = 0, min_ice_concen_2023 = 0;
    for (int d = 0; d < lake_num; d++) {
        if (avg_2023[d] > avg_2023[max_ice_concen_2023]) {
            max_ice_concen_2023 = d;
        }
        if (avg_2023[d] < avg_2023[min_ice_concen_2023]) {
            min_ice_concen_2023 = d;
        }
    }

    // Find the highest and lowest ice concentration for 2024
    int max_ice_concen_2024 = 0, min_ice_concen_2024 = 0;
    for (int e = 0; e < lake_num; e++) {
        if (avg_2024[e] > avg_2024[max_ice_concen_2024]) {
            max_ice_concen_2024 = e;
        }
        if (avg_2024[e] < avg_2024[min_ice_concen_2024]) {
            min_ice_concen_2024 = e;
        }
    }
    
    char max_lake_2023[10];
    lake_name(max_ice_concen_2023, max_lake_2023);
    
    char min_lake_2023[10];
    lake_name(min_ice_concen_2023, min_lake_2023);
    
    char max_lake_2024[10];
    lake_name(max_ice_concen_2024, max_lake_2024);
    
    char min_lake_2024[10];
    lake_name(min_ice_concen_2024, min_lake_2024);
    
    // Print which lake has the highest ice concentration percentage and which lake has the lowest ice concentration percentage, based on the average ice concentration
    printf("\n2023:\n");
    printf("Highest Ice Concentration: %s %lf percent\n", max_lake_2023, avg_2023[max_ice_concen_2023]);
    printf("Lowest Ice Concentration: %s %lf percent\n", min_lake_2023, avg_2023[min_ice_concen_2023]);
    
    printf("\n2024:\n");
    printf("Highest Ice Concentration: %s %lf percent\n", max_lake_2024, avg_2024[max_ice_concen_2024]);
    printf("Lowest Ice Concentration: %s %lf percent\n", min_lake_2024, avg_2024[min_ice_concen_2024]);                                                                                                                      

    printf("\n------------------------------------------------------------------");
    
    
    /* QUESTION 3 */
    printf("\n\n**QUESTION 3**\n\n");
    
    // Create arrays maxes, days, and years. They hold the maximum ice concentration of each lake, and the days and years of occurrence respectively.
    double maxes[6] = {0};
    double days[i_23_24][6];
    double years[i_23_24][6];
    
    // Create a counter array to note how many days had the maximum ice concentration for each lake.
    int count[6];
    
    // Set each element of count to 1
    for (int f = 0; f < 6; f++) {
        count[f] = 1;
    }
    
    for (int g = 2; g < 8; g++) {
        for (int h = 0; h < i_23_24; h++) {
            // If the current value is greater than the current max corresponding to the (g-2)th lake in the array maxes, change the maximum and call the function new_max.
            if (values[h][g] > maxes[g-2]) {
                maxes[g-2] = values[h][g];
                new_max(years, days, values, h, g, count);
            // Otherwise, if num is equal to the current max corresponding to the (g-2)th lake in the array maxes, call the function add_day.    
            } else if(values[h][g] == maxes[g-2]) {
                add_day(years, days, values, h, g, count);
            }
        }
    }
    
    
    // Print the headings of the table.
    printf("Lake\t\tMaximum Ice Concentration\t\tDays\t\t");
    printf("\n----------------------------------------------------------------------------");
    
    // For each of the lakes:
    for (int k = 0; k < 6; k++) {
        
        char name[10];
        
        // Call the function lake_name to get the name of the lake based on the c value.
        lake_name(k, name);
        
        // Print the lake name and the maximum concentration.
        printf("\n%-10s\t%lf\t\t\t\t", name, maxes[k]);
        
        // Print each of the days with the maximum ice concentration using the find_day function.
        for (int l = 0; l < count[k]-1; l++) {
            char month[10];
            int day = find_day(days[l][k], month);
            
            printf("%s %d %d\n\t\t\t\t\t\t\t", month, day, (int) years[l][k]);
        }
    }
    
    printf("\n------------------------------------------------------------------");
    
    
    /* QUESTION 4 */
    printf("\n\n**QUESTION 4**\n\n");
    
    // Create a variable max_of_maxes for the maximum of maximum concentrations.
    double max_of_maxes = 0;
    
    // Create a variable arr_counter to keep track of how many lakes have the same maximum concentrations.
    int arr_counter = 0;
    
    // Create an array max_of_maxes_arr
    int max_of_maxes_arr[6];
    
    // For each of the lakes:
    for (int m = 0; m < 6; m++) {
        
        // If the maximum ice concentration of each lake is greater than max_of_maxes.
        if (maxes[m] > max_of_maxes) {
            
            // Make max_of_maxes_arr empty.
            memset(max_of_maxes_arr, 0, sizeof(max_of_maxes_arr));
            
            // Change max_of_maxes to the current maximum ice concentration.
            max_of_maxes = maxes[m];
            
            // Add e to max_of_maxes_arr to indicate the lake.
            max_of_maxes_arr[0] = m;
            
            // Change arr_counter to 1 to indicate that there is only 1 lake in the array.
            arr_counter = 1;
        
        // Otherwise, if the maximum ice concentration is equal to max_of_maxes, add m to max_of_maxes_arr.   
        } else if (maxes[m] == max_of_maxes) {
            max_of_maxes_arr[arr_counter] = m;
            
            // Increment arr_counter to update how many lakes there are in the array.
            arr_counter++;
        }
    }
    
    // Print the maximum ice concentration.
    printf("Maximum Ice Concentration of All Lakes: %lf%%\n\n", max_of_maxes);
    
    printf("Lake\t\t\tDays\t\t");
    printf("\n----------------------------------------\n");
    
    // For each of the lakes in max_of_maxes_arr:
    for (int n = 0; n < arr_counter; n++) {
        
        // Get the lake name by calling the function lake_name.
        char name[10];
        lake_name(max_of_maxes_arr[n], name);
        
        // Print the lake name.
        printf("%s\t\t", name);
        
        // Print all of the days where the nth lake had the maximum concentration.
        for (int o = 0; o < count[max_of_maxes_arr[n]]-1; o++) {
            char month[10];
            int day = find_day(days[o][max_of_maxes_arr[n]], month);
            
            printf("%s %d %d\n\t\t\t", month, day, (int) years[o][max_of_maxes_arr[n]]);
        }
    }
    
    /* QUESTION 5 */
    
    FILE *inputFile = fopen("g2023_2024_ice.dat.txt", "r");//read file
    if (!inputFile) {
        return 1;//exits
    }
    
    ice records [MAX];//array
    int num=0;//counter variable for records
    char line [250];
    int year,day;//variables for storing year and day
    double S, M, H, O, E, SC,TOTAL;//store data variables
    
    while (fgets(line,sizeof(line), inputFile)){//writing to skip the header data in file
        if (line[0]=='2') break;//starts data from actual
    }
     
    while(fscanf(inputFile,"%d %d %lf %lf %lf %lf %lf %lf %lf", &year, &day,&S,&M,&H,&O,&E,&SC,&TOTAL)==9){//read data from 9 to array
        records[num].day = day;//indexing
        records[num].year=year;
        records[num].huron=H;//storing the values
        records[num].erie=E;
        records[num].superior=S;
        records[num].ontario=O;
        records[num].stclair=SC;
        records[num].michigan=M;
        
        records[num].index=(year==2023)? day: day+365;//add from next year since 2023-2024 
        
        num++;//this increments it
    }
    
    fclose(inputFile);//close file
    
    //sort data 
    qsort(records,num,sizeof(ice),compare);//use qsort

    FILE *fS = fopen("LakeSuperior.data", "w");//open the data files for each lake
    FILE *fM = fopen("LakeMichigan.data", "w");
    FILE *fH = fopen("LakeHuron.data", "w");
    FILE *fE = fopen("LakeErie.data", "w");
    FILE *fO = fopen("LakeOntario.data", "w");
    FILE *fSC = fopen("LakeStClair.data", "w");

    if (fS && fM && fH && fE && fO && fSC){
        for(int i = 0;i<num;i++){//for loop iterating through
            fprintf(fS, "%d %.3f\n",records[i].index, records[i].superior);
            fprintf(fM, "%d %.3f\n", records[i].index, records[i].michigan);
            fprintf(fH, "%d %.3f\n", records[i].index, records[i].huron);//write data from index into files
            fprintf(fE, "%d %.3f\n", records[i].index, records[i].erie);//writing sorted into file
            fprintf(fO, "%d %.3f\n", records[i].index, records[i].ontario);
            fprintf(fSC, "%d %.3f\n", records[i].index, records[i].stclair);
        }
        
        fclose(fS);
        fclose(fM);
        fclose(fH);//close files
        fclose(fE);
        fclose(fO);
        fclose(fSC);
    }
    
    printf("\n------------------------------------------------------------------");

    
    /* QUESTION 7 */
    printf("\n\n**QUESTION 7**\n\n");
    
    // Open the file "g2021_2022_ice.dat.txt" to read from it.
    FILE *in_2021_2022;
    in_2021_2022 = fopen("g2021_2022_ice.dat.txt", "r");
    
    // Open the file "g2022_2023_ice.dat.txt" to read from it.
    FILE *in_2022_2023;
    in_2022_2023 = fopen("g2022_2023_ice.dat.txt", "r");
    
    // Create arrays values_21_22 and values_22_23 to hold all of the data in the files arranged in columns.
    double values_21_22[178][9];
    double values_22_23[184][9];
    
    // Create arrays avg_21, avg_22 and avg_23 to store the averages.
    double avg_21[7] = {0};
    double avg_22[7] = {0};
    double avg_23[7] = {0};
    
    int i_21_22 = 0;
    
    // A while loop that runs until the end of the file in_2021_2022 is met.
    while (!feof(in_2021_2022)) {
        
        // Read a string of a maximum length of 10000 from the file and store it in str.
        fgets(str, 10000, in_2021_2022);
        
        // A pointer to the space delimiter in str.
        char *token = strtok(str, " ");
        
        // Declare an integer j_21_22 to input numbers into values_21_22 based on the column.
        int j_21_22 = 0;
        
        // A while loop that runs while there are spaces in str.
        while(token != NULL) {
            
            // If the last character of token is the newline character, and the string is longer than 1, replace \n by \0.
            if (token[strlen(token)-1] == '\n' && strlen(token) != 1) {
                token[strlen(token)-1] = '\0';
            }
            
            // Convert the string token to a double and store it in num.
            number = strtod(token, &endptr);
            
            // If the pointer to endptr is not the ending of the string, then it is not a number.
            if (*endptr != '\0' || endptr == str) {
                break;
            }
            
            // Store num in the ith row and jth column of values_21_22.
            values_21_22[i_21_22][j_21_22] = number;
            
            // Get the next token.
            token = strtok(NULL, " ");
            
            // Increment j_21_22 by 1.
            j_21_22++;
            
        }
        
        // If token is a number, increment i_21_22 by 1. 
        if (endptr != str && *endptr == '\0') {
            i_21_22++;
        }
        
    }
    
    // Close the file.
    fclose(in_2021_2022);
    
    // Set i_22_23 equal to 0.
    int i_22_23 = 0;
    
    // A while loop that runs until the end of the file in_2022_2023 is met.
    while (!feof(in_2022_2023)) {
        
        // Read a string of a maximum length of 10000 from the file and store it in str.
        fgets(str, 10000, in_2022_2023);
        
        // A pointer to the space delimiter in str.
        char *token = strtok(str, " ");
        
        // Declare an integer j_22_23 to input numbers into values_22_23 based on the column.
        int j_22_23 = 0;
        
        // A while loop that runs while there are spaces in str.
        while(token != NULL) {
            
            // If the last character of token is the newline character, and the string is longer than 1, replace \n by \0.
            if (token[strlen(token)-1] == '\n' && strlen(token) != 1) {
                token[strlen(token)-1] = '\0';
            }
            
            // Convert the string token to a double and store it in num.
            number = strtod(token, &endptr);
            
            // If the pointer to endptr is not the ending of the string, then it is not a number.
            if (*endptr != '\0' || endptr == str) {
                break;
            }
            
            // Store num in the ith row and jth column of values.
            values_22_23[i_22_23][j_22_23] = number;
            
            // Get the next token.
            token = strtok(NULL, " ");
            
            // Increment j_22_23 by 1.
            j_22_23++;
            
        }
        
        // If token is a number, increment i_22_23 by 1. 
        if (endptr != str && *endptr == '\0') {
            i_22_23++;
        }
        
    }
    
    // Set variables to get the number of ice concentrations
    int count_21 = 0;
    int count_22 = 0;
    int count_23 = 0;

    // For each of the lakes and the total amount:
    for (int p = 2; p < 9; p++) {
        
        // Set count_21 and count_22 equal to 0.
        count_21 = 0;
        count_22 = 0;
        
        // For each day:
        for (int q = 0; q < i_21_22; q++) {
            
            // If the year is 2021, add the value to the avg_21 index corresponding to the [p-2]th lake.
            // Increment count_21.
            if (values_21_22[q][0] == (double) 2021) {
                avg_21[p-2] += values_21_22[q][p];
                count_21++;
               
            // Otherwise, if the year is 2022, add the value to the avg_22 index corresponding to the [p-2]th lake.
            // Increment count_22.    
            } else if (values_21_22[q][0] == (double) 2022) {
                avg_22[p-2] += values_21_22[q][p];
                count_22++;
                
            }
        }
        
        // Divide avg_21[p-2] by count_21 to get the average.
        avg_21[p-2] /= count_21;
    }
    
    int reset_count_22 = count_22;
    
    // For each of the lakes and the total amount:
    for (int r = 2; r < 9; r++) {
        
        // Set count_22 to reset_count_22, which is the number of days in 2022 from the file in_2021_2022.
        // Set count_23 to 0.
        count_22 = reset_count_22;
        count_23 = 0;
        
        // If the year is 2022, add the value to the avg_22 index corresponding to the [r-2]th lake.
        // Increment count_22.
        for (int s = 0; s < 184; s++) {
            if (values_22_23[s][0] == (double) 2022) {
                avg_22[r-2] += values_22_23[s][r];
                count_22++;
            
            // Otherwise, if the year is 2023, add the value to the avg_23 index corresponding to the [r-2]th lake.
            // Increment count_23.    
            } else if (values_22_23[s][0] == (double) 2023) {
                avg_23[r-2] += values_22_23[s][r];
                count_23++;
                
            }
        }
        
        avg_23[r-2] += sum_2023[r-2];
        
        // Divide avg_22[r-2] by count_22 to get the average.
        // Divide avg_23[r-2] by count_23 to get the average.
        avg_22[r-2] /= count_22;
        avg_23[r-2] /= count_23;
    }
    
    // Print the headings of the table.
    printf("Lake\t\t2021 Average\t\t2022 Average\t\t2023 Average");
    printf("\n----------------------------------------------------------------------------");
    
    // For each lake, including the total, print the name of the lake and the average for the 3 years.
    for (int t = 0; t < 7; t++) {
        char name[10];
        lake_name(t, name);
        
        printf("\n%-10s\t%5lf\t\t%-13lf\t\t%-10lf\t\t", name, avg_21[t], avg_22[t], avg_23[t]);
    }
    
    printf("\n------------------------------------------------------------------");
    
    /* QUESTION 8 */

    // Open a data file called data_8.txt to write to it.
    FILE *data_8 = fopen("data_8.txt", "w");
    
    // Get the maximum number of days between each of the files by comparing the i values.
    int maximum_number_days = 0;
    
    if (i_21_22 > maximum_number_days) {
        maximum_number_days = i_21_22;
    }
    
    if (i_22_23 > maximum_number_days) {
        maximum_number_days = i_22_23;
    }
    
    if (i_23_24 > maximum_number_days) {
        maximum_number_days = i_23_24;
    }
    
    // Write the values from the arrays into the file.
    // Index the days from the first years (2021 in the file 2021-2022, 2022 in the file 2022-2023, 2023 in the file 2023-2024) so that they are negative by subtracting 365 from the day number.
    // The data is in order of 2021-2022, 2022-2023, and 2023-2024 from left to right in data_8.txt.
    for (int w = 0; w < maximum_number_days; w++) {
        if (w < i_21_22) {
            if (values_21_22[w][0] == (double) 2021) {
                fprintf(data_8, "%d\t%-5.2lf\t%-5.2lf\t%-5.2lf\t%-5.2lf\t%-5.2lf\t%-5.2lf", (int) values_21_22[w][1] - 365, values_21_22[w][2], values_21_22[w][3], values_21_22[w][4], values_21_22[w][5], values_21_22[w][6], values_21_22[w][7]);
                
            } else {
                fprintf(data_8, "%d\t%-5.2lf\t%-5.2lf\t%-5.2lf\t%-5.2lf\t%-5.2lf\t%-5.2lf", (int) values_21_22[w][1], values_21_22[w][2], values_21_22[w][3], values_21_22[w][4], values_21_22[w][5], values_21_22[w][6], values_21_22[w][7]);
            }
            
        }
        
        if (w < i_22_23) {
            
            if (w >= i_21_22) {
                fprintf(data_8, "\t\t\t\t\t\t\t\t\t\t\t\t");
            }
            
            if (values_22_23[w][0] == (double) 2022) {
                fprintf(data_8, "\t\t\t\t\t%d\t%-5.2lf\t%-5.2lf\t%-5.2lf\t%-5.2lf\t%-5.2lf\t%-5.2lf", (int) values_22_23[w][1] - 365, values_22_23[w][2], values_22_23[w][3], values_22_23[w][4], values_22_23[w][5], values_22_23[w][6], values_22_23[w][7]);
                
            } else {
                fprintf(data_8, "\t\t\t\t\t%d\t%-5.2lf\t%-5.2lf\t%-5.2lf\t%-5.2lf\t%-5.2lf\t%-5.2lf", (int) values_22_23[w][1], values_22_23[w][2], values_22_23[w][3], values_22_23[w][4], values_22_23[w][5], values_22_23[w][6], values_22_23[w][7]);
            }
        }
        
        if (w < i_23_24) {
            
            if (w >= i_21_22 && w >= i_22_23) {
                fprintf(data_8, "\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t");
            }
            
            if (values[w][0] == (double) 2023) {
                fprintf(data_8, "\t\t\t\t\t%d\t%-5.2lf\t%-5.2lf\t%-5.2lf\t%-5.2lf\t%-5.2lf\t%-5.2lf", (int) values[w][1] - 365, values[w][2], values[w][3], values[w][4], values[w][5], values[w][6], values[w][7]);
                
            } else {
                fprintf(data_8, "\t\t\t\t\t%d\t%-5.2lf\t%-5.2lf\t%-5.2lf\t%-5.2lf\t%-5.2lf\t%-5.2lf", (int) values[w][1], values[w][2], values[w][3], values[w][4], values[w][5], values[w][6], values[w][7]);
            }
        }
        
        fprintf(data_8, "\n");
    }
    
    // Close the file data_8.
    fclose(data_8);
    
    
    return 0;
}

// The function new_max is used to reset the maximum ice concentration in the maxes array.
// It takes in the arrays years, days, values as parameters along with row variable i, column variable j, and the array count.
void new_max(double years[max_rows][6], double days[max_rows][6], double values[max_rows][9], int i, int j, int count[6]) {
    
    // For every day and its year with the old maximum for the lake, set it to 0.
    for (int b = 0; b < count[j-2]; b++) {
        days[b][j-2] = 0;
        years[b][j-2] = 0;
    }
    
    // Set the day and year for the new maximum.
    days[0][j-2] = values[i][1];
    years[0][j-2] = values[i][0];
    
    // Set the counter for the (j-2)th lake to 2.
    count[j-2] = 2;
}

// The function add_day is used to add the day that also has the maximum ice concentration in the maxes array.
// It takes in the arrays years, days, values as parameters along with row variable i, column variable j, and the array count.
void add_day(double years[max_rows][6], double days[max_rows][6], double values[max_rows][9], int i, int j, int count[6]) {
    
    // Add the day and year to the count[j-2]-1th row of days and years.
    days[count[j-2]-1][j-2] = values[i][1];
    years[count[j-2]-1][j-2] = values[i][0];
    
    
    // Increment count[j-2].
    count[j-2]++;
}

// The function find_day is used to find the date based on the number of the day in the file.
// It takes in the number, and string month.
int find_day(double number, char month[10]) {
    
    // Set a variable day to store the day of the month.
    int day;

    // Based on the range that the number is in, the month is updated.
    // The day is equal to number - the amount of days in the previous month.
    if (number >= 1 && number <= 31) {
        strcpy(month, "January");
        day = number;
        
    } else if (number >= 32 && number <= 59) {
        strcpy(month, "February");
        day = number - 31;
        
    } else if (number >= 60 && number <= 90) {
        strcpy(month, "March");
        day = number - (31+28);
        
    } else if (number >= 91 && number <= 120) {
        strcpy(month, "April");
        day = number - (31+28+30);
        
    } else if (number >= 121 && number <= 151) {
        strcpy(month, "May");
        day = number - (31+28+30+31);
        
    } else if (number >= 152 && number <= 181) {
        strcpy(month, "June");
        day = number - (31+28+30+31+30);
        
    } else if (number >= 182 && number <= 212) {
        strcpy(month, "July");
        day = number - (31+28+30+31+30+31);
        
    } else if (number >= 213 && number <= 243) {
        strcpy(month, "August");
        day = number - (31+28+30+31+30+31+31);
        
    } else if (number >= 244 && number <= 273) {
        strcpy(month, "September");
        day = number - (31+28+30+31+30+31+31+30);
        
    } else if (number >= 274 && number <= 304) {
        strcpy(month, "October");
        day = number - (31+28+30+31+30+31+31+30+31);
        
    } else if (number >= 305 && number <= 334) {
        strcpy(month, "November");
        day = number - (31+28+30+31+30+31+31+30+31+30);
        
    } else if (number >= 335 && number <= 365) {
        strcpy(month, "December");
        day = number - (31+28+30+31+30+31+31+30+31+30+31);
    }

    // Return day.
    return day;
}

// The function lake_name is used to get the name of the lake.
// It takes in an integer x and a string name as the parameters.
// x corresponds to the index of the lake in the array maxes.
void lake_name(int x, char name[10]) {
    
    // Based on the value of x, the name of the lake is updated.
    // x = 0 is Superior, x = 1 is Michigan, x = 2 is Huron, x = 3 is Erie, x = 4 is Ontario, x = 5 is St Clair, and x = 6 for the total.
    switch (x) {
        case 0:
            strcpy(name,"Superior");
            break;
        case 1:
            strcpy(name,"Michigan");
            break;
        case 2:
            strcpy(name,"Huron");
            break;
        case 3:
            strcpy(name,"Erie");
            break;
        case 4:
            strcpy(name,"Ontario");
            break;
        case 5:
            strcpy(name,"St. Clair");
            break;
        case 6:
            strcpy(name,"Total");
            break;
    }
}

Text file called g2023_2024_ice.dat.txt

                Great Lakes Average Ice Concentration

------------------------------------------------------------------
                       Ice Concentration (%)
 
Year Day    Sup.   Mich.   Huron    Erie    Ont.  St.Clr  GL Total
------------------------------------------------------------------

2023 329    0.06    0.00    0.03    0.00    0.00    0.00    0.03
2023 330    0.19    0.00    0.03    0.00    0.00    0.00    0.07
2023 331    0.11    0.00    0.02    0.00    0.00    0.00    0.05
2023 332    0.31    0.00    0.02    0.00    0.00    0.00    0.12
2023 333    0.41    0.19    0.03    0.00    0.00    0.07    0.20
2023 334    0.39    0.19    0.48    0.01    0.01    0.07    0.30
2023 335    0.70    0.19    0.29    0.01    0.01    0.31    0.37
2023 336    0.70    0.11    0.29    0.00    0.00    0.17    0.35
2023 337    0.69    0.17    0.29    0.00    0.00    0.07    0.36
2023 338    0.80    0.16    0.22    0.00    0.00    0.00    0.38
2023 339    0.55    0.13    0.31    0.00    0.00    0.00    0.30
2023 340    0.52    0.09    0.31    0.00    0.00    0.00    0.29
2023 341    0.48    0.04    0.30    0.00    0.00    0.00    0.26
2023 342    0.44    0.04    0.20    0.00    0.00    0.00    0.22
2023 343    0.37    0.02    0.09    0.00    0.00    0.00    0.16
2023 344    0.35    0.01    0.04    0.00    0.00    0.00    0.14
2023 345    0.35    0.01    0.04    0.00    0.00    0.00    0.14
2023 346    0.34    0.01    0.01    0.00    0.00    0.00    0.13
2023 347    0.35    0.01    0.01    0.00    0.00    0.00    0.13
2023 348    0.82    0.09    0.06    0.00    0.00    0.00    0.33
2023 349    0.64    0.07    0.06    0.00    0.00    0.00    0.26
2023 350    0.50    0.06    0.00    0.00    0.00    0.00    0.20
2023 351    0.50    0.08    0.00    0.00    0.00    0.00    0.20
2023 352    0.49    0.12    0.01    0.00    0.00    0.00    0.21
2023 353    0.79    0.30    0.06    0.00    0.00    0.00    0.37
2023 354    0.76    0.39    0.06    0.00    0.00    0.00    0.38
2023 355    0.87    0.37    0.10    0.00    0.00    0.00    0.42
2023 356    1.89    1.07    1.07    0.04    0.55    0.21    1.23
2023 357    0.86    0.15    0.21    0.00    0.28    0.00    0.42
2023 358    0.74    0.09    0.17    0.00    0.25    0.00    0.35
2023 359    0.78    0.03    0.18    0.00    0.25    0.00    0.35
2023 360    0.58    0.01    0.05    0.00    0.04    0.00    0.23
2023 361    0.50    0.01    0.05    0.00    0.04    0.00    0.20
2023 362    0.47    0.00    0.02    0.00    0.00    0.00    0.18
2023 363    0.50    0.00    0.01    0.00    0.00    0.00    0.19
2023 364    0.46    0.00    0.01    0.00    0.00    0.00    0.17
2023 365    0.44    0.00    0.01    0.00    0.00    0.00    0.16
2024 001    0.91    0.05    0.03    0.00    0.00    0.00    0.35
2024 002    0.92    0.04    0.05    0.00    0.00    0.00    0.36
2024 003    0.84    0.01    0.05    0.00    0.00    0.00    0.32
2024 004    0.90    0.26    0.12    0.00    0.13    0.00    0.43
2024 005    1.09    0.21    1.03    0.00    0.13    0.00    0.70
2024 006    1.43    0.81    1.11    0.00    0.35    0.00    1.00
2024 007    1.38    1.10    1.36    0.00    0.85    0.00    1.14
2024 008    1.65    0.76    3.46    0.00    0.91    0.00    1.67
2024 009    1.36    0.53    2.03    0.00    0.91    0.00    1.17
2024 010    1.29    0.39    1.92    0.00    0.70    0.00    1.07
2024 011    1.27    0.71    2.37    0.00    0.49    0.00    1.23
2024 012    1.30    0.57    3.66    0.00    0.54    0.00    1.51
2024 013    1.83    2.32    4.72    0.00    0.54    0.00    2.36
2024 014    1.94    3.15    8.70    0.57    0.95    8.82    3.65
2024 015    3.04    3.95    5.36    5.94    0.93   70.16    4.18
2024 016    4.04    7.74    8.39   12.93    1.91   94.07    6.94
2024 017    4.75    8.33   13.32   16.19    1.72   94.37    8.80
2024 018    5.07   10.01   14.10   16.42    1.85   94.15    9.51
2024 019    6.59   13.62   17.61   22.31    2.88   93.72   12.34
2024 020    5.19   16.55   21.30   27.00    2.74   93.82   13.80
2024 021    6.02   18.28   19.19   26.14    4.79   96.10   14.07
2024 022    7.09   17.39   22.65   35.72    5.30   97.15   16.02
2024 023    5.52   12.50   18.68   26.42    2.44   97.15   12.32
2024 024    5.62   11.09   19.29   24.25    2.57   96.93   11.99
2024 025    4.35   10.84   16.86   21.04    2.01   93.76   10.53
2024 026    3.98   10.08   15.61   18.15    1.25   85.77    9.57
2024 027    4.20   10.19   15.40   23.86    1.40   91.00   10.19
2024 028    3.88    9.80   16.11   18.85    1.44   74.32    9.63
2024 029    3.38    9.61   13.36   11.44    1.36   54.78    7.97
2024 030    2.96    7.94   11.57   10.19    1.53   55.17    6.91
2024 031    2.77    7.51   11.11   10.74    1.45   46.49    6.65
2024 032    2.67    6.41   11.59   10.10    1.43   48.05    6.42
2024 033    3.37    5.93   10.46    8.07    1.43   47.96    6.11
2024 034    5.03    7.37   12.35    6.67    1.40   27.50    7.28
2024 035    4.71    9.41   13.52    5.84    1.98   28.55    7.87
2024 036    3.12    7.87   12.71    4.77    1.41   24.91    6.59
2024 037    2.80    8.15   13.78    3.48    1.41   20.75    6.66
2024 038    2.61    7.62   11.14    3.53    1.34   25.50    5.85
2024 039    2.31    5.37    9.97    3.82    1.39   22.90    4.98
2024 040    1.93    4.51    9.13    2.47    1.35   10.23    4.27
2024 041    1.79    2.60    6.69    0.68    1.19    0.54    2.99
2024 042    1.67    2.62    5.88    0.05    1.07    0.00    2.69
2024 043    2.27    2.68    6.04    0.08    0.84    0.00    2.94
2024 044    2.31    2.88    5.72    0.00    0.84    0.00    2.92
2024 045    2.67    2.72    9.97    0.00    0.84    0.00    4.03
2024 046    2.13    3.02    7.69    0.00    0.58    0.00    3.33
2024 047    2.16    2.98    8.16    0.00    0.91    0.00    3.47
2024 048    2.21    4.49   10.85    0.00    0.91    0.38    4.47
2024 049    2.64    5.33   12.11    0.41    0.91   24.61    5.25
2024 050   11.95   10.88   20.03    3.31    2.32   26.96   12.18
2024 051    4.19   10.09   18.93    0.39    1.20   15.20    8.50
2024 052    3.27    7.40   12.66    0.44    1.14    1.74    6.01
2024 053    3.70    8.81   11.36    0.00    0.72    1.22    6.10
2024 054    2.76    7.73   10.01    0.00    0.62    1.22    5.19
2024 055    3.77    9.71   15.95    0.11    0.59    1.22    7.43
2024 056    2.48    6.03   10.86    0.00    0.57    1.22    4.90
2024 057    2.02    5.11    9.97    0.00    0.45    0.00    4.30
2024 058    1.87    5.36    8.07    0.00    0.37    0.00    3.85
2024 059    1.74    3.61    7.84    0.00    0.36    0.00    3.35
2024 060    3.99    7.74   11.67    0.00    0.36    0.00    6.01
2024 061    5.09    6.56   12.11    0.00    0.36    0.00    6.25
2024 062    3.05    3.79    9.42    0.00    0.07    0.00    4.22
2024 063    2.39    3.01    7.99    0.00    0.04    0.00    3.46
2024 064    2.09    4.98    7.73    0.00    0.04    0.00    3.73
2024 065    1.85    2.83    5.76    0.00    0.04    0.00    2.69
2024 066    1.80    1.74    5.77    0.00    0.00    0.00    2.42
2024 067    1.55    1.82    5.14    0.00    0.00    0.00    2.20
2024 068    1.40    0.57    4.09    0.00    0.00    0.00    1.61
2024 069    1.49    0.44    3.68    0.00    0.00    0.00    1.52
2024 070    1.27    0.11    3.27    0.00    0.00    0.00    1.27
2024 071    1.26    0.11    3.04    0.00    0.00    0.00    1.21
2024 072    1.26    0.10    2.92    0.00    0.00    0.00    1.18
2024 073    1.25    0.09    2.91    0.00    0.00    0.00    1.17
2024 074    1.20    0.07    2.62    0.00    0.00    0.00    1.08
2024 075    1.21    0.04    2.36    0.00    0.00    0.00    1.01
2024 076    1.09    0.01    2.48    0.00    0.00    0.00    0.99
2024 077    0.96    0.00    1.16    0.00    0.00    0.00    0.63
2024 079    0.96    0.00    1.06    0.00    0.00    0.00    0.61
2024 080    0.97    0.00    0.86    0.00    0.00    0.00    0.56
2024 081    1.69    0.00    0.86    0.00    0.00    0.00    0.82
2024 082    2.29    0.07    1.35    0.00    0.00    0.00    1.17
2024 083    1.51    0.00    1.24    0.00    0.00    0.00    0.85
2024 084    2.19    0.00    1.45    0.00    0.00    0.00    1.15
2024 085    1.35    0.00    0.78    0.00    0.00    0.00    0.68
2024 086    1.13    0.00    0.55    0.00    0.00    0.00    0.54
2024 087    1.18    0.00    0.54    0.00    0.00    0.00    0.56
2024 088    1.40    0.00    0.42    0.00    0.00    0.00    0.61
2024 089    1.17    0.00    0.36    0.00    0.00    0.00    0.51
2024 090    1.00    0.00    0.36    0.00    0.00    0.00    0.45
2024 091    0.94    0.00    0.37    0.00    0.00    0.00    0.43
2024 092    0.91    0.00    0.31    0.00    0.00    0.00    0.40
2024 093    0.90    0.00    0.23    0.00    0.00    0.00    0.38
2024 094    0.97    0.00    0.02    0.00    0.00    0.00    0.36
2024 095    0.92    0.00    0.02    0.00    0.00    0.00    0.34
2024 096    0.82    0.00    0.00    0.00    0.00    0.00    0.30
2024 097    0.84    0.00    0.00    0.00    0.00    0.00    0.31
2024 098    0.85    0.00    0.00    0.00    0.00    0.00    0.31
2024 099    0.81    0.00    0.00    0.00    0.00    0.00    0.29
2024 100    0.75    0.00    0.00    0.00    0.00    0.00    0.28
2024 101    0.74    0.00    0.00    0.00    0.00    0.00    0.27
2024 102    0.75    0.00    0.00    0.00    0.00    0.00    0.28
2024 103    0.80    0.00    0.00    0.00    0.00    0.00    0.29
2024 104    0.50    0.00    0.00    0.00    0.00    0.00    0.18
2024 105    0.61    0.00    0.00    0.00    0.00    0.00    0.22
2024 106    0.66    0.00    0.00    0.00    0.00    0.00    0.24
2024 107    0.33    0.00    0.00    0.00    0.00    0.00    0.12
2024 108    0.12    0.00    0.00    0.00    0.00    0.00    0.04
2024 109    0.10    0.00    0.00    0.00    0.00    0.00    0.04
2024 110    0.12    0.00    0.00    0.00    0.00    0.00    0.04
2024 111    0.03    0.00    0.00    0.00    0.00    0.00    0.01
2024 112    0.00    0.00    0.00    0.00    0.00    0.00    0.00
2024 113    0.00    0.00    0.00    0.00    0.00    0.00    0.00
2024 114    0.00    0.00    0.00    0.00    0.00    0.00    0.00
2024 115    0.00    0.00    0.00    0.00    0.00    0.00    0.00
2024 116    0.00    0.00    0.00    0.00    0.00    0.00    0.00

Code:
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

// Declare the function new_max. This function is used to reset the maximum ice concentration for a lake.
void new_max(double maxes[153][6], double values[152][9], int i, int j, int count[6]);

// Declare the function add_day. This function is used to add the days with the same maximum ice concentration for a lake.
void add_day(double maxes[153][6], double values[152][9], int i, int j, int count[6]);

// Declare the function find_day. This function is used to find the date given the day number in the file.
int find_day(double number, char month[10], int* year);

// Declare the function lake_name. It gets the name of the lake based on the number entered as a parameter.
void lake_name(int x, char name[10]);

int main()
{
    // Open the file "g2023_2024_ice.dat.txt" to read from it.
    FILE *in;
    in = fopen("g2023_2024_ice.dat.txt", "r");
    
    /* QUESTION 3 */
    printf("**QUESTION 3**\n\n");
    
    // Create an array values to hold all of the data in the file arranged in columns.
    double values[152][9];
    
    // Create a string str to get input from the file.
    char str[10000];
    
    // Create an array maxes.
    // The first row has the maximum ice concentration for each lake.
    // The remaining 152 rows have the days with the maximum concentration in the next rows.
    double maxes[153][6];
    
    // Create a counter array to note how many days had the maximum ice concentration for each lake.
    int count[6];
    
    // Set the first row of maxes to 0
    // Set each element of count to 1
    for (int a = 0; a < 6; a++) {
        maxes[0][a] = 0;
        count[a] = 1;
    }
    
    // Declare a char* endptr used for conversion from string to double.
    // It stores the pointer to the first non-numerical character.
    char *endptr;
    
    // Declare a double variable num. It stores the double value of the string inputted from the file.
    double num;
    
    // Declare an integer i to input numbers into values based on the row.
    int i = 0;
 
    // A while loop that runs until the end of the file in is met.
    while (!feof(in)) {
        
        // Read a string of a maximum length of 10000 from the file and store it in str.
        fgets(str, 10000, in);
        
        // A pointer to the space delimiter in str.
        char *token = strtok(str, " ");
        
        // Declare an integer j to input numbers into values based on the column.
        int j = 0;
        
        // A while loop that runs while there are spaces in str.
        while(token != NULL) {
            
            // If the last character of token is the newline character, and the string is longer than 1, replace \n by \0.
            if (token[strlen(token)-1] == '\n' && strlen(token) != 1) {
                token[strlen(token)-1] = '\0';
            }
            
            // Convert the string token to a double and store it in num.
            num = strtod(token, &endptr);
            
            // If the pointer to endptr is not the ending of the string, then it is not a number.
            if (*endptr != '\0' || endptr == str) {
                break;
            }
            
            // Store num in the ith row and jth column of values.
            values[i][j] = num;
            
            // If j is greater than 1 and less than 8, these columns correspond to the lakes.
            if (j > 1 && j < 8) {
                
                // If num is greater than the current max corresponding to the (j-2)th lake in the array maxes, change the maximum and call the function new_max.
                if (num > maxes[0][j-2]) {
                    maxes[0][j-2] = num;
                    new_max(maxes, values, i, j, count);
                    
                // Otherwise, if num is equal to the current max corresponding to the (j-2)th lake in the array maxes, call the function add_day.    
                } else if(num == maxes[0][j-2]) {
                    add_day(maxes, values, i, j, count);
                }
                
            }
            
            // Get the next token.
            token = strtok(NULL, " ");
            
            // Increment j by 1.
            j++;
            
        }
        
        // If token is a number, increment i by 1. 
        if (endptr != str && *endptr == '\0') {
            i++;
        }
        
    }
    
    // Close the file.
    fclose(in);
    
    // For each of the lakes:
    for (int c = 0; c < 6; c++) {
        
        char name[10];
        
        // Call the function lake_name to get the name of the lake based on the c value.
        lake_name(c, name);
        
        // Print the lake name.
        printf("Lake %s: \n", name);
        
        // Print the maximum ice concentration.
        printf("Maximum Ice Concentration: %.2lf%%\n", maxes[0][c]);
        printf("Days: ");
        
        // Print each of the days with the maximum ice concentration using the find_day function.
        for (int d = 1; d < count[c]; d++) {
            int year;
            char month[10];
            int day = find_day(maxes[d][c], month, &year);
            
            printf("%s %d %d\t", month, day, year);
        }
        
        // Print new lines.
        printf("\n\n");
    }
    
    /* QUESTION 4 */
    printf("\n\n**QUESTION 4**\n\n");
    
    // Create a variable max_of_maxes for the maximum of maximum concentrations.
    double max_of_maxes = 0;
    
    // Create a variable arr_counter to keep track of how many lakes have the same maximum concentrations.
    int arr_counter = 0;
    
    // Create an array max_of_maxes_arr
    int max_of_maxes_arr[6];
    
    // For each of the lakes:
    for (int e = 0; e < 6; e++) {
        
        // If the maximum ice concentration of each lake is greater than max_of_maxes.
        if (maxes[0][e] > max_of_maxes) {
            
            // Make max_of_maxes_arr empty.
            memset(max_of_maxes_arr, 0, sizeof(max_of_maxes_arr));
            
            // Change max_of_maxes to the current maximum ice concentration.
            max_of_maxes = maxes[0][e];
            
            // Add e to max_of_maxes_arr to indicate the lake.
            max_of_maxes_arr[0] = e;
            
            // Change arr_counter to 1 to indicate that there is only 1 lake in the array.
            arr_counter = 1;
        
        // Otherwise, if the maximum ice concentration is equal to max_of_maxes, add e to max_of_maxes_arr.   
        } else if (maxes[0][e] == max_of_maxes) {
            max_of_maxes_arr[arr_counter] = e;
            
            // Increment arr_counter to update how many lakes there are in the array.
            arr_counter++;
        }
    }
    
    // Print the maximum ice concentration.
    printf("Maximum Ice Concentration of All Lakes: %.2lf%%\n", max_of_maxes);
    
    // For each of the lakes in max_of_maxes_arr:
    for (int f = 0; f < arr_counter; f++) {
        
        // Get the lake name by calling the function lake_name and using the index f as the parameter.
        char name[10];
        lake_name(max_of_maxes_arr[f], name);
        
        // Print the lake name.
        printf("Lake %s: ", name);
        
        // Print all of the days where the fth lake had the maximum concentration.
        for (int g = 1; g < count[max_of_maxes_arr[f]]; g++) {
            int year;
            char month[10];
            int day = find_day(maxes[g][max_of_maxes_arr[f]], month, &year);
            
            printf("%s %d %d\t", month, day, year);
        }
    }
    
    return 0;
}

// The function new_max is used to reset the maximum ice concentration in the maxes array.
// It takes in the array maxes, the array values, integer indexes i and j, and the array count as parameters.
void new_max(double maxes[153][6], double values[152][9], int i, int j, int count[6]) {
    
    // For every day with the old maximum for the lake, set it to 0.
    for (int b = 1; b < count[j-2]; b++) {
        maxes[b][j-2] = 0;
    }
    
    // Set the new maximum.
    maxes[1][j-2] = values[i][1];
    
    // Set the counter for the (j-2)th lake to 2.
    count[j-2] = 2;
}

// The function add_day is used to add the day that also has the maximum ice concentration in the maxes array.
// It takes in the array maxes, the array values, integer indexes i and j, and the array count as parameters.
void add_day(double maxes[153][6], double values[152][9], int i, int j, int count[6]) {
    
    // Add the day to the count[j-2]th row of maxes.
    maxes[count[j-2]][j-2] = values[i][1];
    
    // Increment count[j-2].
    count[j-2]++;
}

// The function find_day is used to find the date based on the number of the day in the file.
// It takes in the number, string month, and pointer year as parameters.
int find_day(double number, char month[10], int* year) {
    
    // Set a variable day to store the day of the month.
    int day;

    // If number is less than 329, then the pointer year is 2024. Otherwise, the pointer year is set to 2023.
    if (number < 329) {
        *year = 2024;
        
    } else {
        *year = 2023;
    }

    // Based on the range that the number is in, the month is updated.
    // The day is equal to number - the amount of days in the previous month.
    if (number >= 1 && number <= 31) {
        strcpy(month, "January");
        day = number;
        
    } else if (number >= 32 && number <= 59) {
        strcpy(month, "February");
        day = number - 31;
        
    } else if (number >= 60 && number <= 90) {
        strcpy(month, "March");
        day = number - (31+28);
        
    } else if (number >= 91 && number <= 120) {
        strcpy(month, "April");
        day = number - (31+28+30);
        
    } else if (number >= 121 && number <= 151) {
        strcpy(month, "May");
        day = number - (31+28+30+31);
        
    } else if (number >= 152 && number <= 181) {
        strcpy(month, "June");
        day = number - (31+28+30+31+30);
        
    } else if (number >= 182 && number <= 212) {
        strcpy(month, "July");
        day = number - (31+28+30+31+30+31);
        
    } else if (number >= 213 && number <= 243) {
        strcpy(month, "August");
        day = number - (31+28+30+31+30+31+31);
        
    } else if (number >= 244 && number <= 273) {
        strcpy(month, "September");
        day = number - (31+28+30+31+30+31+31+30);
        
    } else if (number >= 274 && number <= 304) {
        strcpy(month, "October");
        day = number - (31+28+30+31+30+31+31+30+31);
        
    } else if (number >= 305 && number <= 334) {
        strcpy(month, "November");
        day = number - (31+28+30+31+30+31+31+30+31+30);
        
    } else if (number >= 335 && number <= 365) {
        strcpy(month, "December");
        day = number - (31+28+30+31+30+31+31+30+31+30+31);
    }

    // Return day.
    return day;
}

// The function lake_name is used to get the name of the lake.
// It takes in an integer x and a string name as the parameters.
// x corresponds to the index of the lake in the array maxes.
void lake_name(int x, char name[10]) {
    
    // Based on the value of x, the name of the lake is updated.
    // x = 0 is Superior, x = 1 is Michigan, x = 2 is Huron, x = 3 is Erie, x = 4 is Ontario, and x = 5 is St Clair.
    switch (x) {
        case 0:
            strcpy(name,"Superior");
            break;
        case 1:
            strcpy(name,"Michigan");
            break;
        case 2:
            strcpy(name,"Huron");
            break;
        case 3:
            strcpy(name,"Erie");
            break;
        case 4:
            strcpy(name,"Ontario");
            break;
        case 5:
            strcpy(name,"St. Clair");
            break;
    }
}


















Codes for Questions 1 and 2:
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define lake_num 6
#define max_rows 100
#define year_num 2

int main(void) {
	// Create an array to hold the data for 2023 and 2024
	int years[max_rows];
	double ice_concen[max_rows][lake_num];
	double gl_total[max_rows];
	int row_num = 0;

FILE *file = fopen("g2023_2024_ice.dat.txt", "r");
if (file == NULL) {
	printf("Error opening file.\n");
return 1;
}

// Ensure that the first 3 (title lines) rows are not used
	char t_row[256];
	for (int i = 0; i < 3; i++) {
	    fgets(t_row, sizeof(t_row), file);
	}

// Use strtok
while (fgets(t_row, sizeof(t_row), file)) {
	char *token = strtok(t_row, " ");
	int column = 0;
	
	int year;
	double sup, mich, huron, erie, ont, st_clr, total;

while (token != NULL) {
// Use switch statements
switch (column) {
    case 0: year = atoi(token);
    break;
    case 2: sup = atof(token);
    break;
    case 3: mich = atof(token);
    break;
    case 4: huron = atof(token);
    break;
    case 5: erie = atof(token);
    break;
    case 6: ont = atof(token);
    break;
    case 7: st_clr = atof(token);
    break;
    case 8: total = atof(token);
    break;
}

column++;
token = strtok(NULL, " ");
}

years[row_num] = year;
ice_concen[row_num][0] = sup;
ice_concen[row_num][1] = mich;
ice_concen[row_num][2] = huron;
ice_concen[row_num][3] = erie;
ice_concen[row_num][4] = ont;
ice_concen[row_num][5] = st_clr;
gl_total[row_num] = total;
row_num++;
}

fclose(file);

/* QUESTION 1 */
    printf("**QUESTION 1**\n\n");

// Find the yearly average ice concentration percentage for 2023 and 2024
double sum_2023[7] = {0}, sum_2024[7] = {0};
int count_2023 = 0, count_2024 = 0;

for (int i = 0; i < row_num; i++) {
    if (years[i] == 2023) {
        for (int j = 0; j < lake_num; j++) {
            sum_2023[j] += ice_concen[i][j];
        }
        sum_2023[6] += gl_total[i];
        count_2023++;
    } else if (years[i] == 2024) {
        for (int j = 0; j < lake_num; j++) {
            sum_2024[j] += ice_concen[i][j];
        }
        sum_2024[6] += gl_total[i];
        count_2024++;
    }
}

double avg_2023[7], avg_2024[7];
for (int i = 0; i < 7; i++) {
    avg_2023[i] = sum_2023[i] / count_2023;
    avg_2024[i] = sum_2024[i] / count_2024;
}

// Print the yearly average ice concentration percentage for 2023 and 2024 in a table format.
const char *lakes[] = {"Sup.", "Mich.", "Huron", "Erie", "Ont.", "St. Clr", "GL Total"};
printf("Yearly Average Ice Concentration Percentage for 2023 and 2024: \n");
printf("------------------------------------------------------------------\n");
printf("Lake\t2023 Average (%)\t2024 Average (%)\t\n");
printf("------------------------------------------------------------------\n");
for (int i = 0; i < 7; i++) {
    printf("%-12s\t%-15.2lf\t%-15.2lf\t\n", lakes[i], avg_2023[i], avg_2024[i]);
}
printf("------------------------------------------------------------------\n");

/* QUESTION 2 */
    printf("**QUESTION 2**\n\n");

// Find the highest and lowest ice concentration for 2023
int max_ice_concen_2023 = 0, min_ice_concen_2023 = 0;
for (int i = 0; i < lake_num; i++) {
    if (avg_2023[i] > avg_2023[max_ice_concen_2023]) {
        max_ice_concen_2023 = i;
    }
    if (avg_2023[i] < avg_2023[min_ice_concen_2023]) {
        min_ice_concen_2023 = i;
    }
}

// Find the highest and lowest ice concentration for 2024
int max_ice_concen_2024 = 0, min_ice_concen_2024 = 0;
for (int i = 0; i < lake_num; i++) {
    if (avg_2024[i] > avg_2024[max_ice_concen_2024]) {
        max_ice_concen_2024 = i;
    }
    if (avg_2024[i] < avg_2024[min_ice_concen_2024]) {
        min_ice_concen_2024 = i;
    }
}

// Print which lake has the highest ice concentration percentage and which lake has the lowest ice concentration percentage, based on the average ice concentration
printf("\n2023:\n");
printf("Highest Ice Concentration: %s %.2lf percent\n", lakes[max_ice_concen_2023], avg_2023[max_ice_concen_2023]);
printf("Lowest Ice Concentration: %s %.2lf percent\n", lakes[min_ice_concen_2023], avg_2023[min_ice_concen_2023]);

printf("\n2024:\n");
printf("Highest Ice Concentration: %s %.2lf percent\n", lakes[max_ice_concen_2024], avg_2024[max_ice_concen_2024]);
printf("Lowest Ice Concentration: %s %.2lf percent\n", lakes[min_ice_concen_2024], avg_2024[min_ice_concen_2024]);

return (0);
}


QUESTION 5 AND 6 
#include <stdio.h>
#include <stdlib.h>

#define MAX 1000//define max records

typedef struct {//write the structure to store data ice
   int year;
   int day;
   int index;//new value to be indexed
   double superior,michigan,huron,erie,ontario,stclair;
} ice;


int compare(const void *a, const void *b) {
        ice *recordA = (ice *)a;//used later for qsort
        ice *recordB = (ice *)b;//passes to pointer
    
       return recordA->index - recordB->index;//compares index andsort
    }
    

int main () { //open file 
FILE *inputFile = fopen("g2023_2024_ice.data.txt", "r");//read file
 if (!inputFile) {
     return 1;//exits
 }
 
 ice records [MAX];//array
 int num=0;//counter variable for records
 char line [250];
 int year,day;//variables for storing year and day
 double S, M, H, O, E, SC,TOTAL;//store data variables

 
 while (fgets(line,sizeof(line), inputFile)){//writing to skip the header data in file
  if (line[0]=='2') break;//starts data from actual
 }
 
 while(fscanf(inputFile,"%d %d %lf %lf %lf %lf %lf %lf %lf", &year, &day,&S,&M,&H,&O,&E,&SC,&TOTAL)==9){//read data from 9 to array
records[num].day = day;//indexing
records[num].year=year;
records[num].huron=H;//storing the values
records[num].erie=E;
records[num].superior=S;
records[num].ontario=O;
records[num].stclair=SC;
records[num].michigan=M;

records[num].index=(year==2023)? day: day+365;//add from next year since 2023-2024 

num++;//this increments it
}

fclose(inputFile);//close file

//sort data 
    qsort(records,num,sizeof(ice),compare);//use qsort

    FILE *fS = fopen("LakeSuperior.data", "w");//open the data files for each lake
    FILE *fM = fopen("LakeMichigan.data", "w");
    FILE *fH = fopen("LakeHuron.data", "w");
    FILE *fE = fopen("LakeErie.data", "w");
    FILE *fO = fopen("LakeOntario.data", "w");
    FILE *fSC = fopen("LakeStClair.data", "w");

     if(fS && fM && fH && fE && fO && fSC){
        for(int i = 0;i<num;i++){//for loop iterating through
  
             fprintf(fS, "%d %.3f\n",records[i].index, records[i].superior);
             fprintf(fM, "%d %.3f\n", records[i].index, records[i].michigan);
             fprintf(fH, "%d %.3f\n", records[i].index, records[i].huron);//write data from index into files
             fprintf(fE, "%d %.3f\n", records[i].index, records[i].erie);//writing sorted into file
             fprintf(fO, "%d %.3f\n", records[i].index, records[i].ontario);
             fprintf(fSC, "%d %.3f\n", records[i].index, records[i].stclair);
        }

        fclose(fS);
        fclose(fM);
        fclose(fH);//close files
        fclose(fE);
        fclose(fO);
        fclose(fSC);
    }

    return 0;//exit
}

GNU PLOT (5)
set terminal svg enhanced size 800,600
set title "Superior Ice Concentration (2023-2024)"
set xlabel "Day
set ylabel "Ice Concentration"
set grid

set key outside right top
plot "LakeSuperior.data" using 1:2 with lines linewidth 1 linecolor "red" title "Superior", \
 

Repeated for each lake 

6 Combined Graph
   
set terminal svg enhanced size 800,600
set title "Superior Ice Concentration (2023-2024)"
set xlabel "Day
set ylabel "Ice Concentration"
set grid

set key outside right top
plot "LakeSuperior.data" using 1:2 with lines linewidth 1 linecolor "pink" title "Superior", \
plot  "LakeHuron.data" using 1:2 with line  linewidth 1 linecolor "black" title "Huron", \
plot  "LakeOntario.data" using 1:2 with line  linewidth 1 linecolor "blue" title "Huron", \
plot  "LakeMichigan.data" using 1:2 with line  linewidth 1 linecolor "green" title "Huron", \
plot  "LakeStClair.data" using 1:2 with line  linewidth 1 linecolor "orange" title "Huron", \
plot  "LakeErie.data" using 1:2 with line  linewidth 1 linecolor "red" title "Huron", \
 
 



#include <stdio.h>
#include <string.h>
#include <stdlib.h>

void lake_name(int x, char name[10]);

int main()
{
    /* QUESTION 7 */
    printf("**QUESTION 7**\n\n");
    
    // Open the file "g2021_2022_ice.dat.txt" to read from it.
    FILE *in_2021_2022;
    in_2021_2022 = fopen("g2021_2022_ice.dat.txt", "r");
    
    // Open the file "g2022_2023_ice.dat.txt" to read from it.
    FILE *in_2022_2023;
    in_2022_2023 = fopen("g2022_2023_ice.dat.txt", "r");
    
    // Create arrays values_21_22 and values_22_23 to hold all of the data in the files arranged in columns.
    double values_21_22[178][9];
    double values_22_23[184][9];
    
    // Create a string str to get input from the file.
    char str[10000];
    
    // Create arrays avg_21, avg_22 and avg_23 to store the averages.
    double avg_21[7];
    double avg_22[7];
    double avg_23[7];
    
    // Set each element of the average arrays to 0
    for (int a = 0; a < 7; a++) {
        avg_21[a] = 0;
        avg_22[a] = 0;
        avg_23[a] = 0;
    }
    
    // Declare a char* endptr used for conversion from string to double.
    // It stores the pointer to the first non-numerical character.
    char *endptr;
    
    // Declare a double variable num. It stores the double value of the string inputted from the file.
    double num;
    
    // Declare an integer i to input numbers into values based on the row.
    int i = 0;
 
    // A while loop that runs until the end of the file in_2021_2022 is met.
    while (!feof(in_2021_2022)) {
        
        // Read a string of a maximum length of 10000 from the file and store it in str.
        fgets(str, 10000, in_2021_2022);
        
        // A pointer to the space delimiter in str.
        char *token = strtok(str, " ");
        
        // Declare an integer j to input numbers into values_21_22 based on the column.
        int j = 0;
        
        // A while loop that runs while there are spaces in str.
        while(token != NULL) {
            
            // If the last character of token is the newline character, and the string is longer than 1, replace \n by \0.
            if (token[strlen(token)-1] == '\n' && strlen(token) != 1) {
                token[strlen(token)-1] = '\0';
            }
            
            // Convert the string token to a double and store it in num.
            num = strtod(token, &endptr);
            
            // If the pointer to endptr is not the ending of the string, then it is not a number.
            if (*endptr != '\0' || endptr == str) {
                break;
            }
            
            // Store num in the ith row and jth column of values_21_22.
            values_21_22[i][j] = num;
            
            // Get the next token.
            token = strtok(NULL, " ");
            
            // Increment j by 1.
            j++;
            
        }
        
        // If token is a number, increment i by 1. 
        if (endptr != str && *endptr == '\0') {
            i++;
        }
        
    }
    
    // Close the file.
    fclose(in_2021_2022);
    
    // Set i equal to 0.
    i = 0;
    
    // A while loop that runs until the end of the file in_2022_2023 is met.
    while (!feof(in_2022_2023)) {
        
        // Read a string of a maximum length of 10000 from the file and store it in str.
        fgets(str, 10000, in_2022_2023);
        
        // A pointer to the space delimiter in str.
        char *token = strtok(str, " ");
        
        // Declare an integer j to input numbers into values_22_23 based on the column.
        int j = 0;
        
        // A while loop that runs while there are spaces in str.
        while(token != NULL) {
            
            // If the last character of token is the newline character, and the string is longer than 1, replace \n by \0.
            if (token[strlen(token)-1] == '\n' && strlen(token) != 1) {
                token[strlen(token)-1] = '\0';
            }
            
            // Convert the string token to a double and store it in num.
            num = strtod(token, &endptr);
            
            // If the pointer to endptr is not the ending of the string, then it is not a number.
            if (*endptr != '\0' || endptr == str) {
                break;
            }
            
            // Store num in the ith row and jth column of values.
            values_22_23[i][j] = num;
            
            // Get the next token.
            token = strtok(NULL, " ");
            
            // Increment j by 1.
            j++;
            
        }
        
        // If token is a number, increment i by 1. 
        if (endptr != str && *endptr == '\0') {
            i++;
        }
        
    }
    
    // Set variables to get the number of ice concentrations
    int count_21 = 0;
    int count_22 = 0;
    int count_23 = 0;

    // For each of the lakes and the total amount:
    for (int b = 2; b < 9; b++) {
        
        // Set count_21 and count_22 equal to 0.
        count_21 = 0;
        count_22 = 0;
        
        // For each day:
        for (int c = 0; c < 178; c++) {
            
            // If the year is 2021, add the value to the avg_21 index corresponding to the [b-2]th lake.
            // Increment count_21.
            if (values_21_22[c][0] == (double) 2021) {
                avg_21[b-2] += values_21_22[c][b];
                count_21++;
               
            // Otherwise, if the year is 2022, add the value to the avg_22 index corresponding to the [b-2]th lake.
            // Increment count_22.    
            } else if (values_21_22[c][0] == (double) 2022) {
                avg_22[b-2] += values_21_22[c][b];
                count_22++;
                
            }
        }
        
        // Divide avg_21[b-2] by count_21 to get the average.
        avg_21[b-2] /= count_21;
    }
    
    // For each of the lakes and the total amount:
    for (int d = 2; d < 9; d++) {
        
        // Set count_22 to 142, which is the number of days in 2022 from the file in_2021_2022.
        // Set count_23 to 0.
        count_22 = 142;
        count_23 = 0;
        
        // If the year is 2022, add the value to the avg_22 index corresponding to the [d-2]th lake.
        // Increment count_22.
        for (int e = 0; e < 184; e++) {
            if (values_22_23[e][0] == (double) 2022) {
                avg_22[d-2] += values_22_23[e][d];
                count_22++;
            
            // Otherwise, if the year is 2023, add the value to the avg_23 index corresponding to the [d-2]th lake.
            // Increment count_23.    
            } else if (values_22_23[e][0] == (double) 2023) {
                avg_23[d-2] += values_22_23[e][d];
                count_23++;
                
            }
        }
        
        // Divide avg_22[d-2] by count_22 to get the average.
        // Divide avg_23[d-2] by count_23 to get the average.
        avg_22[d-2] /= count_22;
        avg_23[d-2] /= count_23;
    }
    
    // Print the headings of the table.
    printf("Lake\t\t2021 Average\t\t2022 Average\t\t2023 Average");
    printf("\n----------------------------------------------------------------------------");
    
    // For each lake, including the total, print the name of the lake and the average for the 3 years.
    for (int f = 0; f < 7; f++) {
        char name[10];
        lake_name(f, name);
        
        printf("\n%-10s\t%-5.2lf\t\t%13.2lf\t\t%12.2lf\t\t", name, avg_21[f], avg_22[f], avg_23[f]);
    }
    
    
}

void lake_name(int x, char name[10]) {
    
    // Based on the value of x, the name of the lake is updated.
    // x = 0 is Superior, x = 1 is Michigan, x = 2 is Huron, x = 3 is Erie, x = 4 is Ontario, and x = 5 is St Clair.
    switch (x) {
        case 0:
            strcpy(name,"Superior");
            break;
        case 1:
            strcpy(name,"Michigan");
            break;
        case 2:
            strcpy(name,"Huron");
            break;
        case 3:
            strcpy(name,"Erie");
            break;
        case 4:
            strcpy(name,"Ontario");
            break;
        case 5:
            strcpy(name,"St. Clair");
            break;
        case 6:
            strcpy(name,"Total");
            break;
    }
}

