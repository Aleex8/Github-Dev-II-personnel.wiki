# Présentation du client

La cliente, Géraldine Durand, est une développeuse Web Full Stack qui fait du développement à la demande (du backend en JS, du frontend en Javascript et du Python). Son travail consiste en la mise en production sur différents types d'hébergement (serveurs dédiés, VPS et autres hébergements de type Cloud). Madame Durand travaille essentiellement dans de petites entreprises, et prend en charge la maintenance lorsque le client le lui demande, et intervient également en cas de pannes sur les sites.



# Présentation du projet

## Contexte

La supervision de chacun des sites prend beaucoup de temps à Madame Durand, de ce fait la cliente n'a plus assez de temps pour développer d'autres projets pour d'autres clients. Afin de compenser ce manque de temps, la cliente demande un outil qui qui facilitera la supervision de chacun des sites dont Madame Durand est responsable afin de lui faire gagner du temps.

## Objectif

L'outils, a pour objectif, de gérer des sites. L'outils devrait pouvoir afficher l'état de chaque site et de trouver quel est le problème dans le cas d'un site en panne. Cela permettra à Madame Durand de gagner énormément de temps afin de se consacrer à d'autres projets, tout en supervisant les sites dont elle est responsable.


# Profil des utilisateurs

Géraldine Durand est la seule utilisatrice de cet outils. Elle détient des connaissance appronfondies en programmation et déveleppement. De ce fait, une fois le produits développer, la cliente sera capable de prendre elle-même en charge le produit pour maintenance et débuggage.

# Fonctionnalités

- **Dashboard** : L'utilisateur doit être capable de voir tous les sites à l'aide d'un tableau ainsi que de voir l'état de chaque site à l'aide d'un indicateur. Cette fonctionnalité revêt une grande importance, permettant à la cliente d'avoir une vision globale de tous les sites, qui sont sous sa responsabilité, ainsi que leur état.

- **Interface en ligne de commande** : L'utulisateur doit être capable d'investiguer sur un site en particulier à l'aide d'une interface en loigne de commande, cette interface lui permettra  de voir quels sont les ports ouverts sur le serveur, ou bien le temps de cahrgement de la page d'accueil d'un site. Cette fonctionnalité est d'une importance cruciale, donnant à l'utilisateur un accès facile et rapide aux données nécessaires au bon fonctionnement des sites.

- **Ajout et suppression de sites** : L'utilisateur a la possibilité d'ajouter des sites au tableau d'affichage ainsi que d'en supprimer via l'interface en ligne de commandes. L'outils sera capable de visualiser les problème dans le site ajouté s'il y en a, et d'afficher son état, via un indicateur, directement une fois le site ajouté. Cette fonctionnalité est importante. Cette fonctionnalité est très importante, elle permet à l'utilisateur une supervision dynamique des sites permettant de une gestion plus rapide et plus dynamique des sites.

- **Notifications** : L'utilisateur aura la possibilité de recevoir des notifications sur l'état ou les éventuels changements des sites. Si un des sites, inclus dans le tableau des sites, subis un éventuel changement ou problème, l'outils enverra une notification par e-mail à l'utilisateur. Cela permettra à l'utilisateur de gérer plus dynamiquement les sites dont il est resposable. Cette fonctionnalité est utilise mais n'a néanmoins pas une très grande importance dans le cadre de ce projet.

- **Historique** : L'utilisateur a la possibilité de voir tous les sites finis et dont l'utilisateur a eu la responsabilité de la gestion de ces sites. un bouton "Historique" sera affiché à coté du tableau d'affichage des sites. L'utilisateur, en cliquant sur ce bouton, aura la possibilité d'afficher un tableau des sites finis et dont il a eu de responsabilité de les gérer. Il pourra aussi avoir accès aux données de ces sites via l'interface en ligne de commande. Cette fonctionnalité est utile mais n'a pas une grande importance dans le cadre de ce projet.

# Exigences non fonctionnelles

- L'outils doit être capable de configurer tous types de sites. Cette grand compatibilité permettra à l'utilisateur de gérer plus de sites.

- L'outils doit monitorer chacun des sites et sait quelles sont les données qu'il doit conserver dans l'historique de performance et de disponibilités.


# Contraintes

- L'outils doit impérativement être programmé en python afin de laisser le bon fonctionnement et la maintenance du produit à Madame Durand. Cela permettra à la client de maintenir et débugger l'outils après le développement de l'outils.

- L'outils doit pouvoir être utiliser via une interface en ligne de commande. Cela permettra à la cliente de d'intéragir plus facilement dans l'outils.


# Gestion du projet

### Modèle de développement

La mise en oeuvre de ce projet se fera selon la méthodologie de SCRUM de l'approche Agile. Le début du projet servira à la création d'une version minimale viable (MVP) du projet. Cette version servira à montrer le fonctionnement du tableau d'affichage ainsi que l'interface en ligne de commande.


### Plan du projet

Le projet durera 2 mois durant lesquelles, le développement sera structuré en 3 étapes principales : 

> **Étape 1 (Semaine 1) : Analyse des besoins de la cliente et conception du MVP**
>   Durant cette étape, des échanges se feront entre les réalisateurs du projet et 
>   la cliente afin de bien comprendre les besoins de la cliente pour réaliser 
>   l'outils selon sa convenance. Le MVP sera aussi réaliser afin de montrer un 
>   aperçu de son futur outils.

>  **Étape 2 (Semaines 2-6) : Développement de l'outils et tests de l'outils
>   Dans cette étape, l'outils commencera à être développer. Les fonctionnalités 
>   expliquées un peu avant seront développées et améliorées si besoin. Ensuite, 
>   elles seront testées afin de vérifier le bon fonctionnement de l'outils. Ces 
>   tests guarantiront la qualité du code et serviront à vérifier si le code 
>   contient des soucis afin de les résoudre rapidement.

> **Étape 3 (Semaines 7-8) : Déploiement et tests finales de l'outils**
>   Durant cette étape, l'outils sera déployé afin de tester les fonctionnalités et 
>   la stabilité de l'outils. En cas de problèmes de l'outils, le code sera revu  
>   afin de résoudre ces éventuels problèmes. Enfin, un rendez-vous sera organisé 
>   la cliente afin de vérifié si l'outils et ses fonctionnalités lui satisfont.

Un rapport détaillé des activités réalisés sera rendu chaque semaine à la cliente afin de lui informer l'évolution du projet. Cela guarantira une évolution optimale du projet et une bonne communication client-réalisateur du projet en cas de changement de fonctionnalités si la cliente en a l'envie.

### MVP

La première itération de ce projet consistera en un un tableau d'affichage, où chaque ligne contient le nom du site ainsi que son état de fonctionnement qui sera montré à l'aide d'un indicateur textuel. Cet indicateur montrera un site fonctionnel en écrivant "fonctionnel" ou un site non fonctionnel en écrivant cette fois-ci "non fonctionnel". L'utilisateur pourra investiguer un site en particulier, à l'aide d'une interface en ligne de commande. Une fois le site appelé sur l'interface en ligne de commande (en écrivant le nom du site présumé), le nom et l'état du site seront affiché sur une ligne.