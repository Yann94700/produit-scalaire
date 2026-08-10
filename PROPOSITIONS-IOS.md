# Apps à faire tourner sur iPhone — propositions

Toutes ces apps reprennent exactement le modèle de `index.html` (Produit Scalaire) :
**un seul fichier HTML**, thème sombre doré, 4 onglets (Cours / Méthodes / Exercices interactifs / QCM),
mode dys, MathJax pour les formules.

Sur iPhone elles s'installent de la même façon : ouvrir l'URL dans Safari →
*Partager* → *Sur l'écran d'accueil*. L'app s'ouvre alors en plein écran, sans barre Safari,
avec sa propre icône.

---

## 1. Prérequis technique commun (à faire une fois)

Aujourd'hui `index.html` **n'est pas encore une vraie app iPhone** :

| Manque | Conséquence sur iPhone | Correctif |
|---|---|---|
| Pas de `manifest.webmanifest` | Nom et icône moches sur l'écran d'accueil | Ajouter un manifest + `apple-touch-icon` 180×180 |
| Pas de service worker | **Ne marche pas en mode avion / sans réseau** | Ajouter un SW qui met en cache la page |
| MathJax chargé depuis le CDN jsdelivr | Toutes les formules disparaissent hors-ligne (le commentaire « fonctionne sans connexion » est faux) | Embarquer MathJax en local, ou pré-rendre les formules en SVG |
| Rien n'est sauvegardé sauf le mode dys | Score des QCM et progression perdus à chaque fermeture | Étendre `localStorage` à la progression |

→ **C'est le chantier n°0.** Une fois fait sur Produit Scalaire, il se copie-colle sur toutes les
apps ci-dessous.

---

## 2. Le reste du programme de maths 1ère STI2D

Ce sont les plus rentables : même public, même moteur, contenu à écrire uniquement.

| # | App | Contenu | Effort |
|---|---|---|---|
| 1 | **Vecteurs & repérage** | Coordonnées, colinéarité, équations de droites — le chapitre juste avant le produit scalaire | Faible |
| 2 | **Trigonométrie** | Cercle trigo, radians, $\cos$/$\sin$, équations — complète naturellement le produit scalaire | Faible |
| 3 | **Dérivation** | Nombre dérivé, tangentes, variations, optimisation | Moyen (courbes à tracer) |
| 4 | **Suites numériques** | Arithmétiques, géométriques, sens de variation, modélisation | Faible |
| 5 | **Second degré** | Forme canonique, discriminant, signe du trinôme | Faible |
| 6 | **Exponentielle** | Propriétés, équations, croissance/décroissance | Faible |
| 7 | **Statistiques & probabilités** | Moyenne, écart-type, probas conditionnelles, arbres | Moyen |
| 8 | **Nombres complexes** (Terminale STI2D) | Forme algébrique, module, argument, forme exponentielle | Moyen |

## 3. Apps « outil » — utiles au quotidien, pas juste un cours

| # | App | Ce qu'elle fait |
|---|---|---|
| 9 | **Calculateur de produit scalaire** | On saisit deux vecteurs → résultat, angle, projection, orthogonalité, le tout avec les étapes détaillées |
| 10 | **Traceur de vecteurs tactile** | Canvas où l'on dessine deux vecteurs au doigt, le produit scalaire et l'angle s'affichent en direct |
| 11 | **Générateur d'exercices** | Énoncés tirés au hasard avec correction pas-à-pas — révisions infinies sans retomber sur les mêmes |
| 12 | **Fiches de révision (flashcards)** | Répétition espacée sur les formules du programme, quelques minutes par jour |
| 13 | **Mode examen chronométré** | 20 questions, 30 min, score et corrigé à la fin — pour se mettre en condition de DS |
| 14 | **Formulaire STI2D** | Toutes les formules du programme, recherche instantanée — la seule app à ouvrir pendant les devoirs |

## 4. Apps « physique-chimie / SI » (spécifique STI2D)

| # | App | Contenu |
|---|---|---|
| 15 | **Travail d'une force** | L'application directe du produit scalaire : $W = \vec{F} \cdot \vec{d}$, plans inclinés, énergie |
| 16 | **Statique — équilibre des forces** | Résultante, moments, schémas interactifs |
| 17 | **Circuits électriques** | Loi d'Ohm, puissance, impédance, RC/RL |

---

## 5. Ce que je recommande

1. **Chantier 0** — rendre Produit Scalaire réellement installable et 100 % hors-ligne sur iPhone.
   Sans ça les autres apps hériteront du même défaut.
2. **App 14 (Formulaire STI2D)** — la plus vite écrite, et celle qui sera réellement ouverte
   tous les jours.
3. **App 2 (Trigonométrie)** — enchaîne directement sur le produit scalaire, structure identique.
4. **App 10 (Traceur tactile)** — celle qui justifie vraiment l'iPhone : le doigt sur l'écran
   fait comprendre le produit scalaire mieux qu'une page de cours.

Le reste peut se dérouler chapitre par chapitre, au rythme du programme.
