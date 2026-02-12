# Specifications regarding passwords samples

## Introduction

In the event of conducting an experiment meant to highlight the differences between different kinds of keyboards (computer, smartphone, Keycube) and their resilience in regard of the danger of SSAs, we need to define a data set that would be typed by participants. This data set need to include plain text and passwords. However, in order to indicate passwords that would be used in everyday life, we need to conform to several norms and confront them. We will then define the scope of norms that we are going to use, and we will also be using insecure passwords that people often use by laziness.

## Different norms for passwords

For this part, we are going to analyze and define the norms that we are going to use for the password samples. In order to be as exhaustive as possible, we have 4 different norms, from different parts of the world.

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

# Sources

International Organization for Standardization (2022). [ISO/IEC 27001:2022 - Information security, cybersecurity and privacy protection — Information security management systems — Requirements](https://ia601902.us.archive.org/28/items/iso-iec-27001-2022-standard/ISO%20IEC%2027001%202022%20Standard.pdf)

David Temoshok, James Fenton, Yee-Yin Choong, Naomi Lefkovitz, Andrew Regenscheid, Ryan Galluzzo, Justin Richer (July 2025). [NIST SP 800-63B-4 — Digital Identity Guidelines — Authentication and Authenticator Management](https://doi.org/10.6028/NIST.SP.800-63b-4)

Agence Nationale de la Sécurité des Systèmes d'Information, Commission Nationale de l'Informatique et des Libertés (November 2021). [(French) Recommandations relatives à l'authentification multifacteur et aux mots de passe](https://messervices.cyber.gouv.fr/documents-guides/anssi-guide-authentification_multifacteur_et_mots_de_passe.pdf)