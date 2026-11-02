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