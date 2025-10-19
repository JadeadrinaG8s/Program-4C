# Program-4C
C module 4
EX NO-4)C)To convert the string into lowercase
DATE:19/10/25
NAME:JADE ADRINA J
REF NO:25017000
AIM:To convert the string  into lowercase
ALGORITHM:
1)To take a string as input from the user.2)Iterate the string using for loop.3) convert each letter into lowercase using tolower()function.4)print the output using printf() function.
PROGRAM:
```
#include<stdio.h>
#include<string.h>
#include<ctype.h>
int main()
{
    char name[30];
    scanf("%s",name);
    for(int i=0;name[i]!='\0';i++){
    name[i] = tolower(name[i]);
    }
    printf("Lower case String is:%s",name);
}
```
OUTPUT:
<img width="1034" height="259" alt="Screenshot 2025-10-19 231633" src="https://github.com/user-attachments/assets/105e6f01-752f-4cd0-a32d-e3b715cea511" />
RESULT:
Thus,a program To convert the string  into lowercase has been successfully executed.

