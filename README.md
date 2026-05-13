#include<stdio.h>

int main()
{
    int i, s=0;

    for(i=1; i<1099; i=i+1)
    {
        s = s + i;
    }

    printf("The sum is: %d", s);

    return 0;
}
