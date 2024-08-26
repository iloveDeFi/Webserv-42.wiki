Webserv est une implémentation légère d'un serveur HTTP conforme aux spécifications du projet 42. Développé en C++, ce serveur est conçu pour gérer efficacement les connexions réseau et servir des requêtes HTTP en respectant les normes du protocole HTTP/1.1. Webserv vise à reproduire certaines fonctionnalités de serveurs web populaires comme Nginx, en mettant l'accent sur la robustesse, la modularité, et la performance.
Fonctionnalités

    Support HTTP/1.1 : Gestion des méthodes HTTP fondamentales (GET, POST, DELETE).
    Routage flexible : Configuration personnalisée des routes pour servir des fichiers statiques ou exécuter des scripts CGI.
    CGI (Common Gateway Interface) : Exécution de scripts externes pour générer dynamiquement des réponses HTTP.
    Gestion des erreurs : Pages d'erreur personnalisables pour différents codes de statut HTTP.
    Gestion de la Concurrence : Support des connexions multiples avec select, poll, epoll, ou kqueue.
    Support des connexions persistantes : Gère les connexions HTTP keep-alive pour améliorer les performances.
    Logging : Suivi des requêtes et des réponses pour faciliter le débogage et l'analyse.

Configuration

Le serveur est entièrement configurable via un fichier de configuration où vous pouvez définir :

    Les ports et hôtes virtuels.
    Les routes et les répertoires racines.
    Les scripts CGI et leurs extensions associées.
    Les pages d'erreur personnalisées.

Compilation et Exécution

bash

make
./webserv <config_file>

Le fichier de configuration par défaut peut être adapté à vos besoins spécifiques.
Exemples d'Utilisation

    Serveur de fichiers statiques : Servez des fichiers HTML, CSS, JavaScript, images, etc.
    Serveur d'applications dynamiques : Exécutez des scripts CGI pour des applications web dynamiques.
    Reverse proxy : Utilisez Webserv comme un reverse proxy simple pour rediriger les requêtes vers un autre serveur.

Contributions

Les contributions sont les bienvenues ! Veuillez consulter les issues pour voir les tâches en cours et ouvrir des pull requests pour toute amélioration ou correction de bug.

Licence

Ce projet est sous licence MIT. Vous êtes libre de l'utiliser, de le modifier et de le distribuer.