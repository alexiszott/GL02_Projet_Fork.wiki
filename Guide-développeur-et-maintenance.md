# Guide développeur et maintenance

## 1. Introduction

Bienvenue dans la documentation technique du projet CruParser_A24_Student.

Ce guide s'adresse aux développeurs qui rejoignent le projet ou qui en assurent la maintenance. Vous y trouverez toutes les informations nécessaires pour comprendre l'architecture du code, exécuter les tests, identifier les bugs connus et contribuer efficacement au projet.

Ce document a été rédigé dans le cadre de la Phase 3 du cours GL02, consacrée à la maintenance et à l'évolution logicielle.

---

## 2. Architecture du projet

Le projet suit une architecture simple et modulaire pour faciliter la maintenance et les évolutions futures.
```
CruParser_A24_Student/
├── caporalCli.js          # Point d'entrée de l'application CLI
├── CruParser.js           # Moteur de parsing des fichiers .cru
├── cours.js               # Classe représentant un cours
├── package.json           # Configuration npm et dépendances
├── spec/                  # Suite de tests Jasmine
│   ├── F2_capacity.spec.js
│   └── F3_freeroom.spec.js
├── SujetA_data/           # Fichiers de données d'exemple
└── node_modules/          # Bibliothèques tierces
```

Chaque module a une responsabilité claire, ce qui rend le code plus facile à comprendre et à modifier.

---

## 3. Mise en place de l'environnement

### Ce dont vous avez besoin
- Node.js (on recommande la dernière version LTS)
- npm (fourni avec Node.js)

### Installation
Clonez le dépôt puis installez les dépendances :
```bash
npm install
```

### Premier test
Pour vérifier que tout fonctionne correctement :
```bash
node caporalCli.js check SujetA_data/AB/edt.cru
```

Si la commande s'exécute sans erreur, vous êtes prêt à travailler sur le projet.

---

## 4. Tests

### Tests automatisés
Le projet utilise Jasmine pour les tests unitaires. Deux suites de tests sont disponibles :

**Capacité maximale d'une salle (F2)**
```bash
npm run test:f2
```

**Créneaux libres d'une salle (F3)**
```bash
npm run test:f3
```

Ces tests couvrent les cas nominaux et les cas d'erreur. Si vous modifiez le code, pensez à relancer les tests pour éviter les régressions.

### Tests manuels
En complément des tests automatisés, nous avons réalisé une campagne de tests fonctionnels manuels via la CLI. Chaque scénario testé a été documenté dans le plan de test de la phase 3.

Quand un test échouait, on créait immédiatement un ticket GitHub pour garder une trace du problème.

---

## 5. Bugs connus et maintenance

### Comment on gère les bugs

Notre processus est assez simple :
1. On exécute les tests selon le plan établi
2. On note les problèmes rencontrés
3. On crée une issue GitHub détaillée pour chaque bug
4. On attribue les tickets aux membres de l'équipe
5. On suit l'avancement grâce aux labels GitHub

### Liste des bugs actuels

Voici les principaux problèmes identifiés pendant nos tests :

**Commande tauxSalles**
- La commande plante directement parce que la dépendance vega n'est pas installée
- L'export CSV fait crasher le programme à cause d'une variable non définie

**Commande salleCours**
- Les options de filtrage -c (CM), -d (TD) et -t (TP) sont reconnues mais n'ont aucun effet sur les résultats

**Documentation**
- Quelques commandes manquent dans le README ou sont mal expliquées

Tous ces bugs sont trackés dans les issues GitHub avec les détails nécessaires pour les corriger.

---

## 6. Organisation de l'équipe

Pour cette phase de maintenance, on s'est réparti le travail comme suit :

- Exécution des tests sur différentes configurations (Windows, macOS)
- Création et suivi des tickets GitHub
- Rédaction de la documentation technique et utilisateur
- Priorisation des bugs et attribution des tâches

Cette organisation nous a permis de bien collaborer et de garder une vision claire de l'état du projet.

---

## 7. Pistes d'amélioration

Si vous voulez faire évoluer le projet, voici quelques idées :

- Corriger les bugs identifiés dans les issues
- Mieux gérer les dépendances du projet (notamment vega)
- Rendre les filtres de recherche réellement fonctionnels
- Uniformiser et clarifier la documentation
- Améliorer l'affichage des résultats dans la CLI

N'hésitez pas à proposer d'autres améliorations via des issues ou des pull requests.

---

## 8. Conclusion

Ce guide devrait vous donner toutes les clés pour travailler sereinement sur CruParser_A24_Student. La phase de maintenance nous a permis d'identifier plusieurs axes d'amélioration tout en mettant en place un processus de suivi rigoureux.