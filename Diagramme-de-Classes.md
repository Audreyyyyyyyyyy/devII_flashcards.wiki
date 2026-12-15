# Diagramme de classes

<img width="851" height="742" alt="Screenshot 2026-12-15 170859" src="https://github.com/user-attachments/assets/456b888c-fddc-426d-896e-5502852dd843" />

## Explication

### Les utilisateurs

`Utilisateur` est une classe abstraite qui regroupe ce que tout le monde a en commun : un nom, un mot de passe et une adresse e-mail. Trois classes en héritent :

- **Eleve** : identifié par un `id`.
- **Professeur** : identifié par un `id`.
- **Administrateur** : identifié par un `id`.

### Les cours et les cartes

- Un **Cours** (`id`, `nom`) regroupe plusieurs cartes.
- Une **Carte** a un recto (`str`), un verso (`str`) et une boîte (`int`) qui indique son niveau dans le système Leitner. Ses méthodes :
  - `is_due()` : indique si la carte doit être révisée.
  - `promote()` : la fait passer dans la boîte suivante (bonne réponse).
  - `demote()` : la fait revenir dans une boîte précédente (mauvaise réponse).

### Les révisions

Une **Revision** garde la date de la session (`date`) et le résultat de la réponse (`str`). La méthode `random()` tire des cartes au hasard à réviser.

## Cardinalités

| Relation | Lecture |
|---|---|
| Élève **1** — **0..\*** Révision | Un élève effectue zéro ou plusieurs révisions ; chaque révision appartient à un seul élève. |
| Élève **0..\*** — **0..\*** Carte | Un élève étudie plusieurs cartes ; une carte peut être étudiée par plusieurs élèves. |
| Carte **0..\*** — **1** Cours | Une carte appartient à un seul cours ; un cours contient plusieurs cartes. |
| Cours **1** — **0..\*** Révision | Une révision concerne un seul cours ; un cours peut avoir plusieurs révisions. |

## Types utilisés

| Type | Utilisation |
|---|---|
| `int` | Identifiants, numéro d'étudiant, numéro de boîte |
| `str` | Nom, mot de passe, e-mail, recto, verso, Réponse (juste, hésiter, fausse) |
| `date` | Date de la révision |
| `bool` | résultat de `is_due()` |
