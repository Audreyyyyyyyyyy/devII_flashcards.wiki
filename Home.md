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

## 2.4. Règles métierun 

## 2.4. Règles métier

RM-01 Le système comporte cinq boîtes. Une carte est revue après 1 jour en boîte 1, 2 jours en boîte 2, 4 jours en boîte 3, 8 jours en boîte 4 et 16 jours en boîte 5.

RM-02 Après avoir retourné une carte, l'élève choisit « je savais », « j'ai hésité » ou « je ne savais pas ». Avec « je savais », la carte avance d'une boîte. Avec « j'ai hésité », elle reste dans sa boîte. Avec « je ne savais pas », elle retourne en boîte 1.

RM-03 Une carte pour laquelle l'élève répond « je savais » en boîte 5 est considérée comme maîtrisée et revue tous les 30 jours. 

RM-04 Un élève reçoit au maximum 20 nouvelles cartes par jour. 

RM-05 Une nouvelle carte est proposée chaque jour jusqu'à ce qu'elle soit apprise. 

RM-06 Lors d'une séance, les cartes à revoir sont proposées avant les nouvelles cartes.

RM-07 C'est le système qui choisit les cartes à réviser, pas l'élève.

RM-08 Quand un élève ne révise pas pendant plusieurs jours, les cartes en retard s'accumulent. Il les retrouve à son retour et reprend là où il en était, sans pénalité. 

RM-09 Pour chaque paquet, le professeur choisit si les cartes se révisent dans un seul sens ou dans les deux sens. Chaque sens a son propre suivi de progression.

RM-10 Si un paquet est assigné à un groupe avec une date d'examen, l'élève qui n'a pas vu toutes les cartes au moins 7 jours avant cette date doit être prévenu.

RM-11 Les comptes sont créés par les professeurs. Il n'y a pas d'inscription libre. Un compte est identifié par le nom et le prénom de la personne, sans matricule.

RM-12 Un groupe correspond à une langue et à un niveau (de A1 à C1). Chaque groupe est suivi par un professeur. Un élève peut appartenir à plusieurs groupes.

RM-13 Un professeur ne voit que les informations qui concernent ses cours. L'administrateur n'a accès ni aux révisions des élèves, ni à leurs données personnelles.

RM-14 Quand un professeur copie le paquet d'un collègue, l'original reste inchangé et le nom de l'auteur d'origine est conservé.

RM-15 Un professeur peut ajouter des cartes à un paquet à tout moment.

*Exemples :*

- *RM-xx : Une période de cours dure 60 minutes.*
- *RM-xx : Un employé a droit à 25 jours de congé par an.*
- *RM-xx : Une réservation peut être annulée sans frais jusqu'à 24h à l'avance.*
- *RM-xx : Les enfants de moins de 12 ans voyagent gratuitement.*

Où placer une règle métier ?

- Si elle concerne **plusieurs fonctionnalités**, elle est décrite ici, avec un identifiant, et les exigences y font référence.
- Si elle ne concerne **qu'une seule fonctionnalité**, elle peut être décrite directement dans les exigences de cette fonctionnalité.

Une règle ne doit jamais être décrite à deux endroits.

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
 | *-* | *-* | *-* |
 | *-* | *-* | *-* |



# 3. Exigences

Une exigence est une condition **précise et vérifiable** que le système doit satisfaire. Elle répond soit à un besoin fonctionnel (ce que le système fait), soit à un autre impératif (la manière dont il fonctionne : performances, fiabilité, ...).


## 3.1. Exigences fonctionnelles

Une fonctionnalité est un service offert à un acteur. Elle est découpée en exigences, chacune précise et testable. Les fonctionnalités et exigences font référence aux règles métier et aux données par leurs identifiants.

### Vue d'ensemble

Ce tableau reprend la liste de toutes les fonctionnalités, avec les intervenants concernés par chacune d'elle

| ID     | Fonctionnalité            | Acteur(s) | Priorité        |
| ------ | ------------------------- | --------- | --------------- |
| *F-01* | *Réserver un rendez-vous* | *Patient* | *Indispensable* |
| *F-02* | *...*                     | *...*     | *...*           |

Priorités : **indispensable**, **souhaitable**, **optionnelle** (si le temps le permet).


### Minimum Viable Product

Le Minimum Viable Product est la première itération du projet : elle doit contenir le minimum de fonctionnalités possibles permettant d'offrir une plus-value au client.  
Ce MVP doit permettre une première démo rapide au client et/ou aux utilisateurs afin de tester si le projet part dans la bonne direction.  Il s'agit en quelque sorte d'un prototype.  

Pour définir le MVP : Listez la ou les fonctionnalités (ID et descriptif court) qui vous paraissent les plus prioritaires en terme de "business value", tout en constituant un produit cohérent bien que minimal.  Justifiez ce choix.  

### F-01 — Nom de la fonctionnalité

**Acteur(s) :** *...* 

**Priorité :** *indispensable / souhaitable / optionnelle*

#### Description

*Exemple : le patient doit pouvoir réserver un rendez-vous, en indiquant le jour et l'heure sélectionnés et en indiquant la raison de ce rendez-vous parmi une liste (première consultation, suivi post-opératoire, consultation de contrôle : voir RM-05). Il doit également indiquer son nom et son adresse e-mail.*

#### Exigences

- *EF-01.1 Le système affiche au patient les créneaux disponibles.*
- *EF-01.2 Le système ne permet pas la réservation moins de deux heures avant le rendez-vous (RM-06).*
- *EF-01.3 Un patient ne peut avoir qu'un seul rendez-vous à venir (RM-07).*
- *EF-01.4 Le patient doit sélectionner un type de rendez-vous pour pouvoir valider la réservation.*
- *EF-01.5 Le patient doit indiquer son nom et son adresse e-mail.*
- *...*

#### Critères d'acceptation

Les critères d'acceptation décrivent comment on vérifiera que les exigences sont satisfaites. Ils serviront lors de la vérification du projet par le client (phase de recette). Chaque critère décrit une situation concrète et le résultat attendu.

**Au minimum un critère par exigence des fonctionnalités indispensables.** Pensez aux cas limites : que se passe-t-il exactement à la frontière d'une règle ?

- *EF-01.2 : L'utilisateur souhaite prendre rendez-vous en urgence, pour le jour même. Il est 10h00. Deux créneaux sont libres : un à 11h00 et un à 17h00. Seul le créneau de 17h00 est réservable par l'utilisateur.*
- *EF-01.3 : Un patient qui a déjà un rendez-vous à venir tente d'en réserver un second : la réservation est refusée, avec un message qui lui indique son rendez-vous existant.*
- *...*

#### Données impliquées

Indique les données du référentiel (section 2.5) utilisées par la fonctionnalité, et l'opération effectuée.

*Exemple : la fonctionnalité F-01 *
- *consulte l'agenda du médecin (D-03) : rendez-vous déjà encodés et indisponibilités ;*
- *crée un rendez-vous (D-02) ;*
- *crée ou met à jour la fiche patient (D-01) : nom et adresse e-mail.*

#### Maquettes

Éventuellement, maquettes des écrans d'encodage ou d'affichage. Elles illustrent le besoin ; elles n'imposent pas le design final, sauf accord explicite du client.

### F-02 — Nom de la fonctionnalité

**Acteur(s) :** **Priorité :**

#### Description

#### Exigences

#### Critères d'acceptation

#### Données impliquées

#### Maquettes

## 3.2. Exigences non fonctionnelles

Les exigences non fonctionnelles précisent la manière dont le système doit fonctionner, en termes de critères de qualité et de performances, indépendamment des fonctionnalités métier. Aspects couverts : sécurité, performance, disponibilité, maintenabilité, ergonomie, accessibilité, compatibilité...

Les exigences non fonctionnelles doivent être précises et vérifiables. Leur formulation doit être non ambiguë et mesurable.

*Exemples d'exigences non fonctionnelles claires :*

- *ENF-xx Le système doit avoir un SLA de 99 % (être disponible 99 % du temps).*
- *ENF-xx Toutes les fonctionnalités du MVP doivent être utilisables avec un lecteur d'écran (utilisateurs non-voyants).*
- *ENF-xx La page d'accueil doit être chargée en moins d'une seconde pour 99 % des requêtes.*
- *ENF-xx Le système doit tourner sur une machine disposant de 2 Go de mémoire vive.*

*Exemples d'exigences non fonctionnelles floues :*

- *ENF-xx Le système doit être rapide et fiable.*
- *ENF-xxLe système doit tourner sur les navigateurs modernes.*

Les exigences non fonctionnelles doivent également pouvoir être vérifiées. Pour chacune, indiquez comment.  Par exemple : 

| ID | Exigence | Vérification |
| --- | --- | --- |
| *ENF-03* | *Page d'accueil chargée en moins d'une seconde* | *Mesure du temps de chargement sur 100 requêtes, avec la connexion du client* |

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
