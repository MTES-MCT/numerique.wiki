# Onboarding DEV

## Circuit administratif de gestion des comptes pour les outils utilisés à la Fabrique numérique

* Samuel Goldszmidt : Associer le·a developpeur·se à l'organisation MTES-MCT sur GitHub (https://github.com/orgs/MTES-MCT/people)
* Samuel Goldszmidt ou Maxime Basset : Inviter le·a developpeur·se sur le Slack Fabrique Numérique (https://la-fabrique-numerique.slack.com/admin)
* Maxime Basset : Inviter le·a developpeur·se sur le Slack Beta gouv
* Samuel Goldszmidt ou Charles-Guillaume Blanchon : Inviter le·a developpeur·se en éditeur sur le Google cal Fabrique numérique (fabrique.numerique.calendrier@gmail.com) url publique :
https://calendar.google.com/calendar/embed?src=fabrique.numerique.calendrier%40gmail.com&ctz=Europe%2FParis
iCal : https://calendar.google.com/calendar/ical/fabrique.numerique.calendrier%40gmail.com/public/basic.ics.
* Samuel Goldszmidt ou Maxime Basset : Proposer au·à la developpeur·se de se présenter sur les 2 Slack
* Samuel Goldszmidt  ou Maxime Basset : Entrer les mail, compte Google Drive, n° de téléphone sur le https://docs.google.com/spreadsheets/d/1FJNnACyyikDvZmM1HJxYzflrJ0ze8XsiSInzUjyN-9M/edit#gid=0
* Équipe produit : Inviter le·a developpeur·se aux tableaux Trello de l'équipe
* Charles-Guillaume Blanchon ou Samuel Goldszmidt : Badge pour accès à l'arche (détail ici : https://github.com/MTES-MCT/numerique/wiki/Obtenir-un-badge-d'acc%C3%A8s)
* Charles-Guillaume Blanchon ou Samuel Goldszmidt : Accès Wifi Fabrique numérique

[Les outils utilisés à la Fabrique numérique](https://github.com/MTES-MCT/numerique/wiki/Outils-pratiques)

## A savoir pour le·a developpeur·se

* Les choix techniques sont à l'entière discrétion du·de le·a developpeur·se (et "with great power comes great responsibility").
* Le choix de l'hébergement sont au choix du·de le·a developpeur·se, mais hébergement en France (OVH remplit les conditions, et plusieurs stratégies existent : OVH dédié, OVH + LXC, VPS OVH + Docker)
* Sous domaine et redirection DNS XXX.beta.gouv.fr : à demander par le·a developpeur·se (gentiment évidement) sur le Slack Beta gouv channel #incubateur-ops
* Pour les statistiques d'utilisation de votre service numérique (https://stats.data.gouv.fr - instance matomo respectueuse RGPD), à demander par le·a developpeur·se sur le Slack Beta gouv channel #incubateur-ops pour y enregistrer votre produit

* On attend des développeurs·ses
  * un déploiement automatique de leur code (local, pré-prod et production - Ansible, Docker, Fabric, "Vaste champ des possibles tant que c'est reproductible.")
  * des tests (test unitaire, test d'intégration, ... couverture de code)
  * du reporting des erreurs (sentry)
  * du monitoring de leur produit (New Relic)
  * des backups des données
  * de la documentation à jour,
... mais pas tout ça dès le premier jour !


## Des ressources et des idées, pour ne pas se brider !

* Faites-donc un tour des différents produits de la Fabrique numérique et plus généralement de la communauté Beta.gouv pour trouver des bonnes idées, faire converger vos choix et trouver des développeurs·ses interlocuteurs·rices côté tech !
* Agilité et sécurité : en partant de https://www.ssi.gouv.fr/administration/guide/agilite-et-securite-numeriques-methode-et-outils-a-lusage-des-equipes-projet/ , vous (pouvez|devrez) organiser a minima un atelier d'analyse des risques, et, souhaitons-le, passer l'étape d'homologation
* "La question technique de la semaine" : vous voulez échanger sur un sujet technique avec d'autres développeurs·ses ? Proposez le sur le Slack, et si les échanges sont fructueux, consolidez-les et publiez-le (ici ou ailleurs !)
* "Et pourquoi pas proposer à un·e autre développeur·se de relire son code ou le vôtre ?"
