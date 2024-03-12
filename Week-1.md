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
