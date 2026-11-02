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




## Diagramme de séquence F-07 Marchal Brian

>Le diagramme a été corrigé et annoter en format markdown par Claude IA

**Précondition :** l'élève est connecté (F-01).

```mermaid
sequenceDiagram
    actor E as Élève
    participant ui as ui : Interface
    participant sys as sys : Système
    participant b as b : Boite

    E->>ui: 1. lance la révision
    ui->>sys: 2. cartes_du_jour(élève)
    Note right of sys: EF-07.1 à 07.4 (RM-06)
    sys-->>ui: 3. liste de cartes
    ui-->>E: 4. affiche le recto
    Note left of ui: EF-07.5
    E->>ui: 5. retourne la carte
    Note left of ui: EF-07.6
    E->>ui: 6. choisit sa réponse
    Note left of ui: EF-07.7 (RM-18)
    ui->>sys: 7. enregistrer_reponse(carte, réponse)

    alt je savais
        sys->>b: 8. avancer d'une boîte
        Note right of b: EF-07.8
    else j'ai hésité
        sys->>b: 8. rester dans la boîte
    else je ne savais pas
        sys->>b: 8. retour en boîte 1
    end

    sys->>b: 9. fixer_date_revision()
    Note right of b: EF-07.9 (RM-04, RM-05)
    sys-->>ui: 10. carte suivante
    ui-->>E: 11. affiche la carte suivante
```

> Les étapes 4 à 11 sont répétées pour chaque carte du jour.

## Références au cahier des charges

| Référence | Contenu |
|---|---|
| EF-07.1 à 07.4 | Le système propose les cartes dues, les cartes à revoir avant les nouvelles, 20 nouvelles cartes maximum par jour |
| EF-07.5 | Le recto s'affiche d'abord |
| EF-07.6 | L'élève retourne la carte pour voir le verso |
| EF-07.7 | L'élève choisit « je savais », « j'ai hésité » ou « je ne savais pas » |
| EF-07.8 | Le système déplace la carte selon la réponse (RM-18) |
| EF-07.9 | Le système fixe la date de prochaine révision selon la boîte (RM-04, RM-05) |


