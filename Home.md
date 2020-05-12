# Synthèse
Par Léa Vandamme, Axelle Cess et Aymerick Antonelli
## Sommaire
1. [Bilan du projet](#bilan)
2. [Méthodes de travail](#methodesTravail)
3. [Réalisations](#realisations)
4. [Nos difficultés](#difficulties)
5. [Déploiement de l'application](#appdeployement)
6. [Axes d'améliorations](#ameliorations)

## <a id="bilan"></a>Bilan du projet
Notre application est fonctionnelle et répond au mieux aux besoins exprimés par le client.
<br/> L'ensemble des fonctionnalités et contraintes exprimés par le client pour notre projet sont fonctionnelles.
<br/> L'application est présentable : le style permet à un utilisateur de s'y retrouver facilement sur le site mais pourrait être vraiment perfectionné.

<br/><br/> Nous développons toutes les parties du bilan dans la suite de cette synthèse

## <a id="methodesTravail"></a>Méthodes de travail
### Environnement
Nous avons travaillé sur Ubuntu équipé de node.js. Les développements, eux, ont été réalisés avec Visual Studio Code.

### Développement
Nous avons travaillé en pair programming pour une raison simple : nous n'arrivions pas, Axelle et Aymerick, à déployer un environnement de développement sur nos différents postes. Léa, disposant d'un PC nativement sous Ubuntu, était parvenue, elle, à déployer les outils nécessaires.
<br/><br/>
Nous nous retrouvions donc régulièrement sur Discord (une après-midi par semaine minimum), d'où Léa nous partageait son écran et d'où nous continuions le développement.

### Tests
Nous avons réalisé des tests fonctionnels avec [Cypress](https://www.cypress.io/). Cet outil nous a permis de simuler des scénarios respectant le cahier des charges et la transmission des bonnes informations.
<br/><br/>
Les scénarios sont accessibles depuis le code source, sous le fichier _integrationTests.js_, et sont exécutables depuis la commande `sudo node_modules/.bin/cypress open`
<br/><br/>
Nous avons choisi de tester avec Cypress, étant donné que nous avions déjà utilisé cet outil auparavant, et qu'il s'était montré efficace et simple à prendre en main. Le but de ces tests est de voir si toutes les redirections et affichages se font correctement, car c'était notre mission première dans ce projet. Ainsi, nous utilisons beaucoup de tests permettant de vérifier que nous avons bien le bon Path à chaque action, et que les éléments des différentes pages sont bien présents.

## <a id="realisations"></a>Réalisations
### Nos développements
Nous avons réalisé les visuels et fonctions suivants :
- La page d'accueil (comprenant l'affichage des parcours, modules, cours correspondants, boutons.)
- L'affichage des détails d'un cours (titre, description et vidéo), avec le forum correspondant
- Le formulaire permettant de créer un cours
- Le bouton permettant la déconnexion
- Le formulaire permettant à un nouveau de demander une élévation
- La page permettant à un administrateur d'accepter ou refuser une demande d'élévation

### Les composants intégrés et leurs incidences dans nos développements
- Le composant authentification ainsi que le formulaire de connexion/création de compte. Celui-ci nous a permis : 
  - De permettre la création d'un compte
  - De permettre la connexion à un compte
- Grâce au Token créé à la connexion nous pouvons : 
  - Réguler les droits d'affichage de certains éléments ou non selon les droits de l'utilisateur connecté (ajout de cours pour un professeur, demande d'élévation de droit si la personne est nouvelle ...)
- Le composant forum
  - Affichage d'un channel d'échange sur le cours auquel assiste actuellement l'utilisateur
<br/><br/>
Pour intégrer les différents composants, nous avons utilisé la méthode 'copier-coller', C'est à dire que nous allions chercher directement sur GitHub ce dont nous avions besoin, et nous le reprenions en adaptant à notre code. Étant donné que l'équipe Authentification nous a fourni un fichier unique à intégrer pour le formulaire de connection et création de compte, la méthode a été particulièrement efficace pour cette partie.

### Les composants utilisés (ne demandant pas d'intégration particulière)
- L'application back-end réalisée par l'équipe 1. Celle-ci nous permet notamment de :
  - Récupérer et consulter des parcours, modules et cours
  - Insérer de nouvelles données en bases : de nouveaux parcours, de nouveaux modules et de nouveaux cours
- L'application d'authentification réalisée par l'équipe 4. Celle-ci nous permet notamment de :
  - Récupérer les informations d'un utilisateur, y compris le Token généré à sa connexion
  - Réaliser les demandes d'élévation, et pouvoir les accepter ou non

## <a id="realisations"></a>Nos difficultés
- Le language, que nous ne maîtrisions pas vraiment
- Les contraintes de travail avec le confinement, et notamment l'obligation de travailler en pair-programming à distance sur un seul ordinateur
- Le manque d'expérience en développement front -hormis certains TPs réalisés à l'université-
- Le manque d'expérience en déploiement
- La mauvaise compréhension du Token JWT, qui nous ont fait perdre du temps notamment pour le lire

## <a id="appdeployement"></a>Déploiement de l'application
### Accès à l'application déployée
L'application n'a malheureusement pas pu être déployée à temps.

### Méthode de déploiement
L'infrastructure utilisé pour le déploiement de notre application devait être celle de CleverCloud.

### Méthode de déploiement locale
Cette information est développée dans le [README.md] (https://github.com/NoSchool2K20/2FrontCours/blob/master/README.md#installation) du projet

## <a id="ameliorations"></a>Les axes d'améliorations
- Pour pouvoir livrer un programme fonctionnel dans les temps, nous avons privilégié la fonctionnalité à la qualité esthétique. Ainsi, certains affichages, notamment celui du forum, pourrait être vraiment retravaillé
- Pour facilité les développements de l'équipe 3 - Forum, le token a été substitué par le nom d'utilisateur dans le path d'accès au module. Peut être néanmoins que l'utilisation du token plutôt que le nom d'utilisateur était un impératif et qu'il serait bon de corriger cela pour une prochaine version
- Pour des raisons de sécurité, il aurait été préférable qu'une solution de récupération des informations d'un token soit mise à disposition en Back plutôt que de devoir développer une solution côté Front, sachant aussi que nous ne pouvons jamais faire confiance à un front pour le fonctionnement d'un élément (notamment selon les navigateurs utilisés, leurs versions et leurs interprétations du langage) ou encore en assurer la sécurité de l'information. Ceci reste néanmoins un risque acceptable vis-à-vis de la sécurité du langage en lui-même.
- Pour des raisons de sécurité encore une fois, il aurait préférable que le token soit stocké dans un cookie plutôt que dans le LocalStorage, notamment parce que le LocalStorage est en lecture libre de toute personne ou de tout programme souhaitant consulter l'élément.