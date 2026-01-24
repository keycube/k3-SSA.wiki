_Conversation avec LeChat de Mistral AI_

# Question
* Imagine, qu'on a créé une nouvelle sorte de clavier, avec une forme différente que celle des claviers traditionnels, on a l'hypothèse que cette nouvelle forme pourrait aider à se protéger contre le SSA. Quelles seraient les études et expérimentations à faire pour tester cette hypothèse ?

***

# Réponse
Voici une approche structurée pour tester scientifiquement ton hypothèse, en combinant études qualitatives, quantitatives et expérimentations techniques :

## 1. Étude Préliminaire (Recherche Théorique)
**Revue de littérature :**
- Analyser les études existantes sur le SSA (ex : angles de vue critiques, temps de réaction des attaquants, types de claviers déjà testés).
- Identifier les failles des claviers traditionnels (ex : disposition QWERTY/AZERTY, taille des touches, espacement).

**Benchmark :**
- Comparer ton design avec des solutions anti-SSA existantes (ex : claviers aléatoires, claviers tactiles à motif dynamique).

## 2. Expérimentations en Laboratoire
### a. Test d’Observabilité
**Protocole :**
- Recruter des participants pour taper des codes/mots de passe sur ton clavier et sur un clavier traditionnel.
- Filmer les sessions sous différents angles (0°, 30°, 45°, 90°) pour simuler un attaquant.
- Mesurer le taux de réussite de "vol" d’informations par des observateurs (humains ou algorithmes de vision par ordinateur).

**Métriques :**
- Taux de réussite du SSA (pourcentage de codes correctement identifiés).
- Temps moyen nécessaire pour voler un code.

### b. Test d’Utilisabilité
**Protocole :**
- Évaluer la vitesse de frappe, le taux d’erreur, et la satisfaction utilisateur (via des questionnaires).
- Comparer avec un clavier standard pour s’assurer que la sécurité n’altère pas trop l’expérience utilisateur.

**Outils :**
- Logiciels de tracking oculaire pour analyser où les observateurs focalisent leur attention.

### c. Test en Conditions Réelles
**Protocole :**
- Organiser des sessions dans des lieux publics (ex : café, bibliothèque) avec des "complices" jouant le rôle d’attaquants.
- Varier les scénarios : lumière, bruit, position du téléphone (poche, table).

**Métriques :**
- Taux de détection des attaques par les utilisateurs.
- Feedback qualitatif sur le ressenti de sécurité.

## 3. Analyse Technique
**Modélisation 3D :**
- Utiliser des logiciels (ex : Blender, SolidWorks) pour simuler les angles morts créés par la forme du clavier.
- Vérifier si la disposition réduit effectivement les zones visibles depuis des positions courantes d’un attaquant.

**Algorithmes de Vision :**
- Entraîner un modèle de reconnaissance visuelle (ex : OpenCV, YOLO) à identifier les touches pressées sur ton clavier vs. un clavier classique.
- Comparer les performances du modèle sur les deux types de claviers.

## 4. Étude Comportementale
**Questionnaires/Sondages :**
- Interroger les utilisateurs sur leur perception de la sécurité et de la facilité d’utilisation.
- Exemple de questions : "Avez-vous remarqué des regards indiscrets ?" ou "Vous sentez-vous plus en sécurité avec ce clavier ?"

**Analyse des Données :**
- Croiser les résultats des tests techniques avec les retours subjectifs pour identifier des compromis (ex : sécurité vs. confort).

## 5. Validation Statistique
**Tests Hypothétiques :**
- Formuler des hypothèses nulles (ex : "Le nouveau clavier ne réduit pas significativement le SSA") et les tester avec des outils statistiques (ex : test t de Student, ANOVA).

**Seuils de Signification :**
- Définir un seuil de réduction minimale du SSA pour considérer le design comme efficace (ex : réduction de 50% des attaques réussies).

## 6. Itération et Amélioration
**Feedback Loop :**
- Utiliser les résultats pour affiner le design (ex : ajuster l’espacement des touches, ajouter des éléments visuels brouilleurs).
- Réitérer les tests jusqu’à obtenir un équilibre optimal entre sécurité et utilisabilité.

## Outils et Ressources Utiles
**Logiciels :**
- **Eye Tracking** : Tobii Pro, Gazepoint.
- **Modélisation 3D** : Blender, Fusion 360.
- **Analyse Statistique** : R, Python (Pandas, SciPy).

**Matériel :**
- Caméras haute résolution, claviers prototypes (impression 3D ou partenariat avec un fabricant).

## Exemple de Planification

| Étape | Durée Estimée | Ressources Nécessaires |
|-|-|-|
| Revue de littérature | 2 semaines | Accès à des bases de données (IEEE, ACM) |
| Prototypage | 4 semaines | Imprimante 3D, composants électroniques |
| Tests en labo | 3 semaines | Participants, caméras, logiciels |
| Tests terrain | 2 semaines | Lieux publics, complices |
| Analyse & Rapport | 3 semaines | Outils statistiques |

## Points d’Attention
- **Éthique** : Obtenir le consentement des participants et anonymiser les données.
- **Biais** : Éviter que les participants ne sachent explicitement qu’ils sont observés (pour simuler des conditions réelles).
- **Coût** : Prévoir un budget pour le prototypage et les outils de mesure.

**Question pour toi :**
As-tu déjà une idée précise de la forme ou des mécanismes de ton clavier ? Si oui, on pourrait affiner les protocoles de test en fonction de ses spécificités (ex : touches inclinées, disposition aléatoire, rétroéclairage directionnel). Sinon, veux-tu que je t’aide à brainstormer des concepts de design anti-SSA ?

***

# Complément d'information
* Oui pour la forme, c'est un clavier cubique. Il existe déjà, c'est le keycube.

***

# Réponse
Ah, le Keycube ! Effectivement, ce clavier cubique est un design innovant qui se distingue des claviers plats traditionnels. Son approche tridimensionnelle pourrait effectivement réduire les risques de Shoulder Surfing Attack (SSA) grâce à plusieurs caractéristiques :

## Avantages Potentiels du Keycube Contre le SSA

### 1. Angles de Vue Limités :
- Les touches sont réparties sur plusieurs faces du cube, ce qui signifie qu’un observateur ne peut pas voir toutes les touches en même temps depuis un angle unique.
- Seules 1 à 2 faces sont visibles à la fois, selon la position de l’utilisateur et de l’attaquant.

### 2. Disposition Non Linéaire :

- Contrairement aux claviers plats, où les touches sont alignées et prévisibles, la disposition cubique rend plus difficile la mémorisation visuelle des séquences de touches.

### 3. Occultation Naturelle :
- La main de l’utilisateur peut masquer une partie des touches lorsqu’il tape, surtout si le cube est tenu ou posé de manière à bloquer la vue.

### 4. Personnalisation :
- Certains modèles de Keycube permettent de reconfigurer la disposition des touches, ce qui ajoute une couche de complexité pour un attaquant.


## Expérimentations Spécifiques pour le Keycube
Pour valider scientifiquement son efficacité contre le SSA, voici des expérimentations adaptées à sa forme cubique :

### 1. Test d’Observabilité Multi-Angulaire
**Protocole :**
- Placer le Keycube sur une table et demander à des participants de taper des codes ou des mots de passe.
- Filmer depuis 6 angles différents (correspondant aux 6 faces du cube) avec des caméras positionnées à 30°, 45°, et 90° par rapport à l’utilisateur.

**Métriques :**
- Pourcentage de touches correctement identifiées par des observateurs humains ou un algorithme de vision par ordinateur.
- Comparer avec un clavier plat traditionnel filmé dans les mêmes conditions.

### 2. Test de Temps de Réaction
**Protocole :**
- Mesurer le temps nécessaire pour qu’un observateur identifie une séquence de touches sur le Keycube vs. un clavier plat.

**Hypothèse :**
- Le temps devrait être significativement plus long avec le Keycube, en raison de la complexité visuelle ajoutée.

### 3. Test d’Utilisabilité en Mouvement
**Protocole :**
- Simuler l’utilisation du Keycube dans des conditions réelles (ex : marcher en tenant le cube dans une poche, ou l’utiliser dans les transports en commun).
- Évaluer la facilité d’utilisation et la discrétion perçue par l’utilisateur.

**Métriques :**
- Taux d’erreur de frappe, vitesse de saisie, et feedback subjectif sur le confort.

### 4. Test de Résistance aux Algorithmes de Reconnaissance Visuelle
**Protocole :**
- Utiliser des outils comme OpenCV ou des modèles de deep learning (ex : YOLO) pour analyser des vidéos de frappe sur le Keycube.
- Comparer la précision de détection des touches avec celle obtenue sur un clavier plat.

**Attendu :**
- Une baisse significative de la précision pour le Keycube, grâce à sa géométrie complexe.