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