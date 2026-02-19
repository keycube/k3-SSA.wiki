# Passwords samples

In this document, you will find [samples of passwords](#samples) that will be provided to testers.  
<br>  

# Memo

- ISO/IEC 27001:2022 (international)
    - Alphanumeric characters
    - Special characters
    - One uppercase letter
    - One lowercase letter
    - One special character
    - Should not be founded on information that can be guessed (names or birth dates)
    - Should not comprise of words or sequences of words that are common
    - Should have a minimum length requirement

- NIST SP800-63B-4 (USA)
    - Printable ASCII and Unicode characters
    - If no MFA, minimum length of 15 characters
    - If MFA, minimum length of 8 characters
    - Maximum length of 64 characters
    - No dictionary words
    - No passwords obtained from previous breach corpuses
    - No security questions

- ANSSI-PG-078 08/10/2021 (France/Europe)
    - Password length (given we use a 90 characters set: lowercase, uppercase, numbers, special characters)
        - 9 < X < 11 : weak to medium
        - 12 < X < 14 : medium to strong
        - 15 > : strong to very strong
    - One uppercase letter
    - One lowercase letter
    - One special character
    - No well-known character combination (e.g. 12345, qwerty...)
    - No date, first/last name, city...  
<br>  

# Samples

## ISO/IEC 27001:2022

`Dtlcgn7@` (8 chars, maj, min, number, special char, in a predictable order)  
`C7JrPfks$e1zyV3H6OKmp#xm` (24 chars, majs, mins, numbers, special chars, entirely random)  
`LR?qG$soR9U8` (12 chars, majs, mins, numbers, special chars, entirely random)  

## NIST SP800-63B-4

`9150` (4 digits number, PIN auth)  
`Wfleaoxpcmdk7!#` (15 chars, maj, min, number, special chars, predictable order)  
`qEnwXhSzsgMuUVvRtkZdVWTnhXTqCEbX` (32 chars, majs, mins, only ASCII/Unicode characters)

## ANSSI-PG-078 08/10/2021

`5qGaR84O$W` (10 chars, majs, mins, number, special char, entirely random)  
`U@0KP4?iHaFO@V` (14 chars, majs, mins, numbers, special chars)  
`Exactly1!2Fast!Engineer3!4Breathing!Human5` (42 chars, majs, mins, numbers, special chars, passphrase)  
<br>  

# Sources

Random passwords have been generated with [Dashlane's password generator](https://www.dashlane.com/fr/features/password-generator).  
The passphrase have been generated with [Keeper's passphrase generator](https://www.keepersecurity.com/fr_FR/features/passphrase-generator/).  
Generated strings may have been altered in order to create a thorough dataset.