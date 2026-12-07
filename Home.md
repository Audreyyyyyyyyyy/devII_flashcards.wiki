---

# Cahier des charges — Flashcards de vocabulaire pour école de langues (Carmen López)
> **Note :** les sections Informations générales, 1 (Contexte)  2.1 à 2.3 (Description générale)  et 10 (glossaire) ont été rédigées par Da Silva Marques Lukas.

> Les sections 2.4, 2.5 et quelques modifications de cohérence ont été rédigées par Marchal Brian et corrigé par Claude sonnet 5.5  

> Les sections 3.1 , 3.2 , 5 ont été rédigées par Ravalison Audrey 

> Les sections 4,6,7,8 ont été rédigées par Ngassam Tchoupo Paule 

## Informations générales

**Auteurs du document :** Da Silva Marques Lukas, Marchal Brian, Ravalison Audrey et Ngassam Tchoupo Paule 

**Historique :**

| Version | Date       | Modification         | Usage IA                   |
| ------- | ---------- | -------------------- | -------------------------- |
| V1      | 18/10/2026 | Création du document | Mise en forme/Mise en page et aides pour le 1.3 et 2.3 |

**Validation par le client :** En attente de validation

### Convention d'identification

| Élément                    | Format  | Exemple |
| -------------------------- | ------- | ------- |
| Règle métier               | RM-xx   | RM-01   |
| Donnée                     | D-xx    | D-02    |
| Fonctionnalité             | F-xx    | F-03    |
| Exigence fonctionnelle     | EF-xx.y | EF-03.2 |
| Exigence non fonctionnelle | ENF-xx  | ENF-04  |

## 1. Contexte

### 1.1. Présentation du client

Madame Carmen López est directrice pédagogique de Lingua Viva. Lingua Viva est une école de langues pour adultes située à Namur. Il y a plus ou moins 300 élèves répartis dans une trentaine de groupes, allant du niveau A1 au C1. Les langues enseignées sont l'anglais, l'espagnol, le néerlandais, l'italien et l'allemand. Il y a 12 professeurs au total. Carmen López est aussi professeure d'espagnol à côté de sa fonction de directrice pédagogique.

### 1.2. Présentation du projet

Ceux qui sont concernés sont les élèves, les professeurs, Carmen López et les auteurs du cahier des charges. Les élèves reçoivent actuellement des fiches en papier dans une boîte de Leitner. Le problème, c'est que ceux-ci n'étudient pas, les laissent dans un tiroir ou même les perdent. L'autre problème est que chaque élève a une boîte, ce qui devient vite encombrant, et chaque professeur doit gérer une dizaine de boîtes par classe. La boîte est comme un carnet d'entraînement personnel. Lorsqu'ils revoient les mots ensemble en classe, ils ont oublié la moitié des mots qu'ils devaient apprendre. Les applications actuelles ne conviennent pas, car celles-ci sont remplies de publicités et d'abonnements, et elles revendent aussi les données personnelles pour de la publicité.

### 1.3. Objectifs du projet

1. **Améliorer la mémorisation du vocabulaire sur la durée.** Un mot est considéré comme retenu lorsque l'élève le reconnaît sans hésiter plusieurs mois après l'avoir vu en classe. L'objectif est qu'au moins 80 % des mots vus en classe soient reconnus sans hésitation 3 mois plus tard, mesuré à partir des réponses des élèves lors de leurs révisions.
2. L'application permettra de réviser de manière à muscler sa mémoire. L'application offrira des intervalles espacés pour que l'élève retienne.
3. Les élèves et les professeurs n'ont plus de boîtes à transporter, tout est dans l'application.
4. Si l'élève oublie de revoir ses cartes, l'application le lui rappellera pour qu'il révise.
5. L'application n'aura aucune publicité. Elle sera propre et personnalisée pour l'école, pour chaque professeur et pour chaque élève.

## 2. Description générale

### 2.1. Vue d'ensemble du produit et de son environnement

Application pour apprendre le vocabulaire en flashcards. Ils vont l'utiliser chez eux sur leur ordinateur, pas encore sur le téléphone. La liste des élèves, des professeurs et des groupes existe dans un fichier Excel qu'on doit reprendre. Aucun lien avec le site, qui ne sert que de vitrine. Et les élèves seront prévenus par e-mail.

### 2.2. Profils utilisateurs

- **Élève :** il se connectera à l'application et recevra ses cartes du jour pour faire évoluer son vocabulaire. Il aura une progression personnalisée, à son rythme.
- **Professeur :** il aura accès à la progression de l'élève, mais ne pourra voir ni la durée ni l'heure des révisions. Il pourra seulement voir la progression de l'élève, et uniquement si celui-ci accepte de la partager.
- **Administrateur :** c'est Mme López elle-même, avec peut-être un collègue si elle est débordée. Il crée les comptes des élèves et des professeurs, gère les groupes et importe les fichiers Excel ; elle insiste sur ce point, car sans import, les collègues ne suivront pas. Il ne corrige pas les cartes : chaque professeur corrige les siennes.

### 2.3. Périmètre

**Inclus :**

- La révision du vocabulaire par les élèves, sur ordinateur, sous forme de flashcards selon le principe de la répétition espacée (boîtes de Leitner).
- La création, la modification et le retrait de cartes par les professeurs, ainsi que l'assignation d'un paquet de cartes à un groupe avec la date de l'examen.
- L'avertissement par e-mail de l'élève qui n'a pas vu toutes les cartes d'un paquet au moins une semaine avant l'examen.
- La consultation par le professeur de la progression de ses élèves (pourcentage de cartes maîtrisées par élève, cartes ratées par l'ensemble du groupe), uniquement si l'élève accepte de la partager.
- La gestion des comptes des élèves et des professeurs et des groupes par l'administrateur, dont l'import des fichiers Excel existants.

**Exclu :**

- L'utilisation sur téléphone (pas prévue pour l'instant).
- Les QCM ou toute évaluation notée : l'élève s'auto-évalue.
- La gamification (badges, médailles, classements).
- La publicité, les abonnements et la revente de données.
- Le suivi de l'heure et de la durée des révisions.
- Tout lien avec le site web vitrine de l'école.
- La correction des cartes par l'administrateur : chaque professeur gère ses propres cartes.


## 2.4. Règles métier


- *RM-01 : Un groupe correspond à une langue (espagnol, anglais, néerlandais, italien ou allemand) et à un niveau (A1 à C1). Chaque professeur a ses propres groupes.*
- *RM-02 : Un élève peut appartenir à plusieurs groupes.*
- *RM-03 : Il n’y a pas d’inscription libre : les comptes sont créés par l’administrateur*
- *RM-04 : Le système utilise 5 boîtes de Leitner. Les cartes d'une boîte sont revues après 1, 2, 4, 8 et 16 jours (boîtes 1 à 5).*
- *RM-05 : Une carte réussie en boîte 5 est maîtrisée et revue tous les 30 jours.*
- *RM-06 :  L'élève ne choisit pas les cartes à réviser : le système les propose. Les cartes à revoir passent avant les nouvelles. Une nouvelle carte revient chaque jour jusqu'à ce qu'elle soit dans la boite 2.*
- *RM-07 : Pendant la révision, les cartes ne sont pas triées par thème, elles sont mélangées.*
- *RM-08 : Un élève reçoit au maximum 20 nouvelles cartes par jour.*
- *RM-09 : Si l'élève ne révise pas pendant plusieurs jours, les cartes en retard s'accumulent. Il les retrouve à son retour, sans pénalité.*
- *RM-10 : Le professeur choisit, par paquet, si les cartes se révisent dans un sens ou dans les deux. Chaque sens a son propre suivi de progression.*
- *RM-11 : L'élève s'auto-évalue : il n'y a ni QCM ni vérification de ses réponses.*
- *RM-12 : Le professeur assigne un paquet à un groupe avec une date d'examen. Si un élève n'a pas vu toutes les cartes au moins une semaine avant cette date, le système doit le prévenir.*
- *RM-13 : Le professeur peut ajouter et retirer des cartes de ses paquets quand il le souhaite, et garde le contrôle de ses paquets.*
- *RM-14 : Un professeur peut copier le paquet d'un collègue. L'original n'est pas modifié et le nom de l'auteur d'origine est conservé.*
- *RM-15 : Le professeur ne voit que les informations liées à son cours. L'administrateur a accès aux cours et aux profils pour corriger les erreurs, mais jamais aux données personnelles ni au détail des révisions des élèves.*
- *RM-16 : Le professeur voit, par élève, le pourcentage de cartes maîtrisées et, par groupe, les cartes que tout le monde rate. Il ne voit jamais l'heure ni la durée des révisions. L'élève doit accepter de partager sa progression avec son professeur.*
- *RM-17 : L'élève peut consulter ses boîtes s'il le souhaite, mais ce n'est pas obligatoire.*
- *RM-18 : Après avoir retourné une carte, l’élève choisit « je savais », « j’ai hésité » ou « je ne savais pas ». C’est le système qui déplace la carte :
« je savais » la fait avancer d’une boîte. Réussie en boîte 5, elle devient maîtrisée (voir RM-05) ;
« j’ai hésité » la laisse dans sa boîte ;
« je ne savais pas » la renvoie en boîte 1.*

## 2.5. Données



***D-01 éleve *** *Contenu : nom, prénom, identifiant, mot de passe, groupe, statut. 
 | *Opération* | *Acteur* | *Fonctionnalité* |
 | --- | --- | --- |
 | *Créer* | *Admin* | *F-02* |
 | *Consulter* | *Eleve, professeur, admin* | *F-01/F-04/F-12* |
 

***D-02 professeur***  *Contenu : nom, prénom, identifiant, mot de passe, groupe, statut.  
 | *Opération* | *Acteur* | *Fonctionnalité* |
 | --- | --- | --- |
 | *Créer* | *Admin* | *F-xx* |
 | *Consulter* | *professeur, admin* | *F-01* |


***D-03 groupe***  *Contenu : langue, niveau, professeur, élèves.  
 | *Opération* | *Acteur* | *Fonctionnalité* |
 | --- | --- | --- |
 | *Créer* | *Admin* | *F-03/F-04* |
 | *Consulter* | *professeur, admin* | *F-* |
 | *Modifier* | *admin* | *F-04* |
 | *-* | *-* | *-* |


***D-04 Paquet***  *Contenu : nom, langue, sens de révision (un sens ou deux, RM-10), auteur d'origine (conservé en cas de copie, RM-14), cartes (D-05).
 | *Opération* | *Acteur* | *Fonctionnalité* |
 | --- | --- | --- |
 | *Créer* | *Professeur* | *F-05* |
 | *Consulter* | *Elève, professeur, admin* | *F-xx* |
 | *Copier* | *Professeur* | *F-11* |
 | *Modifier* | *Professeur* | *F-05* |


***D-05 Carte***  *Contenu : recto, verso, thème, traduction Origine : fichier Excel (colonnes mot, traduction, exemple, thème) ou saisie à la main. Conservation : à définir.
 | *Opération* | *Acteur* | *Fonctionnalité* |
 | --- | --- | --- |
 | *Créer* | *Professeur* | *F-05* |
 | *Consulter* | *Elève, professeur, admin* | *F-xx* |
 | *Retirer* | *Professeur* | *F-xx* |
 | *Modifier* | *Professeur* | *F-05* |



# 3. Exigences

| ID | Fonctionnalité | Acteur(s) | Priorité |
| --- | --- | --- | --- |
| F-01 | Se connecter | Tous | Indispensable |
| F-02 | Gérer les comptes élèves | administrateur | Indispensable |
| F-03 | Importer les élèves et les groupes depuis un fichier | administrateur| Indispensable |
| F-04 | Gérer les groupes | administrateur| Indispensable |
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

**Justification.** Ces six fonctionnalités forment la chaîne complète du service : un administrateur crée un compte, un groupe et un paquet, l'assigne, puis l'élève révise avec les boîtes de Leitner. C'est le cœur du besoin exprimé par la cliente (révision par répétition espacée), et cela permet une démo complète. Le MVP est rapide à développer car il n'inclut ni l'alerte d'examen (F-09), ni l'import (F-03), ni la consultation de progression (F-08, F-10), ni la copie de paquet (F-11), ni l'administration (F-12). La cliente pourra vérifier très tôt si les règles de révision (RM-04 à RM-09/RM-10/RM-18) répondent à ce qu'elle attend.

---


### F-01 — Se connecter

**Acteur(s) :** tous (élève, professeur, administrateur)
**Priorité :** indispensable

#### Description

Un utilisateur doit pouvoir accéder à ses fonctions personnelles en s'identifiant avec son compte et son mot de passe. Chaque utilisateur ne voit que ce que son rôle lui permet de voir.

#### Exigences

- EF-01.1 Le système permet à un utilisateur de se connecter avec son identifiant et son mot de passe (D-01/D-02).
- EF-01.2 Le système refuse la connexion si l'identifiant ou le mot de passe est incorrect.
- EF-01.3 Le système n'affiche à l'utilisateur que les fonctionnalités liées à son rôle (RM-15).
- EF-01.4 Le système permet à l'utilisateur de se déconnecter.

#### Critères d'acceptation

- EF-01.1 : Un élève avec un compte valide saisit son identifiant et son mot de passe corrects : il accède à sa page d'accueil.
- EF-01.2 : Un utilisateur saisit un mot de passe erroné : la connexion est refusée et un message d'erreur s'affiche, sans indiquer lequel des deux champs est faux.
- EF-01.3 : Un élève connecté ne voit aucune fonction de création de paquet ni de gestion de comptes.
- EF-01.4 : Après déconnexion, un retour à la page précédente ne donne plus accès aux données du compte.

#### Données impliquées

- consulte le compte utilisateur (D-01/d-02) pour vérifier l'identifiant, le mot de passe et le rôle.

#### Maquettes

[à compléter]

---

### F-02 — Gérer les comptes élèves

**Acteur(s) :** administrateur
**Priorité :** indispensable

#### Description

L'administrateur crée les comptes des élèves, car il n'y a pas d'inscription libre (RM-03). Il peut aussi désactiver un compte, par exemple quand un élève quitte l'école.

#### Exigences

- EF-02.1 L'administrateur peut créer un compte élève en indiquant son nom et son prénom (D-01, RM-03).
- EF-02.2 Le système refuse la création d'un compte si le nom ou le prénom est vide.
- EF-02.3 L'administrateur peut désactiver le compte d'un élève de l'un des groupes (D-01).
- EF-02.4 Le système refuse la connexion à un compte désactivé.

#### Critères d'acceptation

- EF-02.1 : L'administrateur crée le compte « Dupont Marie » : le compte apparaît dans la liste des élèves.
- EF-02.2 : L'administrateur valide le formulaire avec le prénom vide : le compte n'est pas créé et un message indique le champ manquant.
- EF-02.3 : L'administrateur désactive le compte d'un élève de son groupe : le compte est marqué comme désactivé et reste dans l'historique du groupe.
- EF-02.4 : Un élève dont le compte est désactivé tente de se connecter : la connexion est refusée.



#### Maquettes

[à compléter]

---

### F-03 — Importer les élèves et les groupes depuis un fichier

**Acteur(s) :** administrateur
**Priorité :** souhaitable

#### Description

L'école possède déjà un fichier Excel avec les noms des élèves et leurs groupes. L' administrateur pourrait reprendre ces informations au lieu de les saisir une à une. La faisabilité et la structure du fichier ne sont pas encore connues (QO-12).

#### Exigences

- EF-03.1 L'administrateur peut fournir au système un fichier contenant des élèves et leurs groupes (D-01, D-03).
- EF-03.2 Le système crée les comptes et les groupes décrits dans le fichier.
- EF-03.3 Le système signale a administrateur les lignes du fichier qui n'ont pas pu être reprises.

#### Critères d'acceptation

- EF-03.2 : Un fichier de 10 élèves valides est fourni : les 10 comptes sont créés et rattachés à leur groupe.
- EF-03.3 : Un fichier contenant une ligne sans prénom est fourni : cette ligne est signalée et les autres lignes sont reprises.

#### Données impliquées

- crée des comptes utilisateurs (D-01/D-02) et des groupes (D-03).

---

### F-04 — Gérer les groupes

**Acteur(s) :** administrateur
**Priorité :** indispensable

#### Description

L'administrateur crée ses groupes (une langue et un niveau) et y ajoute ses élèves. Un élève peut appartenir à plusieurs groupes (RM-01/RM-02).

#### Exigences

- EF-04.1 L'administrateur peut créer un groupe en indiquant une langue et un niveau de A1 à C1 (D-03, RM-01/RM-02).
- EF-04.2 L'administrateur peut ajouter un élève à un des groupes.
- EF-04.3 L'administrateur peut retirer un élève d'un des groupes.
- EF-04.4 Le système permet qu'un même élève appartienne à plusieurs groupes (RM-01/RM-02).
- EF-04.5 Le système n'affiche au professeur que les groupes dont il est responsable (RM-15).

#### Critères d'acceptation

- EF-04.1 : L'administrateur crée le groupe « Espagnol B1 » : il apparaît dans sa liste de groupes.
- EF-04.2 : L'administrateur ajoute l'élève « Dupont Marie » au groupe « Espagnol B1 » : elle apparaît dans la liste des membres.
- EF-04.3 : L'administrateur retire un élève du groupe : l'élève n'apparaît plus dans la liste des membres.
- EF-04.4 : L'élève « Dupont Marie » est ajoutée à « Espagnol B1 » (lundi) puis à « Italien A2 » (jeudi) : elle figure dans les deux groupes.
- EF-04.5 : Deux professeurs ont chacun un groupe : chacun ne voit que son propre groupe.

#### Données impliquées

- crée et modifie un groupe (D-03) ;
- consulte les comptes élèves (D-01).

---

### F-05 — Gérer les paquets et les cartes

**Acteur(s) :** professeur
**Priorité :** indispensable

#### Description

Le professeur crée des paquets de cartes pour sa langue. Chaque carte contient un mot ou une expression d'un côté, sa traduction de l'autre, et éventuellement une phrase d'exemple. Le professeur choisit, par paquet, si la révision se fait dans un sens ou dans les deux (RM-10). Il peut ajouter des cartes quand il le souhaite (RM-13), corriger une carte, ou en retirer une.

#### Exigences

- EF-05.1 Le professeur peut créer un paquet en indiquant un nom et une langue (D-04).
- EF-05.2 Le professeur peut choisir, pour un paquet, une révision dans un seul sens ou dans les deux sens (RM-10).
- EF-05.3 Le professeur peut ajouter une carte à un paquet en indiquant un recto et un verso (D-05).
- EF-05.4 Le professeur peut ajouter une phrase d'exemple facultative à une carte (D-05).
- EF-05.5 Le professeur peut ajouter une carte à un paquet à tout moment (RM-13).
- EF-05.6 Le professeur peut modifier le contenu d'une carte (D-05).
- EF-05.7 Le professeur peut retirer une carte d'un paquet (D-05). Les conséquences sur la progression des élèves sont à définir (QO-06).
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

- crée, modifie et consulte un paquet (D-04) ;
- ajoute, modifie, consulte et retire une carte (D-05).

#### Maquettes

[à compléter]

---

### F-06 — Assigner un paquet à un groupe

**Acteur(s) :** professeur
**Priorité :** indispensable

#### Description

Le professeur assigne un de ses paquets à l'un de ses groupes. Les élèves du groupe peuvent alors réviser les cartes de ce paquet.

#### Exigences

- EF-06.1 Le professeur peut assigner un paquet à un groupe dont il est responsable (D-04).
- EF-06.2 Le système rend les cartes du paquet disponibles à la révision pour chaque élève du groupe.
- EF-06.3 Le système rend une carte ajoutée à un paquet déjà assigné disponible pour les élèves du groupe.

#### Critères d'acceptation

- EF-06.1 : Le professeur assigne « Les animaux » à « Espagnol B1 » : l'assignation apparaît dans le détail du groupe.
- EF-06.2 : Après l'assignation, un élève du groupe se connecte : les cartes du paquet lui sont proposées à la révision.
- EF-06.3 : Le professeur ajoute une carte au paquet déjà assigné : l'élève la voit apparaître comme nouvelle carte lors de sa prochaine révision.

#### Données impliquées

- consulte le paquet (D-04) et le groupe (D-03).

---

### F-07 — Réviser les cartes du jour

**Acteur(s) :** élève
**Priorité :** indispensable

#### Description

L'élève se connecte et révise les cartes que le système lui propose. Il retourne la carte, indique s'il la connaissait, et le système déplace la carte dans les boîtes selon les règles de la répétition espacée. L'élève ne choisit pas les cartes (RM-06).

#### Exigences

- EF-07.1 Le système propose à l'élève les cartes dont la date de révision est atteinte (RM-04, D-07).
- EF-07.2 Le système propose les cartes à revoir avant les nouvelles cartes (RM-06).
- EF-07.3 Le système ne propose pas plus de 20 nouvelles cartes par jour à un élève (RM-08).
- EF-07.4 Le système propose chaque jour une nouvelle carte tant qu'elle n'est pas apprise (RM-06).
- EF-07.5 Le système affiche d'abord le recto de la carte (D-05).
- EF-07.6 L'élève peut retourner la carte pour afficher le verso.
- EF-07.7 Après avoir retourné la carte, l'élève peut choisir « je savais », « j'ai hésité » ou « je ne savais pas » (RM-18).
- EF-07.8 Le système déplace la carte dans les boîtes selon la réponse de l'élève (RM-18, D-07).
- EF-07.9 Le système fixe la date de prochaine révision selon la boîte de la carte (RM-04/RM-05).
- EF-07.10 Pour un paquet à deux sens, le système suit la progression de chaque sens séparément (RM-10).
- EF-07.11 Le système conserve les cartes en retard et les propose à l'élève à son retour (RM-09).
- EF-07.12 Le système ne permet pas à l'élève de choisir lui-même les cartes à réviser (RM-06).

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

- EF-08.1 L'élève peut afficher, pour un paquet, le nombre de cartes dans chaque boîte (D-07).
- EF-08.2 Le système permet de réviser sans consulter l'affichage des boîtes.

#### Critères d'acceptation

- EF-08.1 : Un élève a 4 cartes en boîte 1 et 6 cartes en boîte 2 : l'affichage indique 4 et 6.
- EF-08.2 : L'élève lance directement une révision sans ouvrir l'affichage des boîtes : la révision fonctionne.

#### Données impliquées

- consulte la progression de l'élève (D-07).

---

### F-09 — Fixer une date d'examen et recevoir l'alerte

**Acteur(s) :** professeur, élève
**Priorité :** indispensable

#### Description

Le professeur peut fixer la date d'examen lors de l'assignation d'un paquet à un groupe. Si un élève n'a pas vu toutes les cartes au moins une semaine avant cette date, il est prévenu (RM-12). Les détails (qui est prévenu, par quel moyen, ce que « vu » signifie) restent à confirmer (QO-05).

#### Exigences

- EF-09.1 Le professeur peut indiquer une date d'examen lors de l'assignation d'un paquet à un groupe (D-06).
- EF-09.2 Le système prévient un élève qui, 7 jours avant la date d'examen, n'a pas vu toutes les cartes du paquet (RM-12, D-07).
- EF-09.3 Le système n'envoie pas d'alerte à un élève qui a vu toutes les cartes du paquet avant ce délai.

#### Critères d'acceptation

- EF-09.1 : Le professeur assigne un paquet avec la date d'examen du 30/11/2026 : cette date est enregistrée et affichée dans l'assignation.
- EF-09.2 : L'examen est le 30/11. Le 23/11, un élève n'a pas vu 3 cartes sur 40 : une alerte lui est adressée.
- EF-09.3 : L'examen est le 30/11. Le 23/11, un élève a vu les 40 cartes : aucune alerte n'est émise.

#### Données impliquées

- crée une assignation avec date d'examen (D-06) ;
- consulte la progression de l'élève (D-07).

---

### F-10 — Consulter la progression d'un groupe

**Acteur(s) :** professeur
**Priorité :** souhaitable

#### Description

Le professeur pourrait suivre la progression des élèves de ses groupes pour ses paquets, sans accéder au reste de leur profil (RM-15). Ce besoin découle de la discussion sur la vie privée ; son contenu exact reste à confirmer (QO-08).

#### Exigences

- EF-10.1 Le professeur peut consulter la progression des élèves de ses groupes pour les paquets assignés (D-07).
- EF-10.2 Le système ne montre pas au professeur les informations des élèves qui ne sont pas dans ses groupes (RM-15/RM-16).

#### Critères d'acceptation

- EF-10.1 : Le professeur ouvre un groupe : il voit la progression des élèves pour les paquets assignés.
- EF-10.2 : Un élève est dans le groupe d'un autre professeur uniquement : le premier professeur ne voit pas sa progression.

#### Données impliquées

- consulte la progression (D-07), les groupes (D-03) et les assignations (D-06).

---

### F-11 — Copier le paquet d'un collègue

**Acteur(s) :** professeur
**Priorité :** souhaitable

#### Description

Un professeur peut reprendre le paquet d'un collègue en en faisant une copie. L'original n'est pas touché et le nom de l'auteur d'origine est conservé (RM-14).

#### Exigences

- EF-11.1 Le professeur peut créer une copie du paquet d'un collègue (D-04).
- EF-11.2 Le système laisse l'original inchangé après la copie (RM-14).
- EF-11.3 Le système conserve et affiche le nom de l'auteur d'origine dans la copie (RM-14).

#### Critères d'acceptation

- EF-11.1 : Un professeur copie le paquet « Les animaux » d'un collègue : un nouveau paquet apparaît dans sa liste.
- EF-11.2 : Le professeur modifie une carte de la copie : le paquet du collègue reste identique.
- EF-11.3 : La copie affiche le nom du collègue comme auteur d'origine.

#### Données impliquées

- consulte un paquet (D-04) et ses cartes (D-05) ;
- crée un paquet (D-04) et des cartes (D-05).

---

### F-12 — Corriger les contenus et les comptes

**Acteur(s) :** administrateur
**Priorité :** souhaitable

#### Description

L'administrateur vérifie les paquets des cours et corrige les erreurs techniques. Il ne doit pas accéder aux révisions des élèves ni à leurs données personnelles (RM-15).

#### Exigences

- EF-12.1 L'administrateur peut consulter les paquets et les cartes de tous les cours (D-04, D-05).
- EF-12.2 L'administrateur peut corriger une erreur dans un paquet ou dans une carte (D-04, D-05).
- EF-12.3 Le système n'affiche pas à l'administrateur la progression de révision des élèves (RM-15, D-07).
- EF-12.4 Le système n'affiche pas à l'administrateur les données personnelles des élèves (RM-15).

#### Critères d'acceptation

- EF-12.1 : L'administrateur ouvre le paquet d'un professeur : il voit toutes les cartes.
- EF-12.2 : L'administrateur corrige une faute de frappe sur un verso : la correction est visible par le professeur et par les élèves.
- EF-12.3 : L'administrateur ne dispose d'aucun écran montrant les boîtes ou les réponses d'un élève.
- EF-12.4 : Les données personnelles d'un élève (D-01) ne sont pas affichées dans l'interface de l'administrateur. La liste exacte de ces données est à préciser (QO-08).

#### Données impliquées

- consulte et corrige les paquets (D-04) et les cartes (D-05).

---
## 3.2. Exigences non fonctionnelles

Les valeurs chiffrées marquées « proposition » sont des propositions de l'équipe que la cliente n'a pas encore validées (QO-17).

| ID | Exigence | Vérification |
| --- | --- | --- |
| ENF-01 | L'accès à toute donnée de compte nécessite un identifiant et un mot de passe. | Tentative d'accès à chaque page sans être connecté : redirection vers la connexion dans 100 % des cas. |
| ENF-02 | Chaque rôle n'accède qu'aux données prévues par RM-15. | Test de chaque fonctionnalité avec un compte élève, un compte professeur et un compte administrateur. |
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

Le projet est réalisé par des étudiants dans le cadre du cours Développement informatique II. Aucune facturation n'est prévue entre l'équipe et l'école.

La cliente ne connaît pas le budget exact de l'école, mais précise que celle-ci ne peut pas se permettre d'abonnements coûteux ni de licences par élève.

Le nombre d'heures de travail de l'équipe n'est pas encore déterminé .

# 6. Livrables et planning

## 6.1. Livrables

Seront remis au client :
 
| # | Livrable | Description |
|---|---|---|
| L1 | Cahier des charges validé | Le présent document, approuvé par le client |
| L2 | Maquettes | Aperçu des écrans principaux avant développement |
| L3 | MVP | Première version utilisable : création de fiches, révision avec répétition espacée |
| L4 | Application finale | Version complète, installable ou accessible en ligne **[à confirmer]** |
| L5 | Guide utilisateur | Document simple pour les élèves et les professeurs |

## 6.2. Échéances

Planning en semaines du quadrimestre :
 
| Semaine | Jalon |
|---|---|
| S1 – S3 | Analyse, rédaction et validation du cahier des charges (L1) |
| S4 – S5 | Conception et maquettes (L2) |
| S6 – S8 | Développement du MVP |
| **S8** | **Livraison du MVP (L3)** |
| S9 – S11 | Fonctionnalités complémentaires, tests |
| S12 | Corrections finales, documentation (L5, L6, L7) |
| **S13** | **Livraison finale (L4)** |
 

## 6.3. Retours vers le client

| Moment | Objet | Format |
|---|---|---|
| Fin S3 | Validation du cahier des charges | Échange écrit / réunion |
| Fin S5 | Présentation des maquettes | Démo + retours du client |
| S8 | Démo du MVP | Démo + test par le client |
| S11 | Démo de la version quasi finale | Démo + liste de corrections |
| S13 | Remise finale | Démo + recette (section 7) |
 
Entre ces moments, le client peut être contacté pour des questions ponctuelles

# 7. Validation du projet

**Qui valide ?** le directrice**, éventuellement accompagné de quelques professeurs ou élèves testeurs.
 
**Quand ?**
 
- **MVP (S8)** : validation des fonctionnalités essentielles.
- **Version intermédiaire (S11)** : validation partielle, liste de corrections.
- **Version finale (S13)** : recette complète.
**Sur quelle base ?** Les critères d'acceptation définis pour chaque exigence en section 3 du présent document. Une exigence est acceptée lorsque tous ses critères sont vérifiés lors de la démo.
 
**Signalement des anomalies :** chaque anomalie est notée dans un tableau partagé (ou via les *issues* du dépôt Git),


# 8. Maintenance *(optionnel)*

A voir, réponse pas claire  

# 9. Questions ouvertes

| # | Question | À qui | Sections impactées |
|---|---|---|---|
| Q1 | L'école peut-elle prendre en charge d'éventuels petits frais (hébergement en ligne) ou faut-il une solution 100 % gratuite ? | Client | 5, 6.1 |
| Q3 | Souhaitez-vous que quelqu'un s'occupe de l'application après la fin du projet ? | Client | 8 |
| Q3 | Combien d'heures chaque membre doit-il consacrer au projet ? | Professeur | 5 |

## 10. Glossaire

| Terme | Définition |
| --- | --- |
| Boîte de Leitner | Système de révision où une carte avance de boîte en boîte quand elle est connue. Plus la boîte est élevée, plus la carte est revue rarement. |
| Carte (flashcard) | Fiche avec un recto (mot ou expression), un verso (traduction) et éventuellement une phrase d'exemple. |
| Paquet | Ensemble de cartes créé par un professeur. |
| Groupe | Ensemble d'élèves qui suivent la même langue au même niveau. |
| Répétition espacée | Méthode qui fait revoir une information à des intervalles de plus en plus longs pour mieux la mémoriser. |
| Carte maîtrisée | Carte réussie en boîte 5, revue tous les 30 jours (RM-05). |
| Carte en retard | Carte dont la date de révision est dépassée parce que l'élève n'a pas révisé. |
| Gamification | Utilisation d'éléments de jeu (badges, médailles, classements) dans un outil. Exclue du projet. |
| CECRL niveaux A1 à C1 | Niveaux de maîtrise d'une langue, de débutant (A1) à avancé (C1). |
| MVP | Minimum Viable Product : première version minimale mais utile du produit. |
| RGPD | Règlement général sur la protection des données. |
| Recette | Phase de test et de validation du produit par le client. |
| Critère d'acceptation | Condition concrète qui permet de vérifier qu'une exigence est satisfaite. |
# Annexes

https://oui.ephec.be/channels/e47dabbb-dcc2-43d5-8ec4-5544d455ea23
@Mme Carmen López
