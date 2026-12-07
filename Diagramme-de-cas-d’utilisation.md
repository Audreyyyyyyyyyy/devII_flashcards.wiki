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


## F-06 : Assigner un paquet à un groupe — Da Silva Marques Lukas

| Version | Date       | Modification     | Usage IA |
| ------- | ---------- | ---------------- | -------- |
| v0.1    | 02/11/2026 | Version initiale | cette fiche et le diagramme de séquence F-06 ont été rédigés par l’IA Claude (Anthropic) sur base du cahier des charges réalisé par notre groupe, faute de temps suite à un oubli de ma part. Je les relirai et les corrigerai moi-même dans une prochaine version.   |

### Résumé

Le professeur donne un de ses paquets de cartes à un de ses groupes pour que les élèves puissent le réviser.

### Acteurs

- Acteur principal : Professeur

### Préconditions

- Le professeur est connecté.
- Le professeur a au moins un paquet et un groupe.

### Postconditions

- Succès : le paquet est assigné au groupe et les élèves du groupe peuvent réviser ses cartes.
- Échec : rien n'est modifié.

### Scénario nominal

1. Le professeur choisit un paquet et un groupe.
2. Le système vérifie que le groupe et le paquet sont bien à lui.
3. Le système enregistre l'assignation.
4. Les cartes du paquet sont disponibles pour les élèves du groupe.
5. Le système affiche un récapitulatif.

### Scénarios alternatifs

- 2.a. Le groupe n'est pas au professeur : l'assignation est refusée avec un message.
- 2.b. Le paquet n'est pas au professeur : l'assignation est refusée avec un message.

### Traçabilité

- Exigences : EF-06.1, EF-06.2
- Données : D-03 (groupe), D-04 (paquet)
