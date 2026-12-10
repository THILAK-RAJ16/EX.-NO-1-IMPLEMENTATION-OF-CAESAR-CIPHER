# Experiment 1(A): Implementation of Caesar Cipher

**Date:** 23-10-2026  
**Language:** C

## Aim
To implement the simple substitution technique named Caesar cipher using C language.

## Algorithm
1. Read the plaintext and key from the user.
2. If the key is positive, encrypt each character by adding the key value.
3. Wrap uppercase letters after `Z` and lowercase letters after `z` back into the alphabet.
4. Display the encrypted text.
5. Subtract the key from each encrypted character, correcting alphabet wraparound, to decrypt.
6. Display the decrypted text.

## Program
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

## Sample Output
For plaintext `HELLO` and key `3`:
```text
PLAIN TEXT: HELLO
ENCRYPTED TEXT: KHOOR
AFTER DECRYPTION: HELLO
```

![Caesar Cipher sample output](images/output.svg)

> **Output image note:** The supplied experiment PDF contains an empty OUTPUT section, not a captured terminal screenshot. The image above is an illustrative sample run.

## Result
Thus, the implementation of Caesar cipher was executed successfully.
