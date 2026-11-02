## Diagramme de séquence F-06 — Da Silva Marques Lukas

> Fait par IA


```mermaid
sequenceDiagram
    actor P as Professeur
    participant prof as prof : Professeur
    participant g as g : Groupe
    participant pq as pq : Paquet
    participant a as a : Assignation

    P->>prof: assigner_paquet(pq, g)
    prof->>g: est_responsable(prof)
    g-->>prof: bool
    prof->>pq: est_proprietaire(prof)
    pq-->>prof: bool

    alt groupe et paquet du professeur
        prof->>a: «create»
        prof->>g: ajouter_assignation(a)
        prof-->>P: récapitulatif
    else sinon
        prof-->>P: refus + message
    end
```



# Diagramme de séquence de F-11 – Copier le paquet d'un collègue

Ce diagramme illustre le scénario de la fonctionnalité F-11 : un professeur copie le paquet d'un collègue. Il montre comment le système lit le paquet original, crée la copie, recopie les cartes une par une, puis affiche le résultat en conservant l'auteur d'origine. Les notes indiquent les exigences du cahier des charges que chaque étape vérifie.

```mermaid
sequenceDiagram
    actor P as Professeur
    participant ui as ui : Interface
    participant gp as gp : GestionPaquets
    participant o as o : Paquet (original)
    participant k as k : Paquet (copie)

    P->>ui: 1. demande la copie d'un paquet
    ui->>gp: 2. copier_paquet(professeur, paquet)
    gp->>o: 3. lire_paquet()
    Note right of o: EF-11.1 (D-03)
    o-->>gp: infos du paquet
    gp->>o: 4. cartes()
    Note right of o: EF-11.1 (D-04)
    o-->>gp: liste des cartes
    gp->>k: 5. «create» (propriétaire, auteur d'origine)
    Note right of k: EF-11.1, EF-11.3 (RM-14)
    loop pour chaque carte de l'original
        gp->>k: 6. ajouter_carte(recto, verso, exemple)
        Note right of k: EF-11.1 (D-04)
    end
    Note over o,k: EF-11.2 (RM-14) : aucun message vers l'original
    gp-->>ui: copie créée
    ui-->>P: affiche le nouveau paquet + auteur d'origine
    Note right of ui: EF-11.3 (RM-14)
```

