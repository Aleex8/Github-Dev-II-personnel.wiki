                                       Cahier des charges
Problématique : 

La cliente, Géraldine Durand, est une développeuse Web Full Stack. Elle fait de développement à la demande (du bachend en JS, du frontend en Javascript et du Python). elle travaille avec des petites entreprises. Elle fait aussi de la mise en production sur différent types d'hébergement (serveurs dédiés, VPS et autres hébergements de type Cloud). Elle prend en charge la maintenace lorsque le cient le lui demande, et elle intervient en cas de panne sur le sites.
La maintenance qu'elle fait pour héberger les sites lui prend beaucoup de temps, ce qui fait que la cliente n'a plus assez de temps pour travailler sur la partie développement. Elle a besoin d'un soutien au niveau du développement, mais une fois le produit développé, la cliente sera capable de prendre en charge elle-même le produit pour maintenance et débuggage mais à ce niveau-là, la cliente veut que le produit soit développé en python car c'est son outils de travail principale.


Parties prenantes au projet : 

La cliente, Géraldine Durand, et nous, les développeurs.


Objectif du projet : 

Développer un outils qui permet de centraliser la surveillance des sites héberger et donc pour éviter de faire perdre du temps à la cliente.
L'outils consiste en 2 parties : 
 - Un Dashboard qui afficherait la liste de tous les sites hébergés et qui 
   montrerait leur état via un indicateur, c'est-à-dire si ces sites sont 
   joignables, leur état de fonctionnement, s'il ont des performances 
   suffisantes. Si le site ne fonctionne pas, le Dashboard doit pouvoir montrer 
   via des indicateurs des indices de ce qui pourrait poser problème, comme un 
   indicateur de performance de délai, de temps de chargement de la page, voir 
   si le problème serait au niveau du code du site, au niveau du serveur ou au 
   niveau connectiité IP).
 - Une interface en ligne de commande afin d'investiguer l'état d'un site (en 
   ligne de commande car c'est l'outils de travail principale de la cliente). 
   Cette interface en ligne de commande permettrait de voir quels sont les 
   ports ouverts sur le serveur, le temps de chargement de la page d'accueil 
   d'un site.


**Fonctionnalités découlant du besoin : **
