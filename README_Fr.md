# Design Patterns pour la 3ème année de génie logiciel à l'INSAT

# Notes d'introduction

Source : [refactoring.guru/design-patterns](https://refactoring.guru/design-patterns), version simplifiée.

---

## 1. Qu'est-ce qu'un patron de conception (design pattern) ?

Un **patron de conception** est un *plan type* réutilisable pour un problème qui revient sans cesse en conception logicielle.

- Ce n'est **pas** du code que l'on peut copier-coller.
- C'est une **idée** que l'on adapte à son propre programme.
- Un patron indique : le **problème** qu'il résout, la **forme** de la solution (quelles parties existent et comment elles sont reliées) et quelques **conseils** pour le construire. Les étapes exactes et le code restent à ta charge.

Un modèle mental juste : **une forme connue du résultat, plus des indications pour y arriver.** On peut voir un patron comme un *plan de conception*, c'est-à-dire une disposition plutôt qu'une liste de tâches.

### Patron vs algorithme

| | Algorithme | Patron de conception |
|---|---|---|
| Analogie | Recette de cuisine | Plan de maison |
| Ce qu'il donne | Les étapes exactes, dans l'ordre | La forme générale et l'objectif |
| Deux implémentations | Presque identiques | Peuvent être très différentes |

> Si deux développeurs écriraient un code presque identique, c'est un algorithme (ex. le tri à bulles). Si leur code peut beaucoup différer, on est plus proche d'un patron.

### Comment un patron est décrit

La plupart des patrons sont documentés avec les quatre mêmes parties :

1. **Intention (Intent)** : le problème et la solution en une ou deux phrases.
2. **Motivation** : pourquoi le problème fait mal et comment le patron le corrige.
3. **Structure** : un diagramme des classes et de leurs liens.
4. **Exemple de code** : une implémentation concrète dans un langage répandu.

---

## 2. Classification : les trois groupes

| Groupe | La question à laquelle il répond | À imaginer comme... |
|---|---|---|
| **Création (Creational)** | Comment *créer* les objets de façon flexible et réutilisable ? | Fabriquer les briques et les portes |
| **Structure (Structural)** | Comment *assembler* des objets et des classes en structures plus grandes ? | Les assembler en murs et en pièces |
| **Comportement (Behavioral)** | Comment les objets *se partagent les responsabilités et communiquent* ? | La sonnette qui allume une lumière |

**Astuce de classement :** demande-toi de quoi parle surtout le patron : créer, assembler ou communiquer ?

Exemple : une conception où plusieurs parties d'un programme sont prévenues quand une donnée change est **comportementale** (les parties doivent communiquer). C'est le patron **Observer**.

---

## 3. Pourquoi apprendre les patrons ?

On peut travailler comme programmeur pendant des années sans connaître le nom des patrons, et on en utilise peut-être déjà sans s'en rendre compte. Les apprendre apporte quand même :

- **Une boîte à outils** de solutions éprouvées. Cela apprend aussi à réfléchir à la résolution de problèmes de conception avec les principes de la programmation orientée objet, même pour des problèmes qu'on n'a pas encore rencontrés.
- **Un vocabulaire commun.** Un coéquipier peut dire « utilise un Singleton pour ça » et tout le monde comprend l'idée sans longue explication.

---

## 4. Critiques des patrons

Trois reproches courants :

1. **Rustines pour langages faibles.** Quand un langage manque d'abstraction, les patrons servent de contournement. Exemple : le patron Strategy peut souvent être remplacé par une simple fonction (une lambda ou un callback).
2. **Solutions inefficaces.** Certains traitent les patrons comme un dogme et les appliquent « à la lettre » sans les adapter à leur projet.
3. **Utilisation injustifiée.** « Quand on n'a qu'un marteau, tout ressemble à un clou. » Les débutants qui viennent d'apprendre les patrons les utilisent partout, même là où un code plus simple suffirait.

### Distinguer le n°2 du n°3 (l'analogie de la maison)

- **n°2, mauvaise exécution :** tu as vraiment besoin d'une maison, mais tu construis le plan exactement comme dessiné, alors qu'il a été conçu pour un terrain plat et ensoleillé et que le tien est en pente raide et venteux. Le patron correspond au problème, mais tu ne l'as pas adapté.
- **n°3, mauvais endroit :** tu as déjà une maison, ou tu voulais seulement accrocher une étagère, et tu sors des plans d'architecte. Il n'y avait aucun problème à résoudre avec le patron.

**Questions à te poser avant d'utiliser un patron :**

- **n°3 :** Ai-je réellement le problème que ce patron résout ? Sinon, ne l'utilise pas.
- **n°2 :** Si j'ai bien le problème, est-ce que j'adapte le patron à ma situation, ou est-ce que je le copie aveuglément ?

---

## 5. Points clés à retenir

- Un patron est un **plan type**, pas une recette et pas du code à copier-coller.
- Les patrons se répartissent en trois groupes : **création**, **structure** et **comportement**.
- Leur valeur : une **boîte à outils** et un **vocabulaire commun**.
- Leur principal risque est le **sur-usage**. Pars du problème, puis choisis un patron, jamais l'inverse.
