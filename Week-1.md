## Program to check given number as positive negative zero


#include <stdio.h> 
int main() 

{ 

	int A; 

	printf("Enter the number A: "); 
	scanf("%d", &A); 

	if (A > 0) 
		printf("%d is positive.", A); 
	else if (A < 0) 
		printf("%d is negative.", A); 
	else if (A == 0) 
		printf("%d is zero.", A); 

	return 0; 
} 

## C program to check given 3 digit number is armstrong number or not using Sum 
#include <stdio.h>



int main()
{


	int n = 153;
	int temp = n;
	int p = 0;

	while (n > 0) {
		int rem = n % 10;
		p = (p) + (rem * rem * rem);
		n = n / 10;
	}

	
	if (temp == p) {
		printf("Yes. It is Armstrong No.");
	}
	else {
		printf("No. It is not an Armstrong No.");
	}
	return 0;
}

## C program to check if a given year is leap year or not 


#include <stdbool.h> 
#include <stdio.h> 

bool checkYear(int year) 
{ 
	
	if (year % 400 == 0 && year % 4 == 0) 
		return true; 

	
	else
		return false; 

} 
int main() 
{ 
	int year = 2000; 

	if (checkYear(year)) { 
		printf("Leap Year"); 
	} 
	else { 
		printf("Not a Leap Year"); 
	} 
	return 0; 
}
## C program to find factorial of given number
#include <stdio.h>


unsigned int factorial(unsigned int n)
{
	int result = 1, i;

	// loop from 2 to n to get the factorial
	for (i = 2; i <= n; i++) {
		result *= i;
	}

	return result;
}

int main()
{

	int num;
        scanf("%d",&num);
	printf("Factorial of %d is %d", num, factorial(num));
	return 0;

}
## C Program to check for prime number
#include <stdio.h> 

void checkPrime(int N) 
{ 


	int flag = 1; 
	for (int i = 2; i <= N / 2; i++) { 

		// if N is perfectly divisible by i 
		// flag is set to 0 i.e false 
		if (N % i == 0) { 
			flag = 0; 
			break; 
		} 
	} 

	if (flag) { 
		printf("The number %d is a Prime Number\n", N); 
	} 
	else { 
		printf("The number %d is not a Prime Number\n", N); 
	} 

	return; 
} 


int main() 
{ 

	int N = 546; 

	checkPrime(N); 
	return 0;


}
## C program to check if a character is a vowel or consonant
#include <stdio.h>

int main()
{

	char ch = 'A';

	if (ch == 'a' || ch == 'A' || ch == 'e' || ch == 'E'
		|| ch == 'i' || ch == 'I' || ch == 'o' || ch == 'O'
		|| ch == 'u' || ch == 'U') {

		printf("The character %c is a vowel.\n", ch);
	}
	else {
		printf("The character %c is a consonant.\n", ch);
	}

	return 0;

}

##  program to print 2D array 
#include <stdio.h>
const int M = 3;
const int N = 3;

void disp(int arr[3][3])
{

	int i, j;
	for (i = 0; i < M; i++)
	for (j = 0; j < N; j++)
		printf("%d ", arr[i][j]);

}

int main()
{

	int arr[3][3] = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
	disp(arr);
	return 0;

}

## C program to add two matrix 
#include <stdio.h> 
#define N 4 

// This function adds A[][] and B[][], 
// and stores the result in C[][] 
void add(int A[][N], int B[][N], int C[][N]) 
{
 
	int i, j; 
	for (i = 0; i < N; i++) 
		for (j = 0; j < N; j++) 
			C[i][j] = A[i][j] + B[i][j]; 

} 

 
void printmatrix(int D[][N]) 
{
 
	int i, j; 
	for (i = 0; i < N; i++) { 
		for (j = 0; j < N; j++) 
			printf("%d ", D[i][j]); 
		printf("\n"); 
	}
 
} 

 
int main() 
{ 

	int A[N][N] = { { 1, 1, 1, 1 }, 
					{ 2, 2, 2, 2 }, 
					{ 3, 3, 3, 3 }, 
					{ 4, 4, 4, 4 } }; 

	int B[N][N] = { { 1, 1, 1, 1 }, 
					{ 2, 2, 2, 2 }, 
					{ 3, 3, 3, 3 }, 
					{ 4, 4, 4, 4 } }; 

	 
	int C[N][N]; 
	int i, j; 

	printf("Matrix A is \n"); 
	printmatrix(A); 

	printf("Matrix B is \n"); 
	printmatrix(B); 

	add(A, B, C); 

	printf("Result matrix is \n"); 
	printmatrix(C); 

	return 0; 
}

## C program to add two numbers 
#include <stdio.h> 

int main() 
{ 

	int A, B, sum = 0; 

	// Ask user to enter the two numbers 
	printf("Enter two numbers A and B : \n"); 

	// Read two numbers from the user || A = 2, B = 3 
	scanf("%d%d", &A, &B); 

	// Calculate the addition of A and B 
	// using '+' operator 
	sum = A + B; 

	// Print the sum 
	printf("Sum of A and B is: %d", sum); 

	return 0; 

}
## Fibonacci Series:
#include<stdio.h>
int main()
 {

    int n, first = 0, second = 1, next, i;
    printf("Enter the number of terms: ");
    scanf("%d", &n);
    printf("Fibonacci Series: ");
    for (i = 0; i < n; i++) {
        printf("%d, ", first);
        next = first + second;
        first = second;
        second = next;
    }
    return 0;

}

## Palindrome Checker:
#include<stdio.h>
#include<string.h>
int main() 
{

    char str[100];
    int i, len, flag = 0;
    printf("Enter a string: ");
    gets(str);
    len = strlen(str);
    for(i = 0; i < len; i++) {
        if(str[i] != str[len - i - 1]) {
            flag = 1;
            break;
        }
    }
    if(flag == 0)
        printf("%s is a palindrome.\n", str);
    else
        printf("%s is not a palindrome.\n", str);
    return 0;

}
## Array Reversal:
#include<stdio.h>
int main() 
{

    int n, arr[100], i;
    printf("Enter number of elements: ");
    scanf("%d", &n);
    printf("Enter %d elements: ", n);
    for(i = 0; i < n; i++)
        scanf("%d", &arr[i]);
    printf("Reversed array: ");
    for(i = n-1; i >= 0; i--)
        printf("%d ", arr[i]);
    return 0;

}
## Matrix Multiplication:
#include<stdio.h>
int main() {


    int m, n, p, q, c, d, k, sum = 0;
    int first[10][10], second[10][10], multiply[10][10];
    printf("Enter the number of rows and columns of first matrix: ");
    scanf("%d%d", &m, &n);
    printf("Enter the elements of first matrix:\n");
    for (c = 0; c < m; c++)
        for (d = 0; d < n; d++)
            scanf("%d", &first[c][d]);
    printf("Enter the number of rows and columns of second matrix: ");
    scanf("%d%d", &p, &q);
    if (n != p)
        printf("The matrices can't be multiplied with each other.\n");
    else {
        printf("Enter the elements of second matrix:\n");
        for (c = 0; c < p; c++)
            for (d = 0; d < q; d++)
                scanf("%d", &second[c][d]);
        for (c = 0; c < m; c++) {
            for (d = 0; d < q; d++) {
                for (k = 0; k < p; k++) {
                    sum = sum + first[c][k]*second[k][d];
                }
                multiply[c][d] = sum;
                sum = 0;
            }
        }
        printf("Product of entered matrices:\n");
        for (c = 0; c < m; c++) {
            for (d = 0; d < q; d++)
                printf("%d ", multiply[c][d]);
            printf("\n");
        }
    }
    return 0;


}
## Bubble Sort:

#include<stdio.h>
void bubbleSort(int arr[], int n) {
    int i, j, temp;
    for (i = 0; i < n-1; i++) {
        for (j = 0; j < n-i-1; j++) {
            if (arr[j] > arr[j+1]) {
                temp = arr[j];
                arr[j] = arr[j+1];
                arr[j+1] = temp;
            }
        }
    }
}
int main() 
{

    int arr[100], n, i;
    printf("Enter number of elements: ");
    scanf("%d", &n);
    printf("Enter %d elements: ", n);
    for (i = 0; i < n; i++)
        scanf("%d", &arr[i]);
    bubbleSort(arr, n);
    printf("Sorted array: ");
    for (i = 0; i < n; i++)
        printf("%d ", arr[i]);
    return 0;

}
## Binary Search:
#include<stdio.h>
int binarySearch(int arr[], int low, int high, int key) {
    if (high >= low) {
        int mid = low + (high - low) / 2;
        if (arr[mid] == key)
            return mid;
        if (arr[mid] > key)
            return binarySearch(arr, low, mid - 1, key);
        return binarySearch(arr, mid + 1, high, key);
    }
    return -1;
}
int main() 
{

    int arr[100], n, key, index;
    printf("Enter number of elements: ");
    scanf("%d", &n);
    printf("Enter %d elements in sorted order: ", n);
    for (int i = 0; i < n; i++)
        scanf("%d", &arr[i]);
    printf("Enter element to search: ");
    scanf("%d", &key);
    index = binarySearch(arr, 0, n - 1, key);
    if (index != -1)
        printf("Element found at index %d\n", index);
    else
        printf("Element not found.\n");
    return 0;

}
## Linear Search:
#include<stdio.h>
int linearSearch(int arr[], int n, int key) {
    for (int i = 0; i < n; i++) {
        if (arr[i] == key)
            return i;
    }
    return -1;
}
int main() 
{

    int arr[100], n, key, index;
    printf("Enter number of elements: ");
    scanf("%d", &n);
    printf("Enter %d elements: ", n);
    for (int i = 0; i < n; i++)
        scanf("%d", &arr[i]);
    printf("Enter element to search: ");
    scanf("%d", &key);
    index = linearSearch(arr, n, key);
    if (index != -1)
        printf("Element found at index %d\n", index);
    else
        printf("Element not found.\n");
    return 0;

}
## Linked List Implementation:
#include<stdio.h>
#include<stdlib.h>
struct Node {
    int data;
    struct Node *next;
};
void insertAtBeginning(struct Node **head, int data) {

    struct Node *newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = data;
    newNode->next = *head;
    *head = newNode;

}
void displayList(struct Node *head) {

    struct Node *temp = head;
    printf("Linked List: ");
    while (temp != NULL) {
        printf("%d -> ", temp->data);
        temp = temp->next;
    }
    printf("NULL\n");

}
int main() {

    struct Node *head = NULL;
    insertAtBeginning(&head, 3);
    insertAtBeginning(&head, 2);
    insertAtBeginning(&head, 1);
    displayList(head);
    return 0;

}
## Stack Implementation:
#include<stdio.h>
#define MAX_SIZE 100
int stack[MAX_SIZE];
int top = -1;
void push(int data) {

    if (top == MAX_SIZE - 1) {
        printf("Stack Overflow\n");
        return;
    }
    stack[++top] = data;

}
int pop() {

    if (top == -1) {
        printf("Stack Underflow\n");
        return -1;
    }
    return stack[top--];

}
int peek() {

    if (top == -1) {
        printf("Stack is empty\n");
        return -1;
    }
    return stack[top];

}
int isEmpty() {

    return top == -1;

}
int isFull() {

    return top == MAX_SIZE - 1;

}
int main() {

    push(1);
    push(2);
    push(3);
    printf("Element popped: %d\n", pop());
    printf("Top element: %d\n", peek());
    return 0;

}
## Queue Implementation:
c
Copy code
#include<stdio.h>
#define MAX_SIZE 100
int queue[MAX_SIZE];
int front = -1, rear = -1;
void enqueue(int data) {

    if (rear == MAX_SIZE - 1) {
        printf("Queue Overflow\n");
        return;
    }
    if (front == -1)
        front = 0;
    queue[++rear] = data;

}
int dequeue() {

    if (front == -1 || front > rear) {
        printf("Queue Underflow\n");
        return -1;
    }
    return queue[front++];

}
int peek() {

    if (front == -1 || front > rear) {
        printf("Queue is empty\n");
        return -1;
    }
    return queue[front];

}
int isEmpty() {

    return front == -1 || front > rear;

}
int isFull() {

    return rear == MAX_SIZE - 1;

}
int main() {

    enqueue(1);
    enqueue(2);
    enqueue(3);
    printf("Element dequeued: %d\n", dequeue());
    printf("Front element: %d\n", peek());
    return 0;

}
## C Program to Swap two Numbers
// C program to swap two variables
#include <stdio.h>

// Driver code
int main()
{

	int x, y;
	printf("Enter Value of x ");
	scanf("%d", &x);
	printf("\nEnter Value of y ");
	scanf("%d", &y);

	// Using a temporary variable to swap the values
	// Store the value of x in a temporary variable
	int temp = x;
	// Assign the value of y to x
	x = y;
	// Assign the value stored in the temporary variable to
	// y
	y = temp;

	printf("\nAfter Swapping: x = %d, y = %d", x, y);
	return 0;

}
## C Program To Find Simple Interest

#include <stdio.h> 


int main() 
{ 

	
	float P = 1, R = 1, T = 1; 

	float SI = (P * T * R) / 100; 

	
	printf("Simple Interest = %f\n", SI); 

	return 0; 

} 

## C Program For Compound Interest

#include <stdio.h> 


#include<math.h> 


int main() 
{ 

// Principal amount 
double principal = 10000; 

// Annual rate of interest 
double rate = 5; 

// Time 
double time = 2; 

// Calculating compound Interest 
double Amount = principal * 
				((pow((1 + rate / 100), 
					time))); 
double CI = Amount - principal; 

printf("Compound Interest is : %lf",CI); 
return 0; 

} 
## C Program To Find Area And Perimeter of Rectangle
// C program to demonstrate the
// area and perimeter of rectangle
#include <stdio.h>

int main()
{

	int l = 10, b = 10;
	printf("Area of rectangle is : %d", l * b);
	printf("\nPerimeter of rectangle is : %d", 2 * (l + b));
	return 0;

}
## C Program to Calculate Sum of Natural Numbers

// C Program to demonstrate 
// Sum of Natural Numbers
// using while loops

#include <stdio.h>
int main()
{

	int i, s = 0;
	int n ;
	i = 1;

	scanf("%d",&n);
	while (i <= n) {
	
		// adding natural numbers 
		// up to given number n
		s += i;
		i++;
	}
	// printing the result
	printf("Sum = %d", s);
	return 0;

}
## String Concatenation:

#include<stdio.h>
#include<string.h>
int main() {

    char str1[100], str2[100];
    printf("Enter the first string: ");
    gets(str1);
    printf("Enter the second string: ");
    gets(str2);
    strcat(str1, str2);
    printf("Concatenated string: %s\n", str1);
    return 0;

}

## String Reversal:
#include<stdio.h>
#include<string.h>
int main() { 

    char str[100];
    printf("Enter a string: ");
    gets(str);
    int length = strlen(str);
    printf("Reversed string: ");
    for (int i = length - 1; i >= 0; i--) {
        printf("%c", str[i]);
    }
    printf("\n");
    return 0; 

}
## Find LCM (Least Common Multiple):

#include<stdio.h>
int lcm(int a, int b) {

    int max = (a > b) ? a : b;
    while (1) {
        if (max % a == 0 && max % b == 0)
            return max;
        max++;
    }

}
int main() { 

    int num1, num2;
    printf("Enter two numbers: ");
    scanf("%d %d", &num1, &num2);
    printf("LCM of %d and %d is %d\n", num1, num2, lcm(num1, num2));
    return 0;

}

## Calculate Area of a Circle:

#include<stdio.h>
#define PI 3.14159
float areaOfCircle(float radius) {

    return PI * radius * radius;

}
int main() {

    float radius;
    printf("Enter radius of the circle: ");
    scanf("%f", &radius);
    printf("Area of the circle: %.2f\n", areaOfCircle(radius));
    return 0;

}
## Program to Print Alphabets From A to Z Using Loop
// C Program to display alphabets using ASCII values
#include <stdio.h>

int main()
{

	int i;
	printf("Alphabets from (A-Z) are:\n");

	// ASCII value of A=65 and Z=90
	for (i = 65; i <= 90; i++) {
		// Integer i with %c will be converted to character
		// before printing.%c will takes its equivalent
		// character value
		printf("%c ", i);
	}

	printf("\nAlphabets from (a-z) are:\n");

	// ASCII value of a=97 and z=122
	for (i = 97; i <= 122; i++) {
		// Integer i with %c will be converted to character
		// before printing.%c will takes its equivalent
		// character value
		printf("%c ", i);
	}

	return 0;

}

## Comparision of two strings

#include <stdio.h>
#include <string.h>

int main() {

    char str1[100], str2[100];

    printf("Enter the first string: ");
    gets(str1);

    printf("Enter the second string: ");
    gets(str2);

    // Using strcmp() function to compare strings
    int result = strcmp(str1, str2);

    if (result == 0)
        printf("The strings are equal.\n");
    else if (result < 0)
        printf("The first string is lexicographically smaller than the second string.\n");
    else
        printf("The first string is lexicographically greater than the second string.\n");

    return 0;

}
