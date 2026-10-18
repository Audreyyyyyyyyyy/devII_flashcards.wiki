---
creation-date: 2026-09-25
parent: "[[Dev II]]"
type: note
---
# Template — Cahier des charges

*Dans ce template, seuls les titres sont à conserver : supprimez les explications et les exemples avant d'y ajouter le contenu propre à votre projet*

*Bien que divers exemples dans différents domaines sont présentés dans ce document, l'exemple principal utilisé concerne un système de prise de rendez-vous dans un cabinet médical.*  

*Ce template a été rédigé le 27/09/2026 par V. Van den Schrieck dans sa version initiale, et corrigé/amélioré par interaction avec l'outil IA Claude Opus 5.5. (Moyen) le même jour (détection des incohérences et typos + diverses suggestions dont l'usage d'une convention d'identification)

# Informations sur le document

- Titre : Cahier des charges – Application de révision par flashcards pour l'école de langues Lingua Viva
- Auteurs : Brian Marchal, Audrey Ravalison, Lukas Da Silva Marques, Paule Tchoupo
- Historique : dates des différentes versions, et modifications apportées à chaque version
- Date de validation par le client
- Client : Mme Carmen López, directrice pédagogique, Lingua Viva

## Conventions d'identification

Chaque élément du cahier des charges reçoit un identifiant unique. Ces identifiants permettent d'y faire référence partout : dans le document lui-même, dans les diagrammes UML, les tests, les issues GitHub et lors de la recette.

| Élément | Format | Exemple |
| --- | --- | --- |
| Règle métier | RM-xx | RM-01 |
| Donnée | D-xx | D-02 |
| Fonctionnalité | F-xx | F-03 |
| Exigence fonctionnelle | EF-xx.y  | EF-03.2|
| Exigence non fonctionnelle | ENF-xx | ENF-04 |

# 1. Contexte

Lingua Viva est une école de langues pour adultes située à Namur. Elle enseigne cinq langues : l'espagnol, l'anglais, le néerlandais, l'italien et l'allemand. L'école compte environ 300 élèves, répartis en une trentaine de groupes, du niveau A1 au niveau C1. Un groupe correspond à une langue et à un niveau, et chaque professeur gère ses propres groupes.

## 1.1. Présentation du client / de l'entreprise

La cliente, Mme Carmen López, est directrice pédagogique et professeure d'espagnol. Elle n'est pas informaticienne : elle décrit ses besoins pédagogiques et attend de l'équipe qu'elle propose les solutions techniques.

Le site web actuel de l'école est une vitrine (horaires, contacts, photos). Il ne propose aucun outil pour les élèves.

## 1.2. Présentation du projet

**Problématique.**
 Les élèves apprennent du vocabulaire en classe mais l'oublient rapidement. Il n'existe pas d'outil propre à l'école pour les aider à réviser régulièrement. Les applications du commerce ne conviennent pas à la cliente : elles contiennent de la publicité, fonctionnent par abonnement, peuvent revendre les données des utilisateurs et sont trop axées sur la gamification, ce qui ne convient pas à un public adulte. Elles ne permettent pas non plus d'utiliser les listes de vocabulaire des professeurs de l'école.

**Parties prenantes.**

| Partie prenante | Rôle dans le projet |
| --- | --- |
| Mme Carmen López (Lingua Viva) | Cliente, valide le cahier des charges et la recette |
| Équipe de développement (étudiants) | Prestataire : analyse, conception, développement, tests et livraison |
| Professeurs de Lingua Viva | Utilisateurs : créent les paquets de cartes, les groupes et les comptes élèves |
| Élèves de Lingua Viva | Utilisateurs : révisent leur vocabulaire |
| Administrateur | Utilisateur : corrige les erreurs techniques (personne à désigner, voir QO-07) |
| Enseignant du cours Développement informatique II | Évalue le cahier des charges et le projet |

**Grandes lignes du projet.** 
Les professeurs créent des paquets de cartes (mot ou expression d'un côté, traduction de l'autre) et les assignent à leurs groupes. Les élèves révisent chez eux, sur un site web. L'outil leur indique chaque jour les cartes à revoir selon le principe de la répétition espacée, avec cinq boîtes de Leitner. Le professeur peut fixer une date d'examen, et l'outil prévient l'élève s'il n'a pas vu toutes les cartes une semaine avant.

## 1.3. Objectifs du projet

| ID | Objectif | Mesure |
| --- | --- | --- |
| O-1 | Aider les élèves à mémoriser durablement leur vocabulaire grâce à la répétition espacée | 100 % des révisions planifiées selon les intervalles des boîtes définis en RM-01 et RM-03 |
| O-2 | Donner à chaque élève, chaque jour, la liste des cartes à revoir sans qu'il ait à s'organiser | Chaque connexion propose les cartes dont la révision est due |
| O-3 | Éviter que les élèves soient pris au dépourvu avant un examen | Une alerte est émise pour 100 % des élèves n'ayant pas vu toutes les cartes 7 jours avant la date d'examen (RM-10) |
| O-4 | Fournir un outil propre, spécifique à l'école | 0 publicité, 0 abonnement, 0 transmission de données à des tiers (ENF-04) |
| O-5 | Respecter la vie privée des élèves et des professeurs | Chaque rôle n'accède qu'aux données prévues (RM-13, ENF-02) |

**Plus-value.** 
Les élèves disposent d'un outil adapté à leur cours. Les professeurs réutilisent leurs propres listes de vocabulaire. L'école garde le contrôle de ses données. 


**Risques en cas de non-réalisation.** 
Les élèves continuent d'oublier le vocabulaire ou se tournent vers des applications commerciales, avec les inconvénients cités plus haut. L'alternative actuelle est la révision avec des cartes en carton, sans suivi ni rappel.

# 2. Description générale

## 2.1. Vue d'ensemble du produit et de son environnement

Le produit est un site web de révision par flashcards. Les élèves l'utiliseront surtout sur ordinateur, à la maison ou à l'école. La cliente a confirmé qu'un site web était la solution la plus simple pour tout le monde.

## 2.2. Profils utilisateurs (acteurs)

| Acteur | Description | Attentes | Particularités |
| --- | --- | --- | --- |
| Élève | Adulte, niveau A1 à C1, dans un ou plusieurs groupes | Savoir chaque jour quelles cartes revoir, réviser simplement, voir sa progression s'il le souhaite | Niveau informatique non précisé (QO-16). Utilise surtout un ordinateur. Sensible à la vie privée. |
| Professeur | Enseignant de l'école, responsable de ses groupes | Créer et modifier ses paquets, les assigner à ses groupes, fixer une date d'examen, créer les comptes de ses élèves | Pas informaticien. Veut garder sa liberté pédagogique. |
| Administrateur | Personne de confiance chargée de corriger les erreurs techniques | Pouvoir vérifier et corriger les contenus et les comptes | Ne doit pas voir les révisions des élèves ni leurs données personnelles (RM-13). Personne à désigner (QO-07). |

## 2.3. Périmètre

**Inclus :**

- connexion sécurisée par identifiant et mot de passe ;
- gestion des comptes élèves et des groupes par les professeurs ;
- création et gestion de paquets de cartes (recto, verso, phrase d'exemple facultative) ;
- révision selon le système de cinq boîtes de Leitner, dans un ou deux sens selon le paquet ;
- assignation d'un paquet à un groupe avec une date d'examen et alerte ;
- copie d'un paquet d'un collègue ;
- profil administrateur.

**Exclus (validés par la cliente pendant l'entretien du 15/10/2026) :**

- QCM, examen ou note : la révision reste une auto-évaluation par l'élève ;
- gamification (badges, médailles, classements) ;
- inscription libre : seuls les professeurs créent les comptes ;
- publicité, abonnement et revente de données.

**Exclus provisoirement:**

- mode hors ligne : la cliente n'a pas exprimé de besoin et nous laisse décider ;
- application mobile native : la cliente indique que l'école n'a pas les moyens de développer plus qu'un site web .


## 2.4. Règles métier

Rédigé par Marchal Brian.

L'ia a été utiliser pour reformuler et corriger les fautes d'orthographe.


- *RM-01 : Un groupe correspond à une langue (espagnol, anglais, néerlandais, italien ou allemand) et à un niveau (A1 à C1). Chaque professeur a ses propres groupes.*
- *RM-02 : Un élève peut appartenir à plusieurs groupes.*
- *RM-03 : Il n’y a pas d’inscription libre : les comptes sont créés par l’école*
- *RM-04 : Le système utilise 5 boîtes de Leitner. Les cartes d'une boîte sont revues après 1, 2, 4, 8 et 16 jours (boîtes 1 à 5).*
- *RM-05 : Après avoir retourné une carte, l'élève choisit « je savais », « j'ai hésité » ou « je ne savais pas ». C'est le système qui déplace la carte : « je savais » la fait avancer d'une boîte, « j'ai hésité » la laisse dans sa boîte, « je ne savais pas » la renvoie en boîte 1.*
- *RM-06 : Une carte réussie en boîte 5 est maîtrisée et revue tous les 30 jours.*
- *RM-07 :  L'élève ne choisit pas les cartes à réviser : le système les propose. Les cartes à revoir passent avant les nouvelles. Une nouvelle carte revient chaque jour jusqu'à ce qu'elle soit maitriser.*
- *RM-08 : Pendant la révision, les cartes ne sont pas triées par thème, elles sont mélangées.*
- *RM-09 : Un élève reçoit au maximum 20 nouvelles cartes par jour.*
- *RM-10 : Si l'élève ne révise pas pendant plusieurs jours, les cartes en retard s'accumulent. Il les retrouve à son retour, sans pénalité.*
- *RM-11 : Le professeur choisit, par paquet, si les cartes se révisent dans un sens ou dans les deux. Chaque sens a son propre suivi de progression.*
- *RM-12 : L'élève s'auto-évalue : il n'y a ni QCM ni vérification de ses réponses.*
- *RM-13 : Le professeur assigne un paquet à un groupe avec une date d'examen. Si un élève n'a pas vu toutes les cartes au moins une semaine avant cette date, le système doit le prévenir.*
- *RM-14 : Le professeur peut ajouter et retirer des cartes de ses paquets quand il le souhaite, et garde le contrôle de ses paquets.*
- *RM-15 : Un professeur peut copier le paquet d'un collègue. L'original n'est pas modifié et le nom de l'auteur d'origine est conservé.*
- *RM-16 : Le professeur ne voit que les informations liées à son cours. L'administrateur a accès aux cours et aux profils pour corriger les erreurs, mais jamais aux données personnelles ni au détail des révisions des élèves.*
- *RM-17 : Le professeur voit, par élève, le pourcentage de cartes maîtrisées et, par groupe, les cartes que tout le monde rate. Il ne voit jamais l'heure ni la durée des révisions. L'élève doit accepter de partager sa progression avec son professeur.*
- *RM-18 : L'élève peut consulter ses boîtes s'il le souhaite, mais ce n'est pas obligatoire.*

## 2.5. Données

Cette section est le référentiel des informations gérées par le système. Chaque donnée est décrite **une seule fois** ici ; les fonctionnalités y font ensuite référence.

On décrit les informations telles que le client les voit, pas leur stockage technique : pas de tables, de types SQL ni de choix de base de données (cela relève de la conception).

Pour chaque donnée, préciser :

- son contenu (les informations qui la composent) et les règles qui s'y appliquent (unicité, champs facultatifs, formats) ;
- les volumes attendus ;
- son origine : saisie dans le système, ou reprise de données existantes (ex : un fichier Excel du client à importer) ;
- sa durée de conservation et son niveau de confidentialité ;
- les opérations permises : quel acteur, par quelle fonctionnalité. Nommez les opérations en termes métier : on *annule* une réservation, on *désactive* un compte, on *anonymise* des données personnelles... plutôt que de les « supprimer ».

*Exemple :*

> ***D-02 Rendez-vous*** *Contenu : date, heure, type de rendez-vous (voir RM-05),patient  concerné (D-01).* *Volume : environ 30 rendez-vous par jour.* *Conservation : 5 ans (obligation légale du cabinet médical).*
> 
> | *Opération* | *Acteur* | *Fonctionnalité* |
> | --- | --- | --- |
> | *Créer* | *Patient, secrétariat* | *F-01, F-04* |
> | *Consulter* | *Patient (ses rendez-vous), médecin, secrétariat* | *F-02, F-03* |
> | *Annuler* | *Patient (jusqu'à 24h avant), secrétariat* | *F-02, F-04* |
> | *Modifier* | *— (on annule puis on reprend un rendez-vous)* | *—* |

***D-01 éleve *** *Contenu : nom, prénom, identifiant, mot de passe, groupe, statut. 
 | *Opération* | *Acteur* | *Fonctionnalité* |
 | --- | --- | --- |
 | *Créer* | *Professeur, Admin* | *F-xx* |
 | *Consulter* | *Eleve, professeur, admin* | *F-xx* |
 | *-* | *-* | *-* |
 | *-* | *-* | *-* |

***D-02 professeur***  *Contenu : nom, prénom, identifiant, mot de passe, groupe, statut.  
 | *Opération* | *Acteur* | *Fonctionnalité* |
 | --- | --- | --- |
 | *Créer* | *Admin* | *F-xx* |
 | *Consulter* | *professeur, admin* | *F-xx* |
 | *-* | *-* | *-* |
 | *-* | *-* | *-* |

***D-03 groupe***  *Contenu : nom, prénom, identifiant, mot de passe, groupe, statut.  
 | *Opération* | *Acteur* | *Fonctionnalité* |
 | --- | --- | --- |
 | *Créer* | *Admin* | *F-xx* |
 | *Consulter* | *professeur, admin* | *F-xx* |
 | *Modifier* | *Professeur* | *F-xx* |
 | *-* | *-* | *-* |

***D-04 Paquet***  *Contenu : nom, thème, sens de révision (un sens ou deux, RM-11), auteur d'origine (conservé en cas de copie, RM-15), cartes (D-05). 6  
 | *Opération* | *Acteur* | *Fonctionnalité* |
 | --- | --- | --- |
 | *Créer* | *Professeur* | *F-xx* |
 | *Consulter* | *Elève, professeur, admin* | *F-xx* |
 | *Copier* | *Professeur* | *F-xx* |
 | *Modifier* | *Professeur* | *F-xx* |

***D-05 Carte***  *Contenu : nom, thème, traduction Origine : fichier Excel (colonnes mot, traduction, exemple, thème) ou saisie à la main. Conservation : à définir.
 | *Opération* | *Acteur* | *Fonctionnalité* |
 | --- | --- | --- |
 | *Créer* | *Professeur* | *F-xx* |
 | *Consulter* | *Elève, professeur, admin* | *F-xx* |
 | *Retirer* | *Professeur* | *F-xx* |
 | *Modifier* | *Professeur* | *F-xx* |



# 3. Exigences

| ID | Fonctionnalité | Acteur(s) | Priorité |
| --- | --- | --- | --- |
| F-01 | Se connecter | Tous | Indispensable |
| F-02 | Gérer les comptes élèves | Professeur | Indispensable |
| F-03 | Importer les élèves et les groupes depuis un fichier | Professeur | Souhaitable |
| F-04 | Gérer les groupes | Professeur | Indispensable |
| F-05 | Gérer les paquets et les cartes | Professeur | Indispensable |
| F-06 | Assigner un paquet à un groupe | Professeur | Indispensable |
| F-07 | Réviser les cartes du jour | Élève | Indispensable |
| F-08 | Consulter ses boîtes | Élève | Souhaitable |
| F-09 | Fixer une date d'examen et recevoir l'alerte | Professeur, élève | Indispensable |
| F-10 | Consulter la progression d'un groupe | Professeur | Souhaitable |
| F-11 | Copier le paquet d'un collègue | Professeur | Souhaitable |
| F-12 | Corriger les contenus et les comptes | Administrateur | Souhaitable |

### Minimum Viable Product (MVP)

**Fonctionnalités du MVP :** F-01 (se connecter), F-02 (gérer les comptes élèves), F-04 (gérer les groupes), F-05 (gérer les paquets et les cartes), F-06 (assigner un paquet à un groupe) et F-07 (réviser les cartes du jour).

**Justification.** Ces six fonctionnalités forment la chaîne complète du service : un professeur crée un compte, un groupe et un paquet, l'assigne, puis l'élève révise avec les boîtes de Leitner. C'est le cœur du besoin exprimé par la cliente (révision par répétition espacée), et cela permet une démo complète. Le MVP est rapide à développer car il n'inclut ni l'alerte d'examen (F-09), ni l'import (F-03), ni la consultation de progression (F-08, F-10), ni la copie de paquet (F-11), ni l'administration (F-12). La cliente pourra vérifier très tôt si les règles de révision (RM-01 à RM-09) répondent à ce qu'elle attend. Pour le MVP, l'administrateur n'est pas nécessaire : les corrections se feront directement par l'équipe pendant la phase de démonstration.

---


### F-01 — Se connecter

**Acteur(s) :** tous (élève, professeur, administrateur)
**Priorité :** indispensable

#### Description

Un utilisateur doit pouvoir accéder à ses fonctions personnelles en s'identifiant avec son compte et son mot de passe. Chaque utilisateur ne voit que ce que son rôle lui permet de voir.

#### Exigences

- EF-01.1 Le système permet à un utilisateur de se connecter avec son identifiant et son mot de passe (D-01).
- EF-01.2 Le système refuse la connexion si l'identifiant ou le mot de passe est incorrect.
- EF-01.3 Le système n'affiche à l'utilisateur que les fonctionnalités liées à son rôle (RM-13).
- EF-01.4 Le système permet à l'utilisateur de se déconnecter.

#### Critères d'acceptation

- EF-01.1 : Un élève avec un compte valide saisit son identifiant et son mot de passe corrects : il accède à sa page d'accueil.
- EF-01.2 : Un utilisateur saisit un mot de passe erroné : la connexion est refusée et un message d'erreur s'affiche, sans indiquer lequel des deux champs est faux.
- EF-01.3 : Un élève connecté ne voit aucune fonction de création de paquet ni de gestion de comptes.
- EF-01.4 : Après déconnexion, un retour à la page précédente ne donne plus accès aux données du compte.

#### Données impliquées

- consulte le compte utilisateur (D-01) pour vérifier l'identifiant, le mot de passe et le rôle.

#### Maquettes

[à compléter]

---

### F-02 — Gérer les comptes élèves

**Acteur(s) :** professeur
**Priorité :** indispensable

#### Description

Le professeur crée les comptes de ses élèves, car il n'y a pas d'inscription libre (RM-11). Il peut aussi désactiver un compte, par exemple quand un élève quitte l'école.

#### Exigences

- EF-02.1 Le professeur peut créer un compte élève en indiquant son nom et son prénom (D-01, RM-11).
- EF-02.2 Le système refuse la création d'un compte si le nom ou le prénom est vide.
- EF-02.3 Le professeur peut désactiver le compte d'un élève de l'un de ses groupes (D-01).
- EF-02.4 Le système refuse la connexion à un compte désactivé.

#### Critères d'acceptation

- EF-02.1 : Le professeur crée le compte « Dupont Marie » : le compte apparaît dans la liste de ses élèves.
- EF-02.2 : Le professeur valide le formulaire avec le prénom vide : le compte n'est pas créé et un message indique le champ manquant.
- EF-02.3 : Le professeur désactive le compte d'un élève de son groupe : le compte est marqué comme désactivé et reste dans l'historique du groupe.
- EF-02.4 : Un élève dont le compte est désactivé tente de se connecter : la connexion est refusée.

#### Données impliquées

- crée un compte utilisateur (D-01) ;
- désactive un compte utilisateur (D-01).

#### Maquettes

[à compléter]

---

### F-03 — Importer les élèves et les groupes depuis un fichier

**Acteur(s) :** professeur
**Priorité :** souhaitable

#### Description

L'école possède déjà un fichier Excel avec les noms des élèves et leurs groupes. Le professeur pourrait reprendre ces informations au lieu de les saisir une à une. La faisabilité et la structure du fichier ne sont pas encore connues (QO-12).

#### Exigences

- EF-03.1 Le professeur peut fournir au système un fichier contenant des élèves et leurs groupes (D-01, D-02).
- EF-03.2 Le système crée les comptes et les groupes décrits dans le fichier.
- EF-03.3 Le système signale au professeur les lignes du fichier qui n'ont pas pu être reprises.

#### Critères d'acceptation

- EF-03.2 : Un fichier de 10 élèves valides est fourni : les 10 comptes sont créés et rattachés à leur groupe.
- EF-03.3 : Un fichier contenant une ligne sans prénom est fourni : cette ligne est signalée et les autres lignes sont reprises.

#### Données impliquées

- crée des comptes utilisateurs (D-01) et des groupes (D-02).

---

### F-04 — Gérer les groupes

**Acteur(s) :** professeur
**Priorité :** indispensable

#### Description

Le professeur crée ses groupes (une langue et un niveau) et y ajoute ses élèves. Un élève peut appartenir à plusieurs groupes (RM-12).

#### Exigences

- EF-04.1 Le professeur peut créer un groupe en indiquant une langue et un niveau de A1 à C1 (D-02, RM-12).
- EF-04.2 Le professeur peut ajouter un élève à un de ses groupes.
- EF-04.3 Le professeur peut retirer un élève d'un de ses groupes.
- EF-04.4 Le système permet qu'un même élève appartienne à plusieurs groupes (RM-12).
- EF-04.5 Le système n'affiche au professeur que les groupes dont il est responsable (RM-13).

#### Critères d'acceptation

- EF-04.1 : Le professeur crée le groupe « Espagnol B1 » : il apparaît dans sa liste de groupes.
- EF-04.2 : Le professeur ajoute l'élève « Dupont Marie » au groupe « Espagnol B1 » : elle apparaît dans la liste des membres.
- EF-04.3 : Le professeur retire un élève du groupe : l'élève n'apparaît plus dans la liste des membres.
- EF-04.4 : L'élève « Dupont Marie » est ajoutée à « Espagnol B1 » (lundi) puis à « Italien A2 » (jeudi) : elle figure dans les deux groupes.
- EF-04.5 : Deux professeurs ont chacun un groupe : chacun ne voit que son propre groupe.

#### Données impliquées

- crée et modifie un groupe (D-02) ;
- consulte les comptes élèves (D-01).

---

### F-05 — Gérer les paquets et les cartes

**Acteur(s) :** professeur
**Priorité :** indispensable

#### Description

Le professeur crée des paquets de cartes pour sa langue. Chaque carte contient un mot ou une expression d'un côté, sa traduction de l'autre, et éventuellement une phrase d'exemple. Le professeur choisit, par paquet, si la révision se fait dans un sens ou dans les deux (RM-09). Il peut ajouter des cartes quand il le souhaite (RM-15), corriger une carte, ou en retirer une.

#### Exigences

- EF-05.1 Le professeur peut créer un paquet en indiquant un nom et une langue (D-03).
- EF-05.2 Le professeur peut choisir, pour un paquet, une révision dans un seul sens ou dans les deux sens (RM-09).
- EF-05.3 Le professeur peut ajouter une carte à un paquet en indiquant un recto et un verso (D-04).
- EF-05.4 Le professeur peut ajouter une phrase d'exemple facultative à une carte (D-04).
- EF-05.5 Le professeur peut ajouter une carte à un paquet à tout moment (RM-15).
- EF-05.6 Le professeur peut modifier le contenu d'une carte (D-04).
- EF-05.7 Le professeur peut retirer une carte d'un paquet (D-04). Les conséquences sur la progression des élèves sont à définir (QO-06).
- EF-05.8 Le système n'autorise que le professeur propriétaire d'un paquet à le modifier.

#### Critères d'acceptation

- EF-05.1 : Le professeur crée le paquet « Les animaux » en espagnol : il apparaît dans sa liste de paquets.
- EF-05.2 : Le professeur choisit « deux sens » pour un paquet : le choix est enregistré et affiché dans le paquet.
- EF-05.3 : Le professeur ajoute la carte « la mariposa » / « papillon » : la carte apparaît dans le paquet.
- EF-05.4 : Le professeur ajoute une carte sans phrase d'exemple : la carte est acceptée.
- EF-05.5 : Un paquet est déjà assigné à un groupe et le professeur y ajoute une carte : la carte est bien présente dans le paquet.
- EF-05.6 : Le professeur corrige une faute dans le verso : la nouvelle valeur est affichée.
- EF-05.7 : Le professeur retire une carte : elle n'apparaît plus dans le paquet.
- EF-05.8 : Un professeur tente de modifier le paquet d'un collègue : le système refuse la modification.

#### Données impliquées

- crée, modifie et consulte un paquet (D-03) ;
- ajoute, modifie, consulte et retire une carte (D-04).

#### Maquettes

[à compléter]

---

### F-06 — Assigner un paquet à un groupe

**Acteur(s) :** professeur
**Priorité :** indispensable

#### Description

Le professeur assigne un de ses paquets à l'un de ses groupes. Les élèves du groupe peuvent alors réviser les cartes de ce paquet.

#### Exigences

- EF-06.1 Le professeur peut assigner un paquet à un groupe dont il est responsable (D-05).
- EF-06.2 Le système rend les cartes du paquet disponibles à la révision pour chaque élève du groupe.
- EF-06.3 Le système rend une carte ajoutée à un paquet déjà assigné disponible pour les élèves du groupe.

#### Critères d'acceptation

- EF-06.1 : Le professeur assigne « Les animaux » à « Espagnol B1 » : l'assignation apparaît dans le détail du groupe.
- EF-06.2 : Après l'assignation, un élève du groupe se connecte : les cartes du paquet lui sont proposées à la révision.
- EF-06.3 : Le professeur ajoute une carte au paquet déjà assigné : l'élève la voit apparaître comme nouvelle carte lors de sa prochaine révision.

#### Données impliquées

- crée une assignation (D-05) ;
- consulte le paquet (D-03) et le groupe (D-02).

---

### F-07 — Réviser les cartes du jour

**Acteur(s) :** élève
**Priorité :** indispensable

#### Description

L'élève se connecte et révise les cartes que le système lui propose. Il retourne la carte, indique s'il la connaissait, et le système déplace la carte dans les boîtes selon les règles de la répétition espacée. L'élève ne choisit pas les cartes (RM-07).

#### Exigences

- EF-07.1 Le système propose à l'élève les cartes dont la date de révision est atteinte (RM-01, D-06).
- EF-07.2 Le système propose les cartes à revoir avant les nouvelles cartes (RM-06).
- EF-07.3 Le système ne propose pas plus de 20 nouvelles cartes par jour à un élève (RM-04).
- EF-07.4 Le système propose chaque jour une nouvelle carte tant qu'elle n'est pas apprise (RM-05).
- EF-07.5 Le système affiche d'abord le recto de la carte (D-04).
- EF-07.6 L'élève peut retourner la carte pour afficher le verso.
- EF-07.7 Après avoir retourné la carte, l'élève peut choisir « je savais », « j'ai hésité » ou « je ne savais pas » (RM-02).
- EF-07.8 Le système déplace la carte dans les boîtes selon la réponse de l'élève (RM-02, D-06).
- EF-07.9 Le système fixe la date de prochaine révision selon la boîte de la carte (RM-01, RM-03).
- EF-07.10 Pour un paquet à deux sens, le système suit la progression de chaque sens séparément (RM-09).
- EF-07.11 Le système conserve les cartes en retard et les propose à l'élève à son retour (RM-08).
- EF-07.12 Le système ne permet pas à l'élève de choisir lui-même les cartes à réviser (RM-07).

#### Critères d'acceptation

- EF-07.1 : Une carte en boîte 2 a été révisée il y a 2 jours : elle est proposée aujourd'hui. Une carte en boîte 3 révisée il y a 3 jours n'est pas proposée.
- EF-07.2 : L'élève a 5 cartes à revoir et 10 nouvelles : les 5 cartes à revoir sont proposées avant les nouvelles.
- EF-07.3 : Un paquet contient 50 nouvelles cartes : l'élève n'en reçoit que 20 le premier jour.
- EF-07.4 : Une nouvelle carte est vue lundi et n'a pas encore quitté la boîte 1 : elle est reproposée mardi.
- EF-07.5 : Une carte s'ouvre : seul le recto est visible.
- EF-07.6 : L'élève clique pour retourner la carte : le verso (et la phrase d'exemple si elle existe) s'affiche.
- EF-07.7 : Après le retournement, les trois choix sont proposés. Avant le retournement, ils ne le sont pas.
- EF-07.8 : Une carte en boîte 2 avec « je savais » passe en boîte 3. Avec « j'ai hésité », elle reste en boîte 2. Avec « je ne savais pas », elle retourne en boîte 1.
- EF-07.9 : Une carte passe en boîte 4 : sa prochaine révision est fixée à 8 jours plus tard. Une carte en boîte 5 avec « je savais » : sa prochaine révision est fixée à 30 jours plus tard.
- EF-07.10 : Un paquet à deux sens : la réponse « je savais » dans le sens recto vers verso ne modifie pas la boîte du sens verso vers recto.
- EF-07.11 : Un élève ne se connecte pas pendant 5 jours : à son retour, les cartes devenues dues pendant son absence sont proposées, sans carte perdue ni pénalité.
- EF-07.12 : L'écran de révision ne contient aucun moyen de sélectionner une carte précise.

#### Données impliquées

- consulte les paquets (D-03), les cartes (D-04) et les assignations (D-05) ;
- consulte et met à jour la progression de l'élève (D-06).

#### Maquettes

[à compléter]

---

### F-08 — Consulter ses boîtes

**Acteur(s) :** élève
**Priorité :** souhaitable

#### Description

L'élève peut voir dans quelle boîte se trouvent ses cartes, ce qui l'aide à rester motivé. Cet affichage n'est pas obligatoire pour réviser.

#### Exigences

- EF-08.1 L'élève peut afficher, pour un paquet, le nombre de cartes dans chaque boîte (D-06).
- EF-08.2 Le système permet de réviser sans consulter l'affichage des boîtes.

#### Critères d'acceptation

- EF-08.1 : Un élève a 4 cartes en boîte 1 et 6 cartes en boîte 2 : l'affichage indique 4 et 6.
- EF-08.2 : L'élève lance directement une révision sans ouvrir l'affichage des boîtes : la révision fonctionne.

#### Données impliquées

- consulte la progression de l'élève (D-06).

---

### F-09 — Fixer une date d'examen et recevoir l'alerte

**Acteur(s) :** professeur, élève
**Priorité :** indispensable

#### Description

Le professeur peut fixer la date d'examen lors de l'assignation d'un paquet à un groupe. Si un élève n'a pas vu toutes les cartes au moins une semaine avant cette date, il est prévenu (RM-10). Les détails (qui est prévenu, par quel moyen, ce que « vu » signifie) restent à confirmer (QO-05).

#### Exigences

- EF-09.1 Le professeur peut indiquer une date d'examen lors de l'assignation d'un paquet à un groupe (D-05).
- EF-09.2 Le système prévient un élève qui, 7 jours avant la date d'examen, n'a pas vu toutes les cartes du paquet (RM-10, D-06).
- EF-09.3 Le système n'envoie pas d'alerte à un élève qui a vu toutes les cartes du paquet avant ce délai.

#### Critères d'acceptation

- EF-09.1 : Le professeur assigne un paquet avec la date d'examen du 30/11/2026 : cette date est enregistrée et affichée dans l'assignation.
- EF-09.2 : L'examen est le 30/11. Le 23/11, un élève n'a pas vu 3 cartes sur 40 : une alerte lui est adressée.
- EF-09.3 : L'examen est le 30/11. Le 23/11, un élève a vu les 40 cartes : aucune alerte n'est émise.

#### Données impliquées

- crée une assignation avec date d'examen (D-05) ;
- consulte la progression de l'élève (D-06).

---

### F-10 — Consulter la progression d'un groupe

**Acteur(s) :** professeur
**Priorité :** souhaitable

#### Description

Le professeur pourrait suivre la progression des élèves de ses groupes pour ses paquets, sans accéder au reste de leur profil (RM-13). Ce besoin découle de la discussion sur la vie privée ; son contenu exact reste à confirmer (QO-08).

#### Exigences

- EF-10.1 Le professeur peut consulter la progression des élèves de ses groupes pour les paquets assignés (D-06).
- EF-10.2 Le système ne montre pas au professeur les informations des élèves qui ne sont pas dans ses groupes (RM-13).

#### Critères d'acceptation

- EF-10.1 : Le professeur ouvre un groupe : il voit la progression des élèves pour les paquets assignés.
- EF-10.2 : Un élève est dans le groupe d'un autre professeur uniquement : le premier professeur ne voit pas sa progression.

#### Données impliquées

- consulte la progression (D-06), les groupes (D-02) et les assignations (D-05).

---

### F-11 — Copier le paquet d'un collègue

**Acteur(s) :** professeur
**Priorité :** souhaitable

#### Description

Un professeur peut reprendre le paquet d'un collègue en en faisant une copie. L'original n'est pas touché et le nom de l'auteur d'origine est conservé (RM-14).

#### Exigences

- EF-11.1 Le professeur peut créer une copie du paquet d'un collègue (D-03).
- EF-11.2 Le système laisse l'original inchangé après la copie (RM-14).
- EF-11.3 Le système conserve et affiche le nom de l'auteur d'origine dans la copie (RM-14).

#### Critères d'acceptation

- EF-11.1 : Un professeur copie le paquet « Les animaux » d'un collègue : un nouveau paquet apparaît dans sa liste.
- EF-11.2 : Le professeur modifie une carte de la copie : le paquet du collègue reste identique.
- EF-11.3 : La copie affiche le nom du collègue comme auteur d'origine.

#### Données impliquées

- consulte un paquet (D-03) et ses cartes (D-04) ;
- crée un paquet (D-03) et des cartes (D-04).

---

### F-12 — Corriger les contenus et les comptes

**Acteur(s) :** administrateur
**Priorité :** souhaitable

#### Description

L'administrateur vérifie les paquets des cours et corrige les erreurs techniques. Il ne doit pas accéder aux révisions des élèves ni à leurs données personnelles (RM-13).

#### Exigences

- EF-12.1 L'administrateur peut consulter les paquets et les cartes de tous les cours (D-03, D-04).
- EF-12.2 L'administrateur peut corriger une erreur dans un paquet ou dans une carte (D-03, D-04).
- EF-12.3 Le système n'affiche pas à l'administrateur la progression de révision des élèves (RM-13, D-06).
- EF-12.4 Le système n'affiche pas à l'administrateur les données personnelles des élèves (RM-13).

#### Critères d'acceptation

- EF-12.1 : L'administrateur ouvre le paquet d'un professeur : il voit toutes les cartes.
- EF-12.2 : L'administrateur corrige une faute de frappe sur un verso : la correction est visible par le professeur et par les élèves.
- EF-12.3 : L'administrateur ne dispose d'aucun écran montrant les boîtes ou les réponses d'un élève.
- EF-12.4 : Les données personnelles d'un élève (D-01) ne sont pas affichées dans l'interface de l'administrateur. La liste exacte de ces données est à préciser (QO-08).

#### Données impliquées

- consulte et corrige les paquets (D-03) et les cartes (D-04).

---

## 3.2. Exigences non fonctionnelles

Les valeurs chiffrées marquées « proposition » sont des propositions de l'équipe que la cliente n'a pas encore validées (QO-17).

| ID | Exigence | Vérification |
| --- | --- | --- |
| ENF-01 | L'accès à toute donnée de compte nécessite un identifiant et un mot de passe. | Tentative d'accès à chaque page sans être connecté : redirection vers la connexion dans 100 % des cas. |
| ENF-02 | Chaque rôle n'accède qu'aux données prévues par RM-13. | Test de chaque fonctionnalité avec un compte élève, un compte professeur et un compte administrateur. |
| ENF-03 | Aucun mot de passe n'est stocké en clair dans le système. | Inspection du stockage des comptes : aucun mot de passe lisible. |
| ENF-04 | Le système n'affiche aucune publicité, ne demande aucun abonnement et ne transmet aucune donnée à des tiers. | Parcours de toutes les pages et examen des requêtes sortantes : aucune vers un service tiers. |
| ENF-05 | Le site est utilisable depuis un ordinateur, sans installation, dans les dernières versions de Chrome, Firefox et Edge (proposition). | Exécution du scénario du MVP dans les trois navigateurs. |
| ENF-06 | Le passage d'une carte à la suivante prend moins de 2 secondes pour 95 % des cartes (proposition). | Mesure sur 100 passages de cartes. |
| ENF-07 | Le système fonctionne pour au moins 300 comptes élèves, avec 30 élèves connectés en même temps (proposition). | Test de charge avec 30 sessions simultanées. |
| ENF-08 | Un professeur qui découvre l'outil crée un paquet de 5 cartes en moins de 10 minutes, sans formation (proposition). | Test avec 3 personnes qui n'ont jamais utilisé le site. |

# 4. Contraintes

Indiquez ici les éléments qui sont imposés dans le projet : des contraintes internes ou externes qui limitent ou imposent des choix techniques (ex : choix d'un langage de programmation, intégration à une base de données existante), ou qui auront un impact sur le déroulement du projet (ex : délai, contraintes de confidentialité, ...). Les contraintes peuvent également être réglementaires ou législatives (ex : RGPD, documentation aux normes ISO en vigueur, ...).

Attention : une technologie ne figure ici que si elle est **réellement imposée** par le client ou par l'environnement. Sinon, c'est un choix de conception, qui n'a pas sa place dans le cahier des charges.

# 5. Budget

Quel est le budget (éventuellement en heures de travail) prévu pour ce projet ?

# 6. Livrables et planning

## 6.1. Livrables

Ce qui sera remis au client : application, code source, documentation utilisateur, package installable, ...

## 6.2. Échéances

Les différentes échéances intermédiaires et finales du projet, sous forme d'un calendrier ou d'un diagramme de type Gantt.

## 6.3. Retours vers le client

Les moments prévus pour les démos et les échanges avec le client afin d'obtenir son feedback.

# 7. Validation du projet

Sur quelles bases le client acceptera-t-il la livraison ?

- Qui effectue la validation (recette), et à quel(s) moment(s) (MVP, versions intermédiaires, version finale) ?
- Sur quelle base : (ex : les critères d'acceptation de la section 3, ou une version plus complète définie dans un autre document annexe, ou ...) 
- Comment les anomalies sont-elles signalées et suivies ? Elles doivent citer l'identifiant de l'exigence concernée (ex : EF-01.3).

# 8. Maintenance *(optionnel)*

Qui corrige les anomalies après la livraison, et pendant combien de temps ? Comment le client demande-t-il des évolutions ? Comment cela est-il facturé? 

# 9. Questions ouvertes

Les points qui ne sont pas encore tranchés et qui doivent être clarifiés avec le client. Pour chaque question : à qui la poser, et quelles parties du document seront impactées par la réponse.

Mieux vaut une question ouverte clairement identifiée qu'une supposition présentée comme une exigence.

# 10. Glossaire

Les termes métier et les abréviations utilisés dans le document, avec leur définition.

# Annexes

Maquettes détaillées, exemples de données, schémas, comptes rendus ou transcripts des échanges avec le client, ...
