# Why Cryptosystems fail (1993/1994)
> https://doi.org/10.1145/168588.168615 (1993)

> https://doi.org/10.1145/188280.188291 (1994)
- mostly pin related
- gives examples of SSAs and the importance of protecting against them
- above all, says that we should give more importance to method of enrey, rather than encryption protocol

# Shoulder surfing: From an experimental study to a comparative framework
> https://doi.org/10.1016/j.ijhcs.2019.04.003

- **really in-depth, should look more into it**
- same authors as the literature review
- gives multiple metrics to the resistance to SSAs, not only a score or a classification

# Pitfalls of Shoulder Surfing Studies
> http://dx.doi.org/10.14722/usec.2015.23007

- **the most cited paper out there, Wiese and Roth are pioneers in modern SSAs analysis**
- comparison on how experiments on multiple papers are carried out

# Two-Factor Authentication Scheme for Mobile Money: A Review of Threat Models and Countermeasures
> https://doi.org/10.3390/fi12100160

- pin-sim auth combos are really vulnerable to SSAs (mobile money application)

# Improving passwords: influence of emotions on security behaviour
> https://doi.org/10.1108/IMCS-09-2013-0068

- emotion can change the strength of a newly created password. when negative emotion, passwords are less secure.
- interesting comparisons between passwords and passphrases

# Graphical Passwords: Learning from the First Twelve Years
> https://doi.org/10.1145/2333112.2333114

- graphical passwords are not much better than textual ones in regards to pure security (e.g. bruteforce), but are more prone to being SSAed

# Towards Baselines for Shoulder Surfing on Mobile Authentication
> https://doi.org/10.1145/3134600.3134609

- **condensed in thing.md**
- provides participants recordings and they then try to decipher passwords in PIN or classical graphical format (9-points square)
- gives a lot of details about their procedure
- specifies the limitations of their experiments

# A Comparison of Perceived and Real Shoulder-surfing Risks between Alphanumeric and Graphical Passwords
> https://doi.org/10.1145/1143120.1143128

- compares graphical passwords with textual ones
- gives tables about the dictionary and non-dictionary passwords and the ease hackers can capture them using SSAs

# Password entry usability and shoulder surfing susceptibility on different smartphone platforms
> https://doi.org/10.1145/2406367.2406384

- compares different smartphone keyboards and their strngth against SSAs (QWERTZ only)
- demonstrates the importance to choose a standard among other things
- lacks the methodology of the way inputs where captured and passwords reconstructed

# Baseline Measurements of Shoulder Surfing Analysis and Comparability for Smartphone Unlock Authentication
> https://doi.org/10.1145/3027063.3053221

- gives procedure to film smartphone relatively to SSAs and PIN auth
- inform us of the limitations of their protocol (no text based passwords)

# A systematic review of PIN-entry methods resistant to shoulder-surfing attacks
> https://doi.org/10.1016/j.cose.2020.102116

- indicates that most defenses against SSAs are not comfortable for the user, and as such are not implemented
- SSAs-resistant auths fall into 2 categories: direct or indirect input designs (indirect is more robust)
- again, indicates a lack of a framework to study SSAs