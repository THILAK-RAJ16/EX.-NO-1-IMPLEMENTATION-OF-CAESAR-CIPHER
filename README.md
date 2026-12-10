# EX. NO: 1(A) – IMPLEMENTATION OF CAESAR CIPHER

**Date:** 23-10-2026

## AIM

To implement the simple substitution technique named Caesar cipher using C language.

## ALGORITHM

1. Read the plain text from the user.
2. Read the key value from the user.
3. If the key is positive then encrypt the text by adding the key with each character in the plain text.
4. Else subtract the key from the plain text.
5. Display the cipher text obtained above.

## PROGRAM

```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>

void main()
{
    char plain[100],cipher[100];
    int key,i,length;
    int result;
    printf("Enter the plain text:");
    scanf("%s", plain);
    printf("\n Enter the key value:");
    scanf("%d", &key);
    printf("\n \n \t PLAIN TEXt: %s", plain);
    printf("\n \n \t ENCRYPTED TEXT:");
    for(i=0, length = strlen(plain); i<length; i++)
    {
        cipher[i]=plain[i] + key;
        if (isupper(plain[i]) && (cipher[i] > 'Z'))
        cipher[i] = cipher[i] - 26;
        if (islower(plain[i]) && (cipher[i] > 'z'))
        cipher[i] = cipher[i] - 26;
        printf("%c", cipher[i]);
    }
    printf("\n \n \t AFTER DECRYPTION : ");
    for(i=0;i<length;i++)
    {
        plain[i]=cipher[i]-key;
        if(isupper(cipher[i])&&(plain[i]<'A'))
        plain[i]=plain[i]+26;
        if(islower(cipher[i])&&(plain[i]<'a'))
        plain[i]=plain[i]+26;
        printf("%c",plain[i]);
    }
}
```

## OUTPUT

**Input**
```text
Enter the plain text: THILAKRAJPRASATH
Enter the key value: 5
```

**Output**
```text
PLAIN TEXt: THILAKRAJPRASATH
ENCRYPTED TEXT: YMNQFPWOUWFXFYM
AFTER DECRYPTION : THILAKRAJPRASATH
```

## RESULT

Thus the implementation of ceasar cipher had been executed successfully.
