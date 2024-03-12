### // Program to check given number as positive negative zero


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

### // C program to check given 3 digit number is armstrong number or not using Sum 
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

### C program to check if a given year is leap year or not 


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
### // C program to find factorial of given number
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
