# Explaining a lot of papers

## Towards Baselines for Shoulder Surfing on Mobile Authentication & Baseline Measurements of Shoulder Surfing Analysis and Comparability for Smartphone Unlock Authentication
ability for people to read input on a phone (graphical and PIN):
> https://doi.org/10.1145/3134600.3134609

> https://doi.org/10.1145/3027063.3053221
- **valid: an expert adversary observes the authentication sessions of all participants**
- randomized participants: 12 groups - 10 authentications per group
- authentication type (PIN, patterns with feedback lines, or patterns without feedback lines)
- hand position (index or thumb)
- phone type (red Nexus 5 or black OnePlus One)
- recording settings:
    - phone settings (screen size inducing bigger movements of the fingers)
    - hand positions (holding phone with left hand and typing with right index, or typing using right hand and thumb)
    - angles of recording (camera array)
        - far left - over target’s left shoulder at a height of 6’
        - near left - over target’s left shoulder at a height of 5’
        - top - over target’s head at a height of 6’
        - near right - over target’s right shoulder at a height of 5’
        - far right - over target’s right shoulder at a height of 6’
        - two far cameras and near cameras are placed 2.5’ apart
        - far cameras are placed directly above near ones
        - they are all angled inwards of 45 degrees (directly or almost facing the hands/phone)
    - editing videos (consistent length and hand motion, remove distractions)
- authentication settings
    - localization of the dots on screen affecting or not the readability (see paper above section 3.2.[Pattern Selections]) (could affect pin auth)
    - PIN selection (see rockyou.txt, repeating numbers with 4, 6 and 10 digits)
    - auth applications (HTML/JS app on android chrome browser, simulation of real unlock screen with delay after entering for ex) <br> <br> <br>

## Explanation of paper: Pitfalls of Shoulder Surfing Studies
> https://doi.org/10.14722/usec.2015.23007

- should measure input errors 
- should study how participants interact with the specified scheme as we could uncover side-channels
- should limit randomness and side-channels interactions
- should isolate core defenses ; if we type on a privacy screen and have a scrambled keyboard, we wouldn't know what reinforced our security and to what extent
- no distracting parts in the experiment, training is advised 
- **need to better understand** - Investigators should allow adversaries a number of observations that matches their assumptions about the scenario and the environment where the scheme will be deployed. Investigators should clearly document their assumptions.
- live observations must be preferred
- expert on said device observing the input (difficult in our case, will be ourselves anyways if we do not give people recordings to do so themselves)
- should take observation stategies into account (do we see fingers going multiple times on a specific key, watch a hand and then the other...)

## Explanation of paper: Shoulder surfing: From an experimental study to a comparative framework
> https://doi.org/10.1016/j.ijhcs.2019.04.003

- **aim is to provide a comprehensive set of metrics to allow for an objective examination of shoulder surfing resistance, independently from what type of password it would be**
- they did a large scale SSA experiment between several both graphical and textual auth schemes, and active/passive observers
- live simulations were used as explained by Wiese and Roth, 2015
- in other papers, they only searched whether or not the entire password could be compromised, the proportion of a password guessed correctly, and the number of observations required to guess the entire password (distance between guessed and original passwords are usually based on the Levenshtein distance or the Damerau-Levenshtein)
- experimental procedure (274 valid responses (193 Male, 81 Female)):
    - pilot study on 12 participants determining groups
    - details of the specs of the computer and the resolution of the screen were given
    - for the active group, purpose of the study was given (put themselves in the role of an attacker who wants to compromise the password)
    - for the passive group, only info was to watch carefully what was happening on the computer
    - passwords were the same for all participants per auth method but security level is similar based on cracking speed (10^21 possible combinations)
    - after the observation, they could enter what they have memorized on a computer
    - login time was captured from the moment they opened the login page up until the moment they log in
    - comprises table comparing different papers and different metrics
    - appendices give the specific metrics and details about the experiment