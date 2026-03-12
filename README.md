# Lab 5 – Récursion : Calculer la factorielle

## Objectifs du lab
À la fin de ce lab, l’étudiant est capable de :
- Expliquer ce qu’est la récursion
- Identifier un cas de base (base case) dans une fonction récursive
- Implémenter la factorielle :
  - avec une boucle (`factorialIterative`)
  - avec une fonction récursive (`factorialRecursive`)
- Lire un trace d’appels récursifs et suivre les valeurs pas à pas

## Contexte : la factorielle
En mathématiques, la factorielle d’un entier positif `n`, notée `n!`, est définie par :
- 1! = 1
- 2! = 1 × 2 = 2
- 3! = 1 × 2 × 3 = 6
- 4! = 1 × 2 × 3 × 4 = 24
- 5! = 1 × 2 × 3 × 4 × 5 = 120

Relation importante :
- Pour `n ≥ 1` : factorial(n) = factorial(n-1) × n  
- Cas de base classique : factorial(1) = 1 (et souvent factorial(0) = 1 aussi)

**Idée du lab** : coder la factorielle d’abord avec une boucle, puis avec la récursion, et comparer les résultats.

## Task 1 – Factorielle itérative
**Objectif** : retrouver la logique étape par étape sans récursion.  
- Définir une fonction qui calcule la factorielle avec une boucle  
- Tester la fonction avec différents nombres (1, 4, 5)  
- Vérifier que les résultats correspondent aux factoriels connus  

## Task 2 – Comprendre la logique récursive
- Observer que : factorial(n) = factorial(n-1) × n  
- Identifier le **cas de base** : si n <= 1 → retour direct  
- Pour n > 1 → appeler la fonction sur `n-1` et multiplier par `n`  
- Préparer mentalement la pile d’appels avant de coder  

## Task 3 – Factorielle récursive
**Étapes** :  
- Implémenter la fonction récursive en respectant le cas de base  
- Tester la fonction pour comparer avec la version itérative  
- Vérifier les résultats pour différents nombres (4, 5)  

## Task 4 – Suivre l’exécution récursive
**Objectif** : visualiser mentalement la pile d’appels  
- Exemple : factorialRecursive(3)  
  1. factorialRecursive(3) → factorialRecursive(2) * 3  
  2. factorialRecursive(2) → factorialRecursive(1) * 2  
  3. factorialRecursive(1) → cas de base → 1  
- Remontée des appels :  
  - factorialRecursive(1) → 1  
  - factorialRecursive(2) → 2  
  - factorialRecursive(3) → 6  

**Sous forme de chaîne** :  
factorialRecursive(3) → factorialRecursive(2) * 3 → (factorialRecursive(1) * 2) * 3 → 6  

## Task 5 – Tracer la récursion
**Objectif** : visualiser les appels et les retours  
- Ajouter des messages pour chaque appel et retour de fonction  
- Permet de suivre étape par étape le calcul récursif  
- Exemple de trace pour factorialTrace(4) :  

## Screenshots : 

<img width="1327" height="535" alt="5" src="https://github.com/user-attachments/assets/c591e75a-e66c-4e21-a150-9f5502ce07ca" />

