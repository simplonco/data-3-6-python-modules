---
title: "3.6 Python - Modules - Solution"
description: "Découvre ce qu'est un module Python, pourquoi l'utiliser, comment importer les modules standards et créer tes propres modules."
show_toc: true
parent: "3.6 Python - Modules"
---

Voici une solution pour chaque exercice du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-3-6-python-modules/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si ton code produit le même résultat, il est tout aussi valable !

## Partie 1 : Création du module, développement des fonctions, importation et tests du module

### Le module `data_utils.py`

> Dans ce fichier, ajoute les variables et fonctions suivantes :
> - variables : `PI`, `E` (nombre d'Euler) ;
> - fonctions : `carre(x)`, `cube(x)`, `factorielle(n)`, `valeur_absolue(x)`, `maximum(liste)`, `minimum(liste)`, `moyenne(liste)`, `ecart_type(liste)`, `mediane(liste)`.

```python
import math

# Variables
PI = math.pi
E = math.e

# Fonctions
def carre(x):
    return x ** 2

def cube(x):
    return x ** 3

def factorielle(n):
    if n == 0 or n == 1:
        return 1
    return n * factorielle(n - 1)

def valeur_absolue(x):
    return abs(x)

def maximum(liste):
    return max(liste)

def minimum(liste):
    return min(liste)

def moyenne(liste):
    return sum(liste) / len(liste)

def ecart_type(liste):
    moy = moyenne(liste)
    variance = sum((x - moy) ** 2 for x in liste) / len(liste)
    return math.sqrt(variance)

def mediane(liste):
    liste_triee = sorted(liste)
    n = len(liste_triee)
    if n % 2 == 0:
        return (liste_triee[n // 2 - 1] + liste_triee[n // 2]) / 2
    return liste_triee[n // 2]
```

Les variables `PI` et `E` reprennent les valeurs du module standard `math`. Pour `valeur_absolue`, `maximum` et `minimum`, les fonctions natives `abs()`, `max()` et `min()` font déjà le travail.

### Test des fonctions du module

> Utilise les fonctions de ton module pour calculer, en respectant la priorité des opérations :
>
> (carré de 42) + (3 au cube) + (factorielle de 5) / (valeur absolue de -15) - (maximum de la liste) * (minimum de la liste)
>
> où la liste est `[10, 5, 8, 12, 3, 7]`.

Après avoir téléversé `data_utils.py` dans le notebook :

```python
from data_utils import *

liste = [10, 5, 8, 12, 3, 7]
resultat = carre(42) + cube(3) + factorielle(5) / valeur_absolue(-15) - maximum(liste) * minimum(liste)
print(resultat)   # 1763.0
```

La division et la multiplication sont calculées avant l'addition et la soustraction : 1764 + 27 + (120 / 15) - (12 × 3) = 1764 + 27 + 8 - 36 = 1763. Le résultat est un `float` (`1763.0`), car la division `/` renvoie toujours un nombre décimal.

## Partie 2 : Création d'un nouveau module, développement des fonctions et test de tâches demandées

### Le module `data_utils_V2.py`

> Crée une nouvelle version du module, `data_utils_V2.py`, en y ajoutant de nouvelles fonctions. Documente chaque nouvelle fonction avec un docstring qui explique son fonctionnement, ses paramètres et sa valeur de retour.

```python
# On reprend toutes les variables et fonctions de la première version
from data_utils import *


def somme_cumulee(liste):
    """Calcule la somme cumulée d'une liste.

    Paramètre : liste (list) - une liste de nombres.
    Retour : (list) - la liste des sommes cumulées.
    """
    resultat = []
    total = 0
    for valeur in liste:
        total += valeur
        resultat.append(total)
    return resultat


def compter_occurrences(liste):
    """Compte le nombre d'occurrences de chaque élément d'une liste.

    Paramètre : liste (list) - une liste d'éléments.
    Retour : (dict) - chaque élément associé à son nombre d'occurrences.
    """
    occurrences = {}
    for element in liste:
        if element in occurrences:
            occurrences[element] += 1
        else:
            occurrences[element] = 1
    return occurrences


def inverser_dict(dictionnaire):
    """Inverse les clés et les valeurs d'un dictionnaire.

    Paramètre : dictionnaire (dict) - un dictionnaire dont les valeurs sont toutes différentes.
    Retour : (dict) - un nouveau dictionnaire où les valeurs deviennent les clés.
    """
    inverse = {}
    for cle, valeur in dictionnaire.items():
        inverse[valeur] = cle
    return inverse


def filtrer_pairs(liste):
    """Garde uniquement les nombres pairs d'une liste.

    Paramètre : liste (list) - une liste de nombres entiers.
    Retour : (list) - une nouvelle liste avec seulement les nombres pairs.
    """
    pairs = []
    for nombre in liste:
        if nombre % 2 == 0:
            pairs.append(nombre)
    return pairs


def celsius_to_fahrenheit(celsius):
    """Convertit une température de degrés Celsius en degrés Fahrenheit.

    Paramètre : celsius (int ou float) - la température en °C.
    Retour : (float) - la température en °F.
    """
    return (celsius * 9 / 5) + 32


def trouver_doublons(liste):
    """Trouve les éléments qui apparaissent plus d'une fois dans une liste.

    Paramètre : liste (list) - une liste d'éléments.
    Retour : (list) - les éléments en double, chacun une seule fois.
    """
    doublons = []
    for element in liste:
        if liste.count(element) > 1 and element not in doublons:
            doublons.append(element)
    return doublons


def calculer_moyenne_ponderee(valeurs, poids):
    """Calcule la moyenne pondérée d'une liste de valeurs.

    Paramètres : valeurs (list) - les valeurs ;
                 poids (list) - le poids de chaque valeur, dans le même ordre.
    Retour : (float) - la moyenne pondérée.
    """
    somme = 0
    for i in range(len(valeurs)):
        somme += valeurs[i] * poids[i]
    return somme / sum(poids)


def analyser_texte(texte):
    """Analyse un texte.

    Paramètre : texte (str) - le texte à analyser.
    Retour : (dict) - le nombre de mots, le nombre de caractères (espaces inclus
             et exclus), le mot le plus long et la longueur moyenne des mots.
    """
    mots = texte.split()
    mot_plus_long = mots[0]
    for mot in mots:
        if len(mot) > len(mot_plus_long):
            mot_plus_long = mot
    return {
        "nombre_mots": len(mots),
        "nombre_caracteres_avec_espaces": len(texte),
        "nombre_caracteres_sans_espaces": len(texte.replace(" ", "")),
        "mot_plus_long": mot_plus_long,
        "longueur_moyenne_mots": sum(len(mot) for mot in mots) / len(mots),
    }
```

La première ligne importe tout le contenu de `data_utils.py` : la nouvelle version garde ainsi les fonctions de la première sans les recopier. Les deux fichiers doivent alors être téléversés dans le notebook. Tu peux aussi copier le contenu de `data_utils.py` au début de `data_utils_V2.py`.

Le docstring est la chaîne entre triples guillemets placée juste sous la ligne `def` : `help(somme_cumulee)` l'affiche.

### Tâche 1

> Teste `somme_cumulee(liste)` avec la liste `[5, 10, 15, 20, 25]`.

```python
from data_utils_V2 import *

print(somme_cumulee([5, 10, 15, 20, 25]))
# [5, 15, 30, 50, 75]
```

### Tâche 2

> Teste `compter_occurrences(liste)` avec la liste `['a', 'b', 'a', 'c', 'b', 'a', 'd']`.

```python
print(compter_occurrences(['a', 'b', 'a', 'c', 'b', 'a', 'd']))
# {'a': 3, 'b': 2, 'c': 1, 'd': 1}
```

### Tâche 3

> Teste `inverser_dict(dictionnaire)` avec le dictionnaire `{'a': 1, 'b': 2, 'c': 3}`.

```python
print(inverser_dict({'a': 1, 'b': 2, 'c': 3}))
# {1: 'a', 2: 'b', 3: 'c'}
```

Si deux clés ont la même valeur, une seule des deux est conservée dans le dictionnaire inversé, car une clé ne peut pas apparaître deux fois.

### Tâche 4

> Teste `filtrer_pairs(liste)` avec la liste `[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]`.

```python
print(filtrer_pairs([1, 2, 3, 4, 5, 6, 7, 8, 9, 10]))
# [2, 4, 6, 8, 10]
```

### Tâche 5

> Utilise `celsius_to_fahrenheit(celsius)` pour convertir les températures suivantes : 0 °C, 20 °C, 37 °C, 100 °C.

```python
for temperature in [0, 20, 37, 100]:
    print(temperature, "°C =", celsius_to_fahrenheit(temperature), "°F")
# 0 °C = 32.0 °F
# 20 °C = 68.0 °F
# 37 °C = 98.6 °F
# 100 °C = 212.0 °F
```

### Tâche 6

> Teste `trouver_doublons(liste)` avec la liste `[1, 2, 3, 2, 4, 4, 5, 5, 5]`.

```python
print(trouver_doublons([1, 2, 3, 2, 4, 4, 5, 5, 5]))
# [2, 4, 5]
```

La condition `element not in doublons` évite d'ajouter plusieurs fois le même élément (le 5 apparaît trois fois).

### Tâche 7

> Teste `calculer_moyenne_ponderee(valeurs, poids)` avec les valeurs `[80, 90, 85, 95]` et les poids `[0.2, 0.3, 0.3, 0.2]`.

```python
print(calculer_moyenne_ponderee([80, 90, 85, 95], [0.2, 0.3, 0.3, 0.2]))
# 87.5
```

(80 × 0,2 + 90 × 0,3 + 85 × 0,3 + 95 × 0,2) / (0,2 + 0,3 + 0,3 + 0,2) = 87,5 / 1 = 87,5.

## Partie bonus

> Crée une fonction `analyser_texte(texte)` qui prend une chaîne de caractères en entrée et renvoie un dictionnaire contenant : le nombre total de mots, le nombre de caractères (espaces inclus), le nombre de caractères (espaces exclus), le mot le plus long et la longueur moyenne des mots.

La fonction `analyser_texte` fait partie du module `data_utils_V2.py` ci-dessus. Pour la tester :

```python
texte = "Python est un langage de programmation puissant et facile à apprendre. Il dispose de structures de données de haut niveau efficaces et d'une approche simple mais efficace de la programmation orientée objet."

analyse = analyser_texte(texte)
for cle, valeur in analyse.items():
    print(cle, ":", valeur)
```

Résultat :

```text
nombre_mots : 32
nombre_caracteres_avec_espaces : 206
nombre_caracteres_sans_espaces : 175
mot_plus_long : programmation
longueur_moyenne_mots : 5.46875
```

`split()` découpe le texte à chaque espace : la ponctuation reste collée aux mots (« apprendre. » compte 10 caractères). Si plusieurs mots ont la longueur maximale, la fonction garde le premier.
