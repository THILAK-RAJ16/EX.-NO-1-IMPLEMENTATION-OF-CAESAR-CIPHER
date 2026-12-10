# Experiment 1(A): Implementation of Caesar Cipher

**Date:** 23-10-2026

## Aim

To implement the simple substitution technique named Caesar cipher using C language.

## Algorithm

1. Read the plaintext from the user.
2. Read the key value from the user.
3. If the key is positive, encrypt the text by adding the key to each character in the plaintext.
4. Otherwise, subtract the key from the plaintext.
5. Display the resulting ciphertext.

## Program

```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>

void main()
{
    char plain[100], cipher[100];
    int key, i, length;
    int result;

    printf("Enter the plain text:");
    scanf("%s", plain);

    printf("\n Enter the key value:");
    scanf("%d", &key);

    printf("\n \n \t PLAIN TEXt: %s", plain);
    printf("\n \n \t ENCRYPTED TEXT:");

    for (i = 0, length = strlen(plain); i < length; i++)
    {
        cipher[i] = plain[i] + key;

        if (isupper(plain[i]) && (cipher[i] > 'Z'))
            cipher[i] = cipher[i] - 26;

        if (islower(plain[i]) && (cipher[i] > 'z'))
            cipher[i] = cipher[i] - 26;

        printf("%c", cipher[i]);
    }

    printf("\n \n \t AFTER DECRYPTION : ");

    for (i = 0; i < length; i++)
    {
        plain[i] = cipher[i] - key;

        if (isupper(cipher[i]) && (plain[i] < 'A'))
            plain[i] = plain[i] + 26;

        if (islower(cipher[i]) && (plain[i] < 'a'))
            plain[i] = plain[i] + 26;

        printf("%c", plain[i]);
    }
}
```

## Sample Output

![Caesar Cipher sample output](images/output.svg)

*Illustrative sample run for reference. The source PDF did not contain an output screenshot.*

## Result

Thus, the implementation of Caesar cipher was executed successfully.
