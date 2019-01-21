# sommaire

**1. [compétences professionnelles](#compétences-professionnelles)**

**1. Présentation du projet**

1.  [Le contexte](#le-contexte)
1.  [Objectifs](#objectifs)
1.  [Description de l'existant](#description-de-lexistant)


**1. Analyse des besoins**

1.  [Description fonctionnelle des besoins](#description-fonctionnelle-des-besoins)
1.  [Description non fonctionnelle des besoins](#description-non-fonctionnelle-des-besoins)
1.  [Solution technique](#solution-technique)

**3. Conception**

1.  [Persona](#persona)
1.  [UXmap](#uxmap)
1.  [Mockups](#mockups)
1.  [Structure de la base de données](#structure-de-la-base-de-données)
1.  [Déploient de la base de données](#déploiment-de-la-base-de-données)
1.  [Déploient de l'application](#déploient-de-lapplication)

**4. Méthode de gestion de projet**

1.  [Méthode](https://github.com/FideleGastro/projet-final-conceptorz/wiki/M%C3%A9thode)
1.  [Outils](https://github.com/FideleGastro/projet-final-conceptorz/wiki/Outils)
 
# compétences professionnelles

En vue de réaliser ce projet, nous serons amenés à réaliser diverses tâches. Ces dernières aboutiront à la réalisation des objectifs suivants:
* Rédiger un cahier des charges
* Maquetter une application
* Concevoir et mettre en place une base de données
* Développer des pages web en lien avec une base de données
* Développer une interface utilisateur
* Développer des composants d'accès aux données
* Développer une application web

# cahiers des charges

## Présentation du projet

### Le contexte

Haas & Milan est une entreprise fictive et très active. L'ensemble des collaborateurs de cette entreprise est en constante évolution. Il n'est pas rare que des intervenants viennent pour une journée afin de transmettre des connaissances. Dans ce cadre, il est dur pour certains employés de faire suivre cette information. De plus certains employés de Haas & Milan sont très doués avec les nouvelles technologies alors que pour certains, l'évolution constante et la quantité d'informations les découragent. D'une façon globale, le transfert de connaissances pratiques ne se fait pas ou mal. Les profils techniques de Haas & Milan se retrouvent souvent dans la position où ils doivent ré-expliquer les mêmes informations à différentes personnes. Il peut arriver que certains techniciens prennent le temps de rédiger des articles ou de la documentation en vue de répondre à des questions récurrentes. Néanmoins la rédaction de ces documents est chronophage.
Haas & Milan est composé de plusieurs équipes et Mr. Marklovitz est le manager de l'une d'entre elles. Il est très fréquent que Mr. Marklovitz soit dérangé pendant la journée. En effet une grande partie de ses employés n'est pas à l'aise avec le monde de l'informatique, étant bloqués, ils viennent très régulièrement un par un le voir pour résoudre leurs problèmes. Une fois l'explication de Mr. Marklovitz comprise, souvent l'employé ayant posé la question, retourne travailler sans communiquer à ses collègues ce qu'il vient d'apprendre et de comprendre.

Comment grâce à un outil innovant et facile d'utilisation, l'on peut transmettre de l'information ou du contenu rapidement et simplement à l'ensemble d'une équipe ?

### Objectifs

### Description de l'existant

## Analyse des besoins

### Description fonctionnelle des besoins

### Description non fonctionnelle des besoins

### Solutions techniques

## Conception

### Persona

### UXmap

> Le parcours d'expérience va nous permettre de simuler l'utilisation de l'application web par chacun des personas précédemment sélectionné. 

**UX Map Client**

`Pour notre persona du client, nous partons du principe que le client à déjà souscrit à un abonnement et qu'il a enregistré le site sur la page d'accueil de son smartphone. `

![](https://raw.githubusercontent.com/FideleGastro/tchink-loopback/master/client/uxmap-user.PNG)

**UX Map Responsable bar**

`Pour notre persona du responsable de bar, nous partons du principe que le responsable d'un bar à déjà souscrit à un partenariat auprès du service commercial et qu'il a enregistré le site sur la page d'accueil de son smartphone. `

![](https://raw.githubusercontent.com/FideleGastro/tchink-loopback/master/client/uxmap-store.PNG)

**Observation**

L'objectif principal de satisfaire notre persona primaire. 
Pour ce parcours utilisateur, il est important que notre persona ai le moins d'actions à effectuer pour effectuer ce parcours utilisateur. 

Certaines idées de fonctionnalités apparaissent comme intéressante.

_Sauvegarder la dernière utilisation du filtre dans la liste des bars._
> On supprime l'action de configurer le filtre si l'utilisateur à un type de bar qu'il fréquente de façon récurrente. ( étape 2 ) 

_Enregistrer certains bars sous forme de favoris._
> On supprime l'action de configurer le filtre si l'utilisateur à un type de bar qu'il fréquente de façon récurrente. ( étape 2 )

_Sauvegarder la dernière page utilisée si l'utilisateur ferme le navigateur_
> Permet de revenir rapidement à un bar sélectionné dans le cas d'une utilisation d'autre application comme google map ou si la batterie du téléphone est faible ( étape 3 )

Pour notre persona secondaire, l'ergonomie de l’administration de son compte, de son bar, et de ses offres doivent être peut-être afficher différemment sur tablette et navigateur.

### Mockups

### Structure la base de données

> Représentation du schéma conceptuel pour la base de données

![](https://raw.githubusercontent.com/FideleGastro/tchink-loopback/master/client/uml.PNG)


### Déploient de la base de données

> Notre application est composée de 2 blocs applicatifs qui vont communiquer entre eux. Ici nous ne traiteront que du bloc applicatifs servant à communiquer avec notre base de donnée et à servir les données. 

**La base de donnée**

![](https://blog.ippon.fr/content/images/2018/12/mongodb-logo-rgb.jpg)

_Dans un système de base de données relationnelles les données ( tel que Postgres ) sont stockées par ligne dans des tables. Et il est souvent nécessaire de faire des jointures sur plusieurs tables afin de tirer des informations assez pertinentes de la base._
_Dans MongoDB, les données sont modélisées sous forme de document sous un style JSON._
_On ne parle plus de tables, ni d'enregistrements mais de collections et de documents. Ce système de gestion de données nous évite ainsi de faire des jointures de tables car toutes les informations propres à un certain donnée sont stockées dans un même document._

![](https://teknojurnal.com/wp-content/uploads/2015/06/Loopback-header.jpg)

_Quand on parle de LoopBack, on parle généralement de génération rapide d'API. Mais derrière les API REST se cache un système de mappage objet-relationnel (ORM) complet qui vous permet d'effectuer toutes les opérations standard de création, lecture, mise à jour et suppression (CRUD)._
_Comme pour Doctrine2, son CLI permet aussi de générer des modèles d'objet qui vont être interprété par le framework pour rendre vos data persistantes dans votre base de donnée._

**Pourquoi ce choix ?**

Notre modèle montre clairement qu'une base de donnée relationnelle serait à privilégier. 

Cependant l'utilisation du framework loopback permet de générer l’équivalent des relations usuelles via son ORM.
Nous pouvons donc nous permettre d'avoir une application fonctionnelle avec du NoSQL qui respecte pleinement la structure de notre base de données préalablement établi. 

MongoDB apporte : 

* une application qui sera plus performante 
* un développement de l'application plus rapide ( workflow full js )
* une implémentation de nouvelles fonctionnalités plus souple ( pas de schema )

Loopback apporte :

* une application pré-construite permettant de générer une API REST réutilisable pour d'autres services ( développement mobile en natif, application de monitoring, etc ... ) 
* un développement de l'application plus rapide ( workflow full js )
* gestion native des utilisateurs
* gestion native des tokens d’accès 
* gestion native des droits d'utilisateurs 


### Déploient de l'application

> Notre application est composée de 2 blocs applicatifs qui vont communiquer entre eux. Ici nous ne traiteront que du bloc applicatifs servant à faire l'intermédiaire entre notre application traitant la base de donnée et le navigateur.  

**Back-end**

![](http://www.hixle.co/wp-content/uploads/ExpressJS.jpg)

_Le Node est un langage bas-niveau, et la mise en place d’application web peut parfois s’avérer longue et laborieuse. Express est un framework très léger permettant de simplifier le développement d’une application web notamment dans la gestion des routes et des middlewares_

Next est un micro framework pour créer des applications web.
En un minimum de temps et de configuration, on peut créer un site disposant d’un rendu serveur (server-side rendering aka. SSR), multi-pages, à l’écoute de ses utilisateurs et qui réagit en conséquence. Pour cela, il se repose entre autres sur une pré-configuration de NodeJS, React, Babel et Webpack.

**Front-end**



## Méthode de gestion de projet

### Méthode

### Outils

## Conclusion
