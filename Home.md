# Synthèse
Par Léa, Axelle et Aymerick
## Sommaire
1. [Bilan du projet](#bilan)
2. [Méthode de travail](#methodesTravail)
3. [Réalisations](#realisations)
4. [Difficultés surmontées](#difficulties)

## <a id="bilan"></a>Bilan du projet
---

## <a id="methodesTravail"></a>Méthodes de travail
### Environnements
Nous travaillions sur Ubuntu équipé de node.js. Les développements eux ont étés réalisés avec Microsoft Visual Studio Code

### Développement
Le développement ont été réalisés en pair programming pour une raison simple : nous n'arrivions pas Axelle et Aymerick à déployer un environnement de développement sur nos différents poste. Léa, disposant d'un PC nativement sous Ubuntu, était parvenue, elle, à déployer les outils nécessaires.
<br/><br/>
Nous nous retrouvions donc régulièrement sur Discord, d'où Léa nous partageait son écran et d'où nous continuions le développement

### Tests
Notre couverture de tests se restreint celle des tests fonctionnels réalisés avec [Cypress](https://www.cypress.io/). Cet outil nous a permis de simuler des scénario respectant le cahier des charges et la transmissions des bonnes informations.
<br/><br/>
Les scénario sont accessible depuis le code source, sous le fichier _nomDeMonFichier.js_, sont éxécutables depuis la commande `npm run test`
<br/><br/> Vous pouvez trouver ci-dessous également une capture des tests mis des en oeuvre prouvant le fonctionnement correct de notre application

## <a id="realisations"></a>Réalisations
### Nos développements
Nous avons réalisés les visuels suivants :
- La page d'accueil, landing page 
- La modèle d'affichage d'un parcours et de ses modules
- La modèle d'un cours

<br/><br/>
Nous avons également mis en place les différentes routes permettant de comminiquer entre les pages --TODO une modif ici c'est vague et bizarre

### Les composants intégrés et leurs incidences dans nos développements
- Le composant authentification ainsi que le formulaire de connexion/création de compte. Celui-ci nous a permet : 
  - De mettre en place l'authentification de l'utilisateur sur l'application
  - De permettre la création d'un compte
  - De permettre la connexion à un compte
  - De demander l'élévation des droits
  - De pouvoir appliquer l'élévation des droits si l'utilisateur connecté est un administrateur
  - De réguler les droits d'affichage de certains éléments ou non selon les droits de l'utilisateur connecté
- Le composant forum

### Les composants utilisés (ne demandant pas d'intégration particulière)
- L'application back-end réalisée par l'équipe 1. Celui-ci nous permet notamment de :
  - Récupérer et consulter des parcours, modules et cours
  - Insérer de nouvelles données en bases : de nouveaux parcours, de nouveaux modules et de nouveaux cours

## <a id="realisations"></a>Difficultés surmontées
- Le language
- Contraintes de travail avec le confinement, d'où notre passage de développement très vite basculé en pair programming
- Pas d'expérience en développement front -hormis certains TPs réalisés à l'université-
- L'utilisation des _Cross Origin Resource Sharing_ (CORS) notamment avec l'application Back-End de l'équipe 1. Le problème était que leur application ne permettait pas au début de pouvoir
- La comptabilité des composants les uns avec les autres (développement sous ReasonReact 2 vs ReasonReact3)