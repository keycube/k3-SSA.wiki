# Scénario du projet

# Objectifs du projet de recherche

Ce projet de recherche à pour but d'étudier les avantages et inconvénients du Keycube sur la mitigation des attaques de type par dessus l'épaule, ou en anglais Shoulder Surfing (SSAs).

Les SSAs sont plus fréquentes dans les lieux publics très fréquentés (par exemple le train ou les aéroports) et présentent un danger croissant pour la sécurité des informations personnelles et d'entreprise.

Le Keycube est un clavier possédant une forme cubique. Durant ce projet, nous allons alors essayer de déceler les avantages et inconvénients de l'utilisation de ce dispositif de saisie en comparaison avec d'autres alternatives plus "mainstream" telles qu'un clavier d'ordinateur classique ou encore un clavier de smartphone.

# Cahier des charges

- Mener des recherches approfondies sur les différents types de clavier (formes et disposition de touches) et leur résistance aux SSAs à l'aide de précédentes études
- Développer des hypothèses sur l'expérience basées sur ces recherches
- Imaginer des procédures standard de l'expérience (position du cube, des angles de caméras, des textes à taper, de la reconnaissance des caractères…)

# Scénario simplifié de l'expérimentation physique

- Placement des caméras et des trépieds à des angles de vision précis sur le cube
- Mise en place de la position standard de tenue du cube
- Création de samples de texte plein et de mots de passes suivant les recommandations des comités ISO et NIST que les testeurs devront rentrer sur ordinateur grâce au Keycube
- Utilisation de la procédure dédiée à retrouver les samples que les testeurs ont tapés

# Script donné aux testeurs
### Première partie

Vous êtes des étudiants et devez accéder à l'environnement de travail interne de votre université. Vous avez oublié votre mot de passe et vous retrouvez un papier sur lequel vous aviez noté des mots de passe que vous utilisez fréquemment. Les voici ci-après, vous allez tous les tester. (liste à définir).

Après avoir tout essayé, vous commencez à rédiger un fichier texte sur LibreOffice Writer car vous avez un devoir à rendre pour la semaine prochaine. Vous avez commencé le devoir sur papier pendant une pause, et vous devez donc tout taper sur l'ordinateur. Voici le texte que vous devez rentrer : (à définir).

### Deuxième partie

Vous voyez votre ami sur la table d'à côté faire de même. Vous décidez d'essayer de regarder ce qu'il écrit. Voici la vidéo de cet ami tapant ses mots de passe : (à définir).

Vous vous rendez compte que vous pourriez vous inspirer de son travail. Vous essayer alors d'identifier le texte qu'il écrit sur cette vidéo et/ou l'idée principale du texte : (à définir).

# Pistes d'amélioration du script/scénario
- Création d'un modèle d'IA entraîné à lire les caractères rentrés sous un angle précis (PoC)
- Réécriture du script en définissant entre autres un sujet précis au texte que le testeur doit taper durant la première partie de l'expérience ainsi qu'un sujet différent au texte qu'il doit identifier durant la deuxième partie
- Définition précise des mots de passe et textes à taper/identifier
- Utilisation du prototype de cache-main/cube
- Utilisation du clavier d'ordinateur classique, du clavier de téléphone portable et du Keycube à des testeurs différents