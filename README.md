# Reverse-me

## 📋 Description
Ce projet contient 3 binaires de difficulté croissante pour apprendre le reverse engineering avec Ghidra. Chaque niveau introduit des concepts spécifiques d'analyse et de décompilation.

## 🛠️ Outil utilisé
**Ghidra** - Framework de reverse engineering développé par la NSA

## 📚 Niveaux et techniques

### Level 1 : Affichage et export du main
**Objectif** : Comprendre comment afficher le main et l'exporter après décompilation

**Étapes** :
1. Ouvrir le binaire `level1` dans Ghidra
2. Lancer l'analyse automatique (CodeBrowser)
3. Localiser la fonction `main` dans le Symbol Tree
4. Double-cliquer sur `main` pour afficher la décompilation
5. Exporter le code décompilé : `File > Export Program > C/C++`

**Concept clé** : Le code montre des variables locales (`local_7e`, `local_7a`, etc.) qui stockent le mot de passe caractère par caractère. Ghidra reconstruit la logique du programme à partir du binaire.

**Solution** : Analyser les valeurs assignées aux variables pour reconstituer le mot de passe : `__stack_check`

---

### Level 2 : Alignement mémoire et déclaration de variables
**Objectif** : Comprendre l'alignement mémoire par déclaration de variable

**Étapes** :
1. Analyser le code décompilé dans Ghidra
2. Observer les déclarations de variables : `local_3d`, `local_3c`, `local_3b`, etc.
3. Remarquer l'espacement entre les adresses mémoire

**Concept clé** : Ghidra nomme les variables selon leur offset dans la pile (stack). Par exemple :
- `local_3d` est à l'offset `-0x3d` par rapport au frame pointer
- `local_3c` est à l'offset `-0x3c` (1 byte après)
- Les variables peuvent être alignées différemment selon leur type (char, int, etc.)

L'alignement mémoire peut créer des "gaps" dans la pile pour optimiser les accès mémoire. Cela explique pourquoi certaines variables semblent avoir des noms non consécutifs.

**Solution** : Le programme attend un format spécial commençant par "00" puis convertit des groupes de 3 chiffres en caractères ASCII pour former "delabere".

---

### Level 3 : Problème de scanf avec Ghidra
**Objectif** : Comprendre le problème de `scanf` qui ne montre pas clairement dans quoi stocker les données

**Étapes** :
1. Localiser l'appel à `__isoc99_scanf` dans le code décompilé
2. Observer que Ghidra montre : `__isoc99_scanf(&DAT_00102056);`
3. **Problème** : Le deuxième paramètre (buffer de destination) est manquant ou mal identifié

**Concept clé** : 
- `scanf` prend normalement 2 paramètres : format string et pointeur de destination
- Ghidra peut avoir du mal à identifier le second paramètre si :
  - Le registre utilisé n'est pas évident
  - L'optimisation du compilateur a modifié le code
  - La variable est dans une zone de mémoire non clairement définie

**Analyse** : En examinant le contexte, on voit que `local_48` est utilisé juste après, ce qui suggère que c'est le buffer de destination pour `scanf`.

**Solution** : Analyser le flux du programme malgré la décompilation imparfaite. Le mot de passe commence par "42" et utilise le même mécanisme de conversion que le level 2.

---

## 🎯 Leçons apprises

1. **Ghidra n'est pas parfait** : La décompilation peut être incomplète ou imprécise
2. **Contexte avant/après** : Regarder les instructions autour d'un appel de fonction aide à comprendre les paramètres
3. **Nommage des variables** : Les noms comme `local_XX` indiquent la position dans la pile
4. **Alignement mémoire** : Les offsets non consécutifs sont normaux et liés à l'optimisation
5. **Analyse manuelle** : Parfois, il faut compléter l'analyse automatique par de la réflexion

## 📁 Structure du projet

```
Reverse-me/
├── level1_solution/
│   ├── level1          # Binaire niveau 1
│   ├── password.txt    # Mot de passe trouvé
│   └── source.c        # Code décompilé par Ghidra
├── level2_solution/
│   ├── level2          # Binaire niveau 2
│   ├── password.txt    # Mot de passe trouvé
│   └── source.c        # Code décompilé par Ghidra
└── level3_solution/
    ├── level3          # Binaire niveau 3
    ├── password.txt    # Mot de passe trouvé
    └── source.c        # Code décompilé par Ghidra
```

## 🚀 Utilisation

Pour tester un binaire :
```bash
./levelX_solution/levelX
```

Entrer le mot de passe trouvé dans le fichier`password.txt` correspondant. 

