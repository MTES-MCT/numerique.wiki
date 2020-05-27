## Circuit administratif de gestion des comptes pour les outils utilisés à la Fabrique numérique et dans la communauté Beta.gouv

### 1. Côté Support Fabrique numérique

  * Entrer les mail, compte Google Drive, compte Trello, compte GitHub, n° de téléphone sur [le document qui contient les coordonnées des acteurs de l'incubateur](https://docs.google.com/spreadsheets/d/1FJNnACyyikDvZmM1HJxYzflrJ0ze8XsiSInzUjyN-9M/edit#gid=0)
  * Associer le·a developpeur·se à [l'organisation MTES-MCT sur GitHub](https://github.com/orgs/MTES-MCT/people)
  * Inviter le·a developpeur·se sur le [Slack Fabrique Numérique](https://la-fabrique-numerique.slack.com/admin)
  * Inviter le·a developpeur·se en éditeur sur le [Google Cal de l'incubateur](
https://calendar.google.com/calendar/embed?src=fabrique.numerique.calendrier%40gmail.com&ctz=Europe%2FParis), [iCal](https://calendar.google.com/calendar/ical/fabrique.numerique.calendrier%40gmail.com/public/basic.ics).
  * Proposer au·à la developpeur·se de se présenter sur le Slack Fabrique numérique
  * Lancer l'édition du badge pour [l'accès à l'Arche](https://github.com/MTES-MCT/numerique/wiki/Obtenir-un-badge-d'acc%C3%A8s)
  * Donner accès Wifi de l'incubateur

### 2. Côté Support Coach

  * Ajouter le·a dévelopeur·se à la [communauté Beta.gouv](https://github.com/betagouv/beta.gouv.fr/blob/master/CONTRIBUTING.md#ajouter-un-membre-%C3%A0-la-communaut%C3%A9-betagouv)
  * [Créer son mail](https://github.com/betagouv/beta.gouv.fr/wiki/Mail)
  * Inviter le·a developpeur·se sur le Slack Beta gouv
  * Proposer au·à la developpeur·se de se présenter sur le Slack Beta gouv

### 3. Côté Équipe produit 

  * Inviter le·a developpeur·se aux tableaux Trello de l'équipe

[Rappel sur les outils utilisés à la Fabrique numérique](https://github.com/MTES-MCT/numerique/wiki/Outils-pratiques)

## A savoir pour le·a développeur·se

* Les choix techniques sont à l'entière discrétion du·de le·a developpeur·se (et _"with great power comes great responsibility"_).
* Le channel #domaine-dev sur le Slack de beta.gouv est un bon endroit pour rentrer en contact avec l'ensemble des dev de la communauté beta.gouv  
* Le choix de l'hébergement sont au choix du·de le·a developpeur·se, mais hébergement en France (OVH remplit les conditions, et plusieurs stratégies existent : OVH dédié, OVH + LXC, VPS OVH + Docker)
* Sous domaine et redirection DNS XXX.beta.gouv.fr : à demander par le·a developpeur·se (gentiment évidement) sur le Slack Beta gouv channel #incubateur-ops, il faut aussi demander la procédure sur #domaine-dev pour obtenir un certificat SSL (Let's Encrypt est votre ami) pour faire du HTTPS.
* Pour les statistiques d'utilisation de votre service numérique (https://stats.data.gouv.fr - instance matomo respectueuse RGPD), à demander par le·a developpeur·se sur le Slack Beta gouv channel #incubateur-ops pour y enregistrer votre produit
* Pour surveiller régulièrement les temps de réponse de son service numérique et être alerté en cas de problème, demandez au support de l'incubateur un monitoring sur [updown.io](https://updown.io)

* On attend des développeurs·ses
  * des commits réguliers et un historique git propre sur GitHub
  * un déploiement automatique de leur code (local, pré-prod et production - Ansible, Docker, Fabric, _"vaste champ des possibles tant que c'est reproductible."_)
  * des tests (tests unitaires, tests d'intégration, … couverture de code)
  * du reporting des erreurs (Sentry: demandez sur le slack beta#incubateur-ops votre instance chez [Etalab](https://sentry.data.gouv.fr))
  * du monitoring de leur produit (New Relic ou updown.io)
  * des sauvegardes des données
  * une gestion de la sécurité en regard des enjeux de votre produit 
    * le suivi des alertes github par exemple sur les vulnérabilités trouvées dans des librairies tierces que vous utilisez
    * https://www.ssi.gouv.fr/administration/guide/agilite-et-securite-numeriques-methode-et-outils-a-lusage-des-equipes-projet/. Un recueil des conseils sur l'état de l'art sur la sécurité des applications web peut vous inspirer: https://cheatsheetseries.owasp.org/
  * un produit qui respecte les standards d'accessibilité (ARIA, et a minima passe ce test : https://validator.w3.org/) (cf. [juste au dessous](https://github.com/MTES-MCT/numerique/wiki/Int%C3%A9gration-des-d%C3%A9veloppeurs%C2%B7ses#accessibilit%C3%A9) pour une liste de ressources exhaustives) 
  * lorsque vous mettez une carte, vous pouvez utiliser celle de l'IGN (demandez au support Fabrique numérique pour l'accès)
  * des statistiques accessibles depuis l'url /stats (le Matomo beta.gouv est votre ami, et pas de _vanity metric_)
  * des Conditions générales d'utilisation (_CGU_) accessibles et claires
  * qu'ils suivent au mieux [la politique de contribution aux logiciels libres de l’État ](https://www.numerique.gouv.fr/publications/politique-logiciel-libre/) - et un choix de licence _qui va bien_
  * de s’intéresser tôt au RGPD https://lincnil.github.io/Guide-RGPD-du-developpeur/
  * de la documentation à jour
... mais pas tout ça dès le premier jour !

## Des ressources et des idées, pour ne pas se brider !

* Faites-donc un tour des différents produits de la Fabrique numérique et plus généralement de la communauté Beta.gouv pour trouver des bonnes idées, faire converger vos choix et trouver des développeurs·ses interlocuteurs·rices côté tech ! Par exemple 
  * https://github.com/etalab/template.data.gouv.fr qui est un template pour une landing page !
  * https://github.com/betagouv pour le code source d'autres produits
  * et ici https://github.com/MTES-MCT pour le code source des produits de l'incubateur (essentiellement)
* Agilité et sécurité : en partant de https://www.ssi.gouv.fr/administration/guide/agilite-et-securite-numeriques-methode-et-outils-a-lusage-des-equipes-projet/ , vous (pouvez|devrez) organiser a minima un atelier d'analyse des risques, et, souhaitons-le, passer l'étape d'homologation
* "La question technique de la semaine" : vous voulez échanger sur un sujet technique avec d'autres développeurs·ses ? Proposez le sur le Slack, et si les échanges sont fructueux, consolidez-les et publiez-le (ici ou ailleurs !)
* "Et pourquoi pas proposer à un·e autre développeur·se de relire son code ou le vôtre ?"

### Accessibilité

A utiliser avec modération ... en regard des enjeux des produits !
quelques éléments concernant la qualité et l’accessibilité des démarches en ligne :
- Les 10 principes d’une démarche en ligne exemplaire : https://www.numerique.gouv.fr/publications/dix-principes/
- Leurs déclinaisons en critères opérationnels (avec la possibilité de demander une certification) : http://references.modernisation.gouv.fr/cerfa-numerique
- La checklist Pidila regroupant les critères des différents référentiels et bonnes pratiques du web : Référentiel général d’amélioration de l’accessibilité (RGAA), critères du Cerfa numérique, Charte internet de l'État, Référentiel général d'interopérabilité (RGI), bonnes pratiques Opquast, écoconception : http://pidila.gitlab.io/checklist-pidila/
- L’évaluation rapide accessibilité avant audit (ie. faisable par un non-spécialiste en amont) : http://pidila.gitlab.io/amoa/evaluation-rapide.html
- Enfin, la Direction interministériel du numérique propose aux administrations une mise en contact pour faire tester leurs démarches par des personnes en situation de handicap (visuel, moteur…).

## Le périmètre ministériel du MTES-MCTRCT

Pour les développeurs·ses indépendants (*free lance*), vous avez atterri dans la partie administrative de 2 ministères, les ministère de la Transition écologique et solidaire "MTES" (qui contient aussi les transports), et de la Cohésion des territoires et des Relations avec les collectivités territoriales "MCTRCT".

Les politiques publiques portées par les directions métiers du pôle ministériel : 
  * MTES : 
    * DGPR : la prévention des risques (naturels, technologiques, industriels)
    * DGITM : les transports
    * DGEC : l'énergie, le climat
    * DEB : l'eau et la biodiversité
  * MCTRCT
    * DHUP : le logement, l'urbanisme, l'aménagement
    * DIHAL : l'hébergement et l'accès au logement

Le pôle ministériel comporte 3 directions transverses : 
* le CGDD
* le CGEDD
* le SG, secrétariat général, qui héberge la Fabrique numérique 


Le pôle ministériel compte environ 40 000 agents
  * en administration centrale (ie. sur le site de la Défense, dans l'Arche pour la partie secrétariat général qui regroupe les fonctions supports, et dans la tour Séquoïa pour les directions métiers)
  * en service déconcentré : DREAL, DIR, DIRM, DDT, DEAL
  * des opérateurs (IGN, Météo-France, ADEME, Cerema, CSTB ...)
 
* de très nombreux systèmes d'informations et bases de données

Côté budget : 
* [Projet de Loi de Finance 2019 pour le MTES et ses opérateurs](https://www.ecologique-solidaire.gouv.fr/sites/default/files/2018.09.23_fdr_dp-plfmtes2019_VDEF.pdf)
* [Projet de Loi de Finance 2019 pour le MCT-RCT et ses opérateurs](http://www.cohesion-territoires.gouv.fr/IMG/pdf/2018.09.27_dp_plf_2019.pdf)
