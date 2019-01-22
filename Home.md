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

![](https://scontent-cdg2-1.xx.fbcdn.net/v/t1.0-9/46494402_10156717691722970_7438325294391361536_o.jpg?_nc_cat=103&_nc_ht=scontent-cdg2-1.xx&oh=73f87432310bb045e2a01fdec08823ec&oe=5CC2E86A)

```
Le duplex est le lieu de rassemblement des gens travaillant dans l'agence web ou je travaillais précédemment. 
On s'y retrouve souvent après le travail.  
Suite aux travaux sur l'avenue Jean Jaures, le patron nous explique que la fréquentation de son bar est 
fortement impactée. 
Il doit multiplier les événements spéciaux et beaucoup communiquer son facebook pour palier à ce problème. 
La question n'est pas financière, car il perçoit un dédommagement sur son chiffre d'affaire, mais part 
l'ambiance présente dans le bar.

De ce constat, le responsable webmarkting de la boite à une idée: "Je vais tout les jours sur tinder 
pour trouver l'amour.
Pourquoi ne pas faire une application qui nous trouve des soirées à toulouse ? 
Je suis sur qu'on arriverait plus facilement à remplir le Duplex qu'avec des campagnes facebook et google"
```

De cette idée, naît la réflexion de cette application.   

**Présentation de l'équipe**

![](https://raw.githubusercontent.com/FideleGastro/tchink-loopback/master/client/team.PNG)

_( Ex Agoralys-Pylotsales )_ **Ambre Palanque** - Développeuse & Intégratrice

_( Agoralys-Pylotsales )_ **Jérome Fabre** - Graphiste & Leader UX/UI

_( Ex Agoralys-Pylotsales )_ **Baptiste Duprat** - Chef de projet & Leader webmarketing  

_( Ex Agoralys-Pylotsales )_ **Raphaël Gomes** - Développeur & Leader technique  

**Les objectifs des rôles attribués**

**Développeuse/Développeur:**

* mettre en place les fonctionnalités demandées

**Intégratrice/Intégrateur:**

* mise en forme des pages, des fonctionnalités, et des comportements attendus par le/la leader technique
* Intégration du responsive
* Référente du développement coté navigateur auprès du graphiste 
 
**Graphiste & Leader UX/UI:** 

* Création de la charte graphique
* Conception de la maquette
* Conception des logos
* Conception du prototype
* Référent des parcours utilisateurs & des personas

**Leader technique:**

* Conception de la plateforme
* Définition des choix technologiques à utiliser
* Responsable de la bonne administration de la plateforme
* Responsable du déploiement & de la maintenance de la plateforme

**Leader webmarketing:**

* Responsable l’attraction, la conversion et la diffusion de la plateforme
* Référent sur les fonctionnalités SEO auprès des développeuses/développeurs  
* Responsable des données présente sur la plateforme

**Chef de projet:**

* Définir les objectifs à attendre par la plateforme
* Définir les cibles à attendre par la plateforme
* Responsable de la stratégie et mise en place de la monétisation
* Définir et mesurer les indicateurs clés


### Objectifs

Pour commencer, nous allons identifiez et analysez les objectifs qui nous poussent à envisager la mise en oeuvre de ce projet web. 

C'est le chef de projet qui défini ce qu'il considère comme important.

**Mise en relation des bars avec des personnes**

Le but principal est de mettre en relation et de fidéliser des personnes auprès des bars.

**Facilité d’accès**

Il faut rendre la plateforme la plus accessible possible.
Pour cela, nous devons faire en sorte que celle-ci soit présente sur le plus de support web existant.

**Référencement**

Chaque page de l'application ( hors page d'administration ) doit être référencé
Au delà de la visibilité de la plateforme, il est important que les pages décrivants les bars soient le plus visible possible sur les moteurs de recherche.

Le fait que les bars puissent avoir une visibilité sur les moteurs de recherche sans avoir de site web est très importante pour l'aspect marketing.

**Automatisation**

Il faut que les administrateurs de bar aient le moins d'actions possibles à effectuer sur la plateforme. 
L'administrateur, n'est pas forcement le responsable physique du bar. 
Cette administration doit être pensé pour qu'il ai le moins de contraintes possibles dans son utilisation quelque soit le support utilisé. 

### Description de l'existant

![](https://www.jeux-alcool.com/wp-content/uploads/2018/05/DeRsIlZXUAAlmYg.jpg-large.jpeg)

Happeero, c’est d’abord un nouveau moyen, simple de planifier les soirées. À Paris comme à Lyon, c’est le guide collaboratif qui te propose les soirées et festivals qui te conviendront le mieux, en fonction de tes goûts et des précédentes soirées auxquelles tu as participé. Le gros plus, c’est que tu peux aussi discuter avec les autres participants à l’événement.

les plus: 
* beaucoup de type d'offre
* aussi orienté vers l’événementiel
* beaucoup de fonctionnalité pertinente 

les moins: 
* design améliorable. On voit très bien que la performance est grandement privilégiée à l’esthétique
* des fonctionnalités par toujours intuitive, on cherche un peu parfois


## Analyse des besoins

### Description fonctionnelle des besoins

**L'authentification**

l’authentification auprès de la plateforme devra se faire via une adresse mail vérifié et d'un mot de passe. 
Il faudra offrir la possibilité de mettre en place un service de mot de passe oublié

**Gestion du compte**

Chaque compte se verra attribué un rôle. 
Il aura la possibilité de modifier ses données personnelles et les données des fonctionnalités qui lui sont autorisées à utiliser. 

Utilisateur ( par défaut ) : 
* gestion de son profil
* souscription à un abonnement
 
Client: 
* gestion de son profil
* gestion de son abonnement

Bar: 
* gestion de son profil
* gestion de son bar
* gestion de son offre associé à son/ses bar(s)

**Offre**

Une offre est émise par un bar et est visible à tout les utilisateurs de la plateforme. 

L'offre comprend: 
* une boisson gratuite offerte par le bar
* des conditions pour cette offre
* une durée dans le temps 

**Abonnement**

Un utilisateur doit avoir la possibilité de souscrire à un abonnement et ainsi ayant lui attribuant un rôle de client.
Cet abonnement lui permettra de faire valider l'offre proposé par un bar.    

**Valider les offres des bars**

Un bar devra pouvoir faire valider à un client le fait que celui-ci lui a bien offert le verre gratuit prévu dans l'abonnement

### Description non fonctionnelle des besoins

> Les spécifications non fonctionnelles sont toutes des spécifications qui n'expriment pas une fonction du logiciel. 
> Elles caractérisent le système et sont des besoins en matière de performances, matériels, contraintes d'implémentation, systèmes d'exploitation.

L'application web

L'application devra être utilisable surtout support utilisant un navigateur web. 

Celle-ci comprend tablette, mobile, et ordinateur.

Pour les navigateurs, seuls les dernières versions de firefox et google chrome devront être prise en compte. 
Pour les tablettes et mobiles, les cibles sont le navigateur par défaut présent sous Android: google chrome.  

Dans la partie mobile, seulement le réseau 3G ou plus sont à prendre en compte. 
Il faudra donc s'assurer que l'application est utilisable sur un réseau lent et soumis à des coupures internet

### Solutions techniques

> Dans cette expression des besoins, nous allons aborder les premiers choix technologiques fait pour répondre aux besoins précédemment exprimé

**Le choix de la progressive web app**

Les progressive web apps utilisent les dernières technologies pour combiner les meilleures applications Web et mobiles. Pensez-y comme un site Web construit à l'aide de technologies Web, mais qui agit et se sent comme une application. Les avancées récentes du navigateur et de la disponibilité des employés de service et des API Cache et Push ont permis aux développeurs Web de permettre aux utilisateurs d'installer des applications Web sur leur écran d'accueil, de recevoir des notifications push et même de travailler en mode hors connexion. 

Cela répond aux besoins suivants:

* mode hors ligne 
* interaction avec le support du navigateur
* gain de temps et d’argent pour de développement de l'application 
* algorithme développé par Google la valorise les progressive web app. 
* L’utilisateur peut enregistrer la progressive web app dans ses favoris. Une icône apparaît alors sur son écran d’accueil

**Le choix du FullStack javascript**

Avoir l'ensemble de votre base de code en JavaScript a de grands avantages. Vous pouvez réutiliser beaucoup de code. Vous pouvez utiliser la même pile sur tous vos projets, le même gestionnaire de paquets, le même linter, le même lanceur de tâches, le même module bundler, l'IDE, les mêmes bibliothèques, et tous les autres outils et services auxquels vous pouvez penser.

Cela répond aux besoins suivants:

* de nombreuses librairies permettant d'utiliser les dernières possibilités des navigateurs 
* un meilleur accès aux services d'hébergement cloud et serveless hautement scalable
* un seul langage pour tout les compartiments de l'application 

**Le choix de l'utilisation d'une API REST**

Tout d'abord de comprendre ce que dans une API et REST.

API signifie Application Programming Interface.
L'API n'est rien d'autre que l'ensemble des règles ou accords utilisés pour accéder aux fonctionnalités fournies par un système.

REST est l'abréviation de Representational State Transfer qui est une utilisation d'un ensemble de règle pour une application web spécifiquement.

Une API REST vous permet d'interagir selon un standard prédéfini avec tout ce qui peut envoyer une requête HTTP.

## Conception

### UXmap

> Le parcours d'expérience va nous permettre de simuler l'utilisation de l'application web par chacun des personas précédemment sélectionné. 

**UX Map Client**

Pour notre persona du client, nous partons du principe que le client à déjà souscrit à un abonnement et qu'il a enregistré le site sur la page d'accueil de son smartphone. `

![](https://raw.githubusercontent.com/FideleGastro/tchink-loopback/master/client/uxmap-user.PNG)

**UX Map Responsable bar**

```
Pour notre persona du responsable de bar, nous partons du principe que le responsable d'un bar à déjà souscrit à un partenariat auprès du service commercial et qu'il a enregistré le site sur la page d'accueil de son smartphone.
```

![](https://raw.githubusercontent.com/FideleGastro/tchink-loopback/master/client/uxmap-store.PNG)

**Observation**

```
L'objectif principal de satisfaire notre persona primaire. 
Pour ce parcours utilisateur, il est important que notre persona ai le moins d'actions à effectuer pour effectuer ce parcours utilisateur. 
```

```
Certaines idées de fonctionnalités apparaissent comme intéressante.

_Sauvegarder la dernière utilisation du filtre dans la liste des bars._
> On supprime l'action de configurer le filtre si l'utilisateur à un type de bar qu'il fréquente de façon récurrente. ( étape 2 ) 

_Enregistrer certains bars sous forme de favoris._
> On supprime l'action de configurer le filtre si l'utilisateur à un type de bar qu'il fréquente de façon récurrente. ( étape 2 )

_Sauvegarder la dernière page utilisée si l'utilisateur ferme le navigateur_
> Permet de revenir rapidement à un bar sélectionné dans le cas d'une utilisation d'autre application comme google map ou si la batterie du téléphone est faible ( étape 3 )

Pour notre persona secondaire, l'ergonomie de l’administration de son compte, de son bar, et de ses offres doivent être peut-être afficher différemment sur tablette et navigateur.
```

### Zoning

> Ensemble avec le graphiste, nous décidons de partir sur des assets de material ui pour créer les premières pages de notre parcours utilisateur afin de développer de premier prototype de notre application.

![](https://raw.githubusercontent.com/FideleGastro/tchink-loopback/master/client/pageaccueil.PNG)
![](https://raw.githubusercontent.com/FideleGastro/tchink-loopback/master/client/fiche%20%20bar.PNG)
![](https://raw.githubusercontent.com/FideleGastro/tchink-loopback/master/client/pagefiltre.PNG)
![](https://raw.githubusercontent.com/FideleGastro/tchink-loopback/master/client/fiche%20%20bar.PNG)
![](https://raw.githubusercontent.com/FideleGastro/tchink-loopback/master/client/pageprofil.PNG)

### Maquette

> Nous réalisons la maquette de quelques pages qui ont été formellement valider à l'unanimité par toute l'équipe. Les autres sont en cours de réflexions.

![](https://raw.githubusercontent.com/FideleGastro/tchink-loopback/master/client/newaccueil.PNG)

![](https://raw.githubusercontent.com/FideleGastro/tchink-loopback/master/client/new%20connection.PNG)

![](https://raw.githubusercontent.com/FideleGastro/tchink-loopback/master/client/newbar.PNG)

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

```
Notre modèle montre clairement qu'une base de donnée relationnelle serait à privilégier. 

Cependant l'utilisation du framework loopback permet de générer l’équivalent des relations usuelles via son ORM.
Nous pouvons donc nous permettre d'avoir une application fonctionnelle avec du NoSQL qui respecte pleinement la structure de notre base de données préalablement établi.
```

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

**Spécifique Back-end**

![](http://www.hixle.co/wp-content/uploads/ExpressJS.jpg)

_Le Node est un langage bas-niveau, et la mise en place d’application web peut parfois s’avérer longue et laborieuse. Express est un framework très léger permettant de simplifier le développement d’une application web notamment dans la gestion des routes et des middlewares_

Next est un micro framework pour créer des applications web.
En un minimum de temps et de configuration, on peut créer un site disposant d’un rendu serveur (server-side rendering aka. SSR), multi-pages, à l’écoute de ses utilisateurs et qui réagit en conséquence. Pour cela, il se repose entre autres sur une pré-configuration de NodeJS, React, Babel et Webpack.

**Spécifique Front-end**

![](https://cdn-images-1.medium.com/max/2000/1*kt9otqHk14BZIMNruiG0BA.png)

_React (appelé aussi React.js ou React JS en langage courant) est un moteur de rendu JavaScript qui se démarque de ses concurrents par une architecture qui se veut efficace et performante. Il a été initialement créé chez Facebook qui l'a utilisé pour développer le fil d'actualité de son réseau social._
_React peut être qualifié de moteur de rendu Web. Il s'agit d'une librairie JavaScript et non d'un framework._
_En termes de performance, React optimise les opérations sur le DOM en utilisant un DOM virtuel. Concrètement, ce dispositif compare le DOM existant à celui dont l'affichage est demandé (retourné par la méthode .render()), puis via un mécanisme de réconciliation ne modifie que la partie du DOM virtuel qui nécessite de l'être. Au final, seuls les éléments impactés par un changement au sein de la page web sont mis à jour_

![](https://able-bio.s3.amazonaws.com/media/articles/headers/able_styled_components_header.png)

_Styled Components vous permet d'utiliser la syntaxe CSS vanilla à l'intérieur de vos composants. Styled Components est une variante de "CSS-in-JS" - qui résout de nombreux problèmes avec les CSS traditionnels._

_L'un des problèmes les plus importants qu'ils résolvent est celui des collisions de noms de sélecteurs. Avec le CSS traditionnel, vous devez faire attention à ne pas écraser les sélecteurs CSS utilisés ailleurs dans un site car tous les sélecteurs CSS vivent dans le même espace de noms global. Cette restriction malheureuse peut conduire à des schémas de nommage des sélecteurs élaborés (et souvent déroutants)._


* Une communauté nombreuse et prospère

Être à la pointe d'une nouvelle technologie est intrinsèquement risqué, mais nous avons été vraiment encouragés par la communauté entourant Styled Components.

* Syntaxe littérale du modèle

L'utilisation de littérales de modèles pour écrire la syntaxe CSS dans nos composants est un énorme coup de pouce à la productivité. Je pourrais probablement m'habituer à écrire { fontSize : "24px". }, mais avoir une syntaxe familière est vraiment une grande caractéristique.

* Ciblage précis

L'un des problèmes du CSS vanilla de react, c'est le ciblage d'un élément. Avec Styled Components, nous avons la possibilité d'ordonner la priorité du ciblage d'un élément. 
Plus de `!important`, remplacé par `&& { YOURCSS }`. 
Le nombre `&` augmente la priorité des éléments CSS qu'il encapsule. 

![](https://cdn-images-1.medium.com/max/2000/1*FDNeKIUeUnf0XdqHmi7nsw.png)

_Le material design un nouveau type de web-design inventé par Google qui vise à être accessible à tous, intuitif, interactif et efficace quel que soit le support._

_Pour cela, le material design fixe différentes ligne directrices à respecter : ainsi, le choix des couleurs ou des polices d’écriture est particulièrement important (notamment pour des question de lisibilité), de même que la gestion de l’espace ou encore l’utilisation du mouvement._

_Après avoir fait ses premières armes sur Android et sur les propres sites de Google, le material design séduit de plus en plus de développeurs et de web-designers. Cela tombe bien, de nombreuses ressources sont aujourd’hui disponibles pour les aider à construire un magnifique site web respectant les règles du material design. Codeur.com vous propose une sélection des meilleures d’entre elles._

![](https://mcro.tech/static/atomic-design-banner-min-1c5b9be23630cd3965fd2032d83aa5a2-32df7.jpg)

![](https://cdn-images-1.medium.com/max/800/1*sDxSLgzDI6IqrphNvGeUcg.png)

L’Atomic design est une nouvelle approche du design modulaire conçue par Brad Frost afin de créer des Design Systems à partir de composants plus simples : atom, molécules, organismes, template et pages

 L’idée principale est d’organiser chacun des éléments de l’interface pour concevoir des interfaces belles et fonctionnelles dans tous les environnements. Autrefois, il était possible de faire une analogie entre le web et les livres. La comparaison a perdu son sens avec la multitude de tailles d’écrans.

* Les atomes d’interface ou éléments de base, par exemple, sur une page web : les balises html, animations, etc. Ces atomes font ressortir l’identité de l’entreprise.

* Les molécules correspondent à des groupes d’atomes formant une unité, ce sera le formulaire de recherche comprenant label, champ texte et bouton.

* Les organismes désignent les éléments d’interface complexe et résultent surtout de groupes de molécules et/ou d’atomes. Concrètement, il pourra s’agir d’une liste de produits.

* Les templates montrent la structure générale du contenu, son squelette, la page finale sans les textes, images, etc.

* Les pages contiennent le contenu réel et abouti, c’est la « chair » placée sur le squelette.

**L'application**

![](https://cdn-images-1.medium.com/max/1200/1*WhjZoHI8UoeYlVt0g9B-7Q.png)

_La plupart des applications front utilisant React sur lesquelles j’ai pu travailler sont des applications destinées à être rendues par le navigateur (Client Side Rendering)._

_Cependant, en fonction des outils que vous utilisez, il se peut que celles-ci ne soient pas visibles par les moteurs de recherche et empêchent donc une bonne indexation de vos contenus (SEO)._

_Afin de palier à ce problème, des frameworks ont vu le jour afin de permettre de rendre des applications React côté serveur (server-side)._

Avec express sans configuration de Webpack nous disposons en effet d’une application React rendue côté client et faut tendre vers un rendu côté serveur. Grace au framework NextJS, nous avons la possibilité de configurer un SSR ( Server Side Rendering) sans avoir à trop configurer Webpack et Babel.

Le SSR va aussi souvent diminuer la performance de l'application parce qu'elle est entièrement chargée est envoyée depuis le serveur dès la première requête. Pour l'applications  cependant, la mise en place et de développement peut être un risque parce que SSR nécessite une configuration qui peut devenir un peu compliquée et cela crée une plus grande charge sur le serveur. En fin de compte, l'utilisation du rendu côté serveur pour notre application est vraiment un compromis judicieux pour notre cas d'utilisation.

## Conclusion

Ce projet m'a permis de me rendre compte de la connaissance nécessaire du milieu technologique dans lequel nous évoluons. 

Dans la conception d'un projet, il faudra faire des choix en fonction de nos connaissances actuelles. 
Plus nous connaissons d'option, plus le choix à des chances d’être pertinent.

Avant d'arriver à cette stack, j'ai du expérimenté beaucoup de framework, de base de donnée et de librairie avant même d'avoir commencer à coder l'application. Chaque test était la possible pièce d'un puzzle qu'il fallait recomposer. 

A titre personnel, ce cette première application créer de bout en bout sans passer par un boilerplate m'a fait apprécier toutes les possibilités que peut offrir les différentes technologies basé sur du javascript. 

Je deviens aujourd'hui convaincu que le javascript est le langage qui m'épanouit et m'épanouira. 

Adieu PHP.   

## Remerciement 

Aries (Carole, Byron et Florence), Pascal, Sonia, Sébastien, Jérémy

Agoralys (Fabrice, Pierre, Peter, Myriam, et Jérome)

Altran - engieCraft (Wawa, Camille, Ghezlaine, Loic, Alexandre, Zimone, Christophe, Pascal, Rémy, Karima, Sandra et Henry) 

Team Conceptorz (Elo, Aline, Youness, Clément, Jordan et Loïc)

Spécial remerciement à celui qui m'a initié au monde du javascript: Mathieu


