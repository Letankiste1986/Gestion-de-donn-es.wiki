# Rapport de stage
 
**Développeur web : frontend et backend**
 
Gérard Liam
 
| | |
|---|---|
| **École** | Ephec |
| **Formation** | 3 ème année, bachelier en technologies de l'informatique |
| **Entreprise** | Apik |
| **Période** | 29:09/2026 – 08/01/2027 |
| **Maître de stage** | Jenny |
| **Enseignant référent** | Arnaud Dewulf |
| **Année académique** | 2026–2027 |
 
---
 
## Remerciements
 
 
Je tiens tout d'abord à remercier Jenny, ma maître de stage au sein d'Apik, pour son dévouement, ses conseils sa sympathie et sa bonne humeur. Cela m'a aidé a m'intégrer pleinement au sein de l'équipe et a ne pas me sentir perdu en arrivant dans ce nouveau monde.

Je tiens également a remercier chaleureusement Jean-Denis Schampaert, sans qui ce stage n'aurait pas été possible.
 
Je remercie également le reste de l'équipe Apik pour leur gentillesse et pour les bons moments passés ensemble.
 
Mes remerciements vont aussi à monsieur Arnaud Dewulf, mon enseignant référent, pour son suivi et ses retours, ainsi qu'à l'ensemble de l'équipe pédagogique de l'Ephec, et notamment madame Marie-Noël Vrooman qui a su m'aiguiller dans la recherche de ce stage.
 
 
---
 
## Table des matières
 
1. [Introduction](#1-introduction)
2. [Présentation de l'entreprise](#2-présentation-de-lentreprise)
3. [Vue d'ensemble des tâches](#3-vue-densemble-des-tâches)
4. [Les tâches qui m'ont pris le plus de temps](#4-les-tâches-qui-mont-pris-le-plus-de-temps)
5. [Conclusion](#5-conclusion)
 
---
 
## 1. Introduction
 
> *Consigne : environ 1 page. Situe le stage, puis pose tes attentes. La conclusion y répondra point par point.*
 
Dans le cadre de mon bachelier en technologies de l'informatique, j'ai effectué un stage de 15 semaines au sein d'Apik, du 29 septembre 2026 au 08 janvier 2027. J'y ai occupé le poste de développeur dans le département backend.
 
J'ai choisi cette entreprise pour plusieurs raisons : 

- Je recherchais a développer mes compétences dans le développement web, que ce soit au niveau du frontend ou du backend.
- J'ai déja eu l'occasion d'effectuer un stage de découverte chez Apik au cours de l'été 2025. J'y avais suivi Jean-Denis, l'administrateur de la société, dans sont quotidien afin de comprendre le fonctionnement d'une entreprise de développement. Cela m'a permis de comprendre comment était le workflow et l'importance de séparer un projet en taches individuelles plus courtes pour être plus efficace. J'avais également eu l'occasion d'effectuer un test donné a chaque stagiaire afin d'évaluer ces compétences, que j'avais réussi.
 
### 1.1 Ce que j'attendais de ce stage

Avant de commencer, je m'étais fixé les attentes suivantes :

1. **Découvrir le fonctionnement d'une entreprise du secteur web :** comprendre comment une agence s'organise au quotidien et comment un projet avance, de la demande à la livraison.
2. **Mettre en pratique et approfondir mes compétences techniques :** appliquer les acquis de ma formation à des projets réels et apprendre à utiliser de nouveaux outils professionnels.
3. **Gagner en autonomie :** me voir confier des tâches de plus en plus complexes, jusqu'à pouvoir mener un développement par moi-même.
4. **Préciser mon projet professionnel :** vérifier si le métier de développeur backend me correspond et dans quel type d'entreprise j'aimerais évoluer.
 
### 1.2 Plan du rapport
 
Je présente d'abord l'entreprise (section 2), puis l'ensemble des tâches réalisées (section 3). Je détaille ensuite celles qui m'ont pris le plus de temps (section 4), avant de revenir sur mes attentes de départ en conclusion (section 5).
 
---
 
## 2. Présentation de l'entreprise
 
> *Consigne : 1 à 2 pages au total. Reformule avec tes mots plutôt que de copier le site de l'entreprise, et cite tes sources.*
 
### 2.1 Carte d'identité
 
| | |
|---|---|
| **Nom** | Apik |
| **Secteur** | Développement de sites web et d'e-commerces |
| **Création** | crée en 2021 par Jean-Denis Schampaert et son associé Bastien|
| **Implantation** | Lasne |
| **Effectif** | 11 |
| **Produits/services** | propose des solutions web complexes (e-commerce, modules de facturation,...) |
| **Clients** | particuliers |
 
### 2.2 Activité et fonctionnement
 
> *Consigne : que fait l'entreprise, pour qui, et comment se déroule le travail, de la demande du client au résultat ?*
 
   Fondée en mars 2021, Apik est une agence digitale établie à Lasne. Elle est spécialisée dans la conception de sites web mais évolue désormais vers la conception de solutions digitales plus complexes comme des e-commerce ou des modules de facturation. Apik travaille avec Pimcore, un logiciel qui aide les entreprises à gérer leurs contenus et leurs données produits. L'agence est d'ailleurs partenaire « Silver » de Pimcore. Parmi ses références figurent Les Schtroumpfs et le Donneur de Sang de la Croix-Rouge de Belgique. Avec 11 salariés, Apik reste une petite structure, qui met en avant la proximité et la confiance avec ses clients.

Avant d'aller plus loin, je souhaite m'attarder quelques instants sur le mode de fonctionnement d'Apik en matière de développement web. Apik étant une PME (petite ou moyenne entreprise), elle peut difficilement se permettre de développer une solution entièrement sur mesure pour chaque client. Cela impliquerait de repartir de zéro à chaque projet, ce qui ferait fortement grimper les prix. Or, des coûts de développement trop élevés attireraient moins de clients, et il deviendrait difficile pour Apik de rester compétitive.

L'entreprise a donc opté pour un modèle économique plus avantageux, tant pour elle que pour ses clients : le développement modulaire. Concrètement, un produit web est composé de plusieurs modules, et chacun d'eux répond à un besoin particulier. Apik développe ses propres modules, comme un module « Facturation », qui permet a l'utilisateurs de recevoir ses factures, ou un module « Panier abandonné », qui relance par e-mail les clients n'ayant pas finalisé leur achat. Pour construire un produit web, il suffit ensuite d'assembler et de connecter les modules dont le client a besoin, à la manière de briques de Lego.

Un module développé une première fois peut ainsi être réutilisé dans plusieurs projets. Cette approche permet à Apik de proposer des solutions digitales à des prix avantageux et de se démarquer sur le marché.
 
### 2.3 Départements
 
> *Consigne : une phrase par département. Tu peux ajouter un organigramme si l'entreprise en a un.*
 
- **Frontend-Design** : ce département, qui compte 4 personnes, se charge de désigner et développer une interface utilisateur qui correspond aux besoins du client.
- **Backend** : ce département, qui compte 5 personne se charge du gros du travail lors d'un développement web : faire en sorte que le produit fonctionne. Ce sont eux qui sont chargé de faire toute l'architecture du produit.
- **Communication-Marketing** : ce département, qui compte 4 personnes est chargé de trouver et démarcher des clients. Ce département est également chargé de faire le lien entre le développeur et le client pour s'assurer que les demandes du client soient bien transmises et effectuées.
 
 
### 2.4 Ma place dans l'entreprise
 
> *Consigne : ton service, tes collègues directs, ton responsable, l'organisation du travail (réunions, horaires, télétravail).*
 
### 2.4 Ma place dans l'entreprise

#### Mon rôle

Au sein d'Apik, j'ai occupé le poste de développeur backend : je travaillais sur la partie d'un site que l'utilisateur ne voit pas, celle qui gère les données et les traitements. Ma première mission a consisté à apporter des modifications simples au module « Promotion », afin de me familiariser avec Pimcore et le fonctionnement des modules. Mes objectifs sont ensuite devenus progressivement plus complexes, jusqu'au développement en autonomie d'un module « Documentation » à la fin de mon stage.

#### Déroulement du travail

Chaque tâche suivait le même cycle :

1. **Consignes :** Jenny, ma responsable, m'expliquait la tâche oralement, puis m'envoyait le plan à suivre par e-mail afin que j'en garde une trace écrite.
2. **Développement :** je travaillais sur le module en me basant sur ces consignes.
3. **Remise :** une fois les objectifs atteints, je déposais mon code sur GitLab, une plateforme qui permet de partager le code et d'en suivre les modifications.
4. **Vérification :** pendant que Jenny analysait mon travail, j'avançais sur un autre produit.
5. **Retour :** elle m'indiquait les corrections à apporter ou me présentait directement l'étape suivante.

Les réunions n'avaient donc pas de fréquence fixe : elles suivaient l'avancement de mon travail et la remise des fonctionnalités. Les retours ont toujours été positifs dans l'ensemble, même lorsque des corrections restaient nécessaires.

#### Utilisation de l'intelligence artificielle

Pour le développement, je disposais d'un abonnement à Cursor, un éditeur de code intégrant l'intelligence artificielle, fourni par l'entreprise. Mon travail consistait principalement à établir les plans de développement, puis à contrôler et à valider le code produit par l'IA. J'ai également participé activement aux tests, en vérifiant chaque fonctionnalité à partir de cas d'utilisation concrets.

#### Organisation pratique

Je travaillais principalement en présentiel, avec un recours ponctuel au télétravail lorsque je ne pouvais pas me rendre sur place.
 
## 3. Vue d'ensemble des tâches

Cette section présente l'ensemble des tâches réalisées pendant mon stage, d'abord par type, puis dans l'ordre chronologique. Les plus importantes sont détaillées dans la section 4.

### 3.1 Types de tâches

Mes tâches peuvent être regroupées en quatre catégories.

**Le développement de modules** a constitué le cœur de mon stage et représenté environ [XX] % de mon temps. J'ai d'abord modifié des modules existants, comme le module « Promotion », puis développé un nouveau module, « Documentation ». Ce travail comprenait la préparation des plans de développement, ainsi que le contrôle et la validation du code produit avec l'aide de l'intelligence artificielle.

**Les tests** ont occupé environ [XX] % de mon temps. Avant de remettre mon travail, je vérifiais que chaque fonctionnalité répondait bien au besoin de départ, en reproduisant des situations concrètes d'utilisation, par exemple [exemple de situation testée].

**Les corrections et les améliorations** ont représenté environ [XX] % de mon temps. Après chaque vérification de ma responsable, j'apportais les changements demandés, comme [exemple de correction], avant de passer à l'étape suivante.

**L'apprentissage et les échanges avec l'équipe** ont occupé les [XX] % restants. J'ai dû me familiariser avec Pimcore et avec les méthodes de travail d'Apik, surtout au début du stage. Cette catégorie comprend aussi les réunions au cours desquelles je recevais mes consignes et les retours sur mon travail.

### 3.2 Déroulement du stage

Mon stage s'est déroulé du [date] au [date] et peut être divisé en trois grandes périodes.

**La prise en main ([date] – [date]).** Les premiers jours ont été consacrés à la découverte de l'équipe, des outils et du fonctionnement des modules. J'ai ensuite reçu ma première mission : apporter des modifications simples au module « Promotion », notamment [exemple de modification]. Elle m'a permis de comprendre comment un module est construit avant d'aborder des tâches plus exigeantes.

**La montée en complexité ([date] – [date]).** Une fois ces bases acquises, j'ai travaillé sur [module ou produit], pour lequel j'ai [tâche réalisée]. J'ai également contribué à [autre module ou produit]. Je passais régulièrement d'un produit à l'autre : pendant que ma responsable vérifiait une remise, j'avançais sur un autre développement.

**Le développement en autonomie ([date] – [date]).** La dernière partie du stage a été consacrée au module « Documentation », qui permet de [utilité du module en une phrase]. J'ai pris en charge ce développement, de la préparation du plan jusqu'aux tests. Le stage s'est terminé par [remise finale, présentation, transmission du travail].

### 3.3 Évolution au fil du stage

Entre le début et la fin du stage, mes responsabilités ont nettement évolué. Au départ, je réalisais des modifications limitées, en suivant pas à pas les consignes reçues. À mesure que je comprenais mieux Pimcore et les modules, les tâches confiées sont devenues plus complexes et j'ai pu prendre davantage d'initiatives, par exemple [décision ou proposition personnelle]. Le module « Documentation » illustre cette progression : là où j'adaptais au début le travail des autres, j'ai terminé mon stage en prenant en charge un module complet.
 
## 4. Les tâches qui m'ont pris le plus de temps
 
> *Consigne : 4 à 5 pages, pour 2 ou 3 tâches. Écris pour un lecteur extérieur au métier : explique à quoi sert la tâche avant de dire comment tu l'as faite, définis chaque terme technique en une phrase, et garde les détails pointus hors du texte.*
 
Parmi les tâches présentées plus haut, [deux/trois] ont occupé la plus grande partie de mon temps : [tâche 1], [tâche 2] et [tâche 3].
 
### 4.1 [Tâche 1]
 
**Contexte et objectif.** [Quel était le besoin ? Pour qui ? Pourquoi était-ce utile ?]
 
**Ce que j'ai fait.** [Les grandes étapes, dans l'ordre, et ton rôle exact.]
 
**Pourquoi cela a pris du temps.** [Ampleur, apprentissage, imprévus, attente de réponses…]
 
**Difficultés et solutions.** [Un problème concret et la façon dont tu l'as résolu.]
 
**Résultat et apprentissage.** [Ce que l'entreprise en a retiré, et ce que tu en as retiré.]
 
### 4.2 [Tâche 2]
 
**Contexte et objectif.** [À compléter.]
 
**Ce que j'ai fait.** [À compléter.]
 
**Pourquoi cela a pris du temps.** [À compléter.]
 
**Difficultés et solutions.** [À compléter.]
 
**Résultat et apprentissage.** [À compléter.]
 
### 4.3 [Tâche 3]
 
**Contexte et objectif.** [À compléter.]
 
**Ce que j'ai fait.** [À compléter.]
 
**Pourquoi cela a pris du temps.** [À compléter.]
 
**Difficultés et solutions.** [À compléter.]
 
**Résultat et apprentissage.** [À compléter.]
 
---
 
## 5. Conclusion
 
> *Consigne : 1 à 2 pages. Réponds à chaque attente de l'introduction avec un exemple précis. Une attente non remplie a aussi sa place : explique pourquoi.*
 
### 5.1 Réponses à mes attentes
 
En introduction, j'avais formulé quatre attentes. Voici comment le stage y a répondu.
 
1. **[Attente 1]** : [Remplie, en partie ou non ? Exemple vécu.]
2. **[Attente 2]** : [Remplie, en partie ou non ? Exemple vécu.]
3. **[Attente 3]** : [Remplie, en partie ou non ? Exemple vécu.]
4. **[Attente 4]** : [Remplie, en partie ou non ? Exemple vécu.]
 
### 5.2 Bilan personnel et perspectives
 
> *Consigne : ce que tu retiens du stage, ce que tu ferais autrement, et son effet sur la suite de ton parcours.*
 
[Texte à compléter.]
 
<!--
Facultatif : sources et annexes.
Vérifie auprès de ton école si elles comptent dans les 15 pages.
 
## Sources
 
- Site de l'entreprise, https://www.exemple.com, consulté le [date].
 
## Annexe A. [Titre]
-->
 