# Flashcards Lingua Viva — Diagramme de cas d’utilisation

## Présentation

Ce document décrit les acteurs et les fonctionnalités représentés dans le diagramme de cas d’utilisation de **Flashcards Lingua Viva**.

Mise en page réaliser par ChatGpt

## Acteurs

- **Élève**
- **Professeur**
- **Administrateur**

## Cas d’utilisation

| Identifiant | Cas d’utilisation |
|---|---|
| F-01 | Se connecter |
| F-02 | Gérer les comptes élèves |
| F-03 | Importer les élèves et les groupes depuis un fichier |
| F-04 | Gérer les groupes |
| F-05 | Gérer les paquets et les cartes |
| F-06 | Assigner un paquet à un groupe |
| F-07 | Réviser les cartes du jour |
| F-08 | Consulter ses boites |
| F-09 | Fixer une date d'examen et recevoir l'alerte |
| F-10 | Consulter la progression d'un groupe |
| F-11 | Copier le paquet d'un collègue |
| F-12 | Corriger les contenus et les comptes |

## Associations entre acteurs et fonctionnalités

### Élève

- F-01 — Se connecter
- F-07 — Réviser les cartes du jour
- F-08 — Consulter ses boites
- F-09 — Fixer une date d'examen et recevoir l'alerte

### Professeur

- F-01 — Se connecter
- F-05 — Gérer les paquets et les cartes
- F-06 — Assigner un paquet à un groupe
- F-09 — Fixer une date d'examen et recevoir l'alerte
- F-10 — Consulter la progression d'un groupe
- F-11 — Copier le paquet d'un collègue

### Administrateur

- F-01 — Se connecter
- F-02 — Gérer les comptes élèves
- F-03 — Importer les élèves et les groupes depuis un fichier
- F-04 — Gérer les groupes
- F-12 — Corriger les contenus et les comptes

## Représentation Mermaid

<img width="732" height="902" alt="Diagramme Use Case (2)" src="https://github.com/user-attachments/assets/5282a0eb-e6ad-451d-8101-491946d2091c" />

## Fiche Use Case


| Rubrique | F-07 Réviser les cartes du jour | CdC |
|---|---|---|
| acteur | élève |F-07 |
| Précondition | l'élève est connecté | F-01 |
| Scénario nominal | 1.L'élève a des cartes a réviser 2. il mets si il savais/hésiter/savais pas 3. le système mets la carte dans la bonne boite | Description de F-07 |
| Postcondition | Les cartes sont reviser et dans les bonnes boites |  |
