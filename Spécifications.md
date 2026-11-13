# Audrey Ravalison

La sélection des cartes du jour (F-07). L'objectif est de choisir quelles cartes l'élève doit réviser quand il se connecte. Voici trois méthodes.
 
---
 
## Méthode 1 : cartes_a_revoir
 
**Signature**
 
```python
def cartes_a_revoir(cartes, date_du_jour):
```
 
**Code** : <!-- pas encore de code -->
 
**Ce que fait la méthode** : elle prend les cartes que l'élève a déjà vues et garde celles dont la date de révision est aujourd'hui ou plus tôt. Les cartes en retard sont aussi gardées (RM-09).
 
**Valeurs d'entrée/sortie**, par exemple: (aujourd'hui = 13/11/2026)
 
| Entrée | Sortie |
|---|---|
| 1 carte à réviser le 13/11 | cette carte |
| 1 carte à réviser le 14/11 | liste vide |
| 1 carte à réviser le 05/11 (en retard) | cette carte |
| aucune carte | liste vide |
 
**Spécification**
 
- PRE : la liste de cartes existe et la date du jour est donnée.
- POST : la liste renvoyée contient toutes les cartes dont la date de révision est aujourd'hui ou avant. La liste de départ n'est pas changée.
---
 
## Méthode 2 : nouvelles_cartes
 
**Signature**
 
```python
def nouvelles_cartes(cartes_du_paquet, cartes_vues, maximum):
```
 
**Code** : <!-- pas encore de code -->
 
**Ce que fait la méthode** : elle cherche dans le paquet les cartes que l'élève n'a jamais vues et en garde au maximum 20 par jour (RM-08). Les autres seront proposées les jours suivants.
 
**Valeurs d'entrée/sortie**
 
| Entrée | Sortie |
|---|---|
| paquet de 50 cartes, aucune vue, maximum 20 | 20 cartes |
| paquet de 30 cartes, 25 déjà vues, maximum 20 | les 5 cartes pas encore vues |
| paquet de 10 cartes, toutes déjà vues | liste vide |
| maximum = -1 | erreur (ValueError) |
 
**Spécification**
 
- PRE : le paquet et la liste des cartes vues existent, et le maximum est 0 ou plus.
- POST : toutes les cartes renvoyées viennent du paquet et n'ont jamais été vues. Leur nombre ne dépasse pas le maximum.
---
 
## Méthode 3 : cartes_du_jour
 
**Signature**
 
```python
def cartes_du_jour(cartes_du_paquet, cartes_vues, date_du_jour):
```
 
**Code** : <!-- pas encore de code -->
 
**Ce que fait la méthode** : c'est la méthode principale. Elle utilise les deux autres pour donner la liste finale des cartes du jour. Les cartes à revoir passent avant les nouvelles (RM-06) et elles sont mélangées, pas triées par thème (RM-07).
 
**Valeurs d'entrée/sortie** (aujourd'hui = 13/11/2026)
 
| Entrée | Sortie |
|---|---|
| 5 cartes à revoir et 10 nouvelles | 15 cartes, les 5 à revoir en premier |
| 0 carte à revoir et 50 nouvelles | 20 cartes |
| rien à revoir et paquet entièrement vu | liste vide |
| date du jour absente | erreur (ValueError) |
 
**Spécification**
 
- PRE : le paquet, les cartes vues et la date du jour sont donnés.
- POST : la liste contient toutes les cartes à revoir, puis au maximum 20 nouvelles cartes. Aucune carte ne peut apparaitre deux fois.