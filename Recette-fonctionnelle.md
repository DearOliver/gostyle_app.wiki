
##  Présentation d'une Recette fonctionnelle 

##### En quoi ça consiste ?

#### Définition

Une recette fonctionnelle en informatique représente la stratégie de test à mettre en place  afin d'assurer une qualité optimale d'un livrable (App). 

#### Type de recette

#####  Recette d'usine :

Vérification de la conformité  d'un processus de conception par le fabriquant lui-même . 

##### Recette utilisateur :

Vérification  des différents aspects du livrable effectué  par le client  au moment de sa livraison .

##### Recette fonctionnelle:

Vérifier la conformité au niveau fonctionnel :  S'assurer que le livrable implémente correctement l' ensemble des fonctionnalités  qui a été valider en amont  faisant référence  cahier des charges. 

##### Recette technique:

Les recettes dit technique englobe  les différentes points  qui joue sur la qualité d'une application .S'assurer que l'application fonctionne bien   (problème de charger par exemple ) , les fonctionnalité on bien été implémenter afin d'assurer une qualité des données .

####  Les acteurs de la recette 

##### MOA : Maîtrise d'ouvrage 

C'est une personne qui représente le client du projet  en cours de développement . Il est en charge  de spécifier  les besoins fonctionnels  de l'application .

#####  MOE : Maitre œuvre

Personne(s) charger de la réalisation technique d'une application . Dans cette étapes de réalisation du produit des personnes viennent tester les fonctionnalités développer par les MOE. Cette étape est qualifié de recette interne .

#### Organisation d'une recette

Qualifier de projet dans le projet  permets de planifier  pendant la phase de production  d'un produit  les différentes test  en parallèle .

##### Préparation et planification :

 Préparation de la stratégie de test au lancement d'une application . Périmètre d'intervention

##### Alimentation du cahier de recette:

Regroupe l'ensemble des tests à exécuter avant la livraison du produit , cela effectue  en parallèle de la fabrication de l' application .

##### Constituer des jeux d'essai:

Intégration de  vrai donnée  que pourrait contenir l'application une fois mise en fonction dans sont environnement . Cela permet par la suite de réaliser des jeux de test avec des données que pourrait contenir l'application une fois en service.

##### L'exécution de test :

Une fois que les précédents états on été effectuées  ( cahier des charges fourni , environnement de test  opérationnels et que nous  disposons de donné concret) on peut donc réaliser les tests fonctionnels

##### (VABF et VSR):

Une fois la recette usine validée et la recette utilisateur  approuvé , le client valide alors la conformité du produit   qu'on appelle la VABF( vérification aptitude au bon confinement).Cela permet de déployer le projet à sont environnement  de production. En général à cette état il n' est pas rare de trouver de nouveau problème faisant l' objet d'un Early Life Support Plan.

Une fois que  tout les problèmes on été corrigés  suite à intégration de l'application à sont environnement , le client approuve alors la VSR ( vérification de servie régulier). Autorisant  l' exécution de l'application.



#### Plan de test maitre (description de la stratégie de test  )

Par rapport au cahier des charges donné  nous devons teste les principale fonctionnalité de notre application . Pour effectuer ces test nous avons élaboré  une stratégie  qui représente  les différents point essentiel d'une recette fonctionnelle.

### Plan de maitre

###### 	Organisation 

- **Préparation et planification** 

  - Prévoir les acteurs qui vont établir en amont  l' exécution  de la recette fonctionnelle.
  - Anticipation de environnement de test.

- Parvenir a tester les grands fonctionnalisées de l'application afin d'éviter les bugs 

- **Alimentation du cahier de recette (fonctionnalité à tester )**

- Nos tests sont basés sur les principales fonctionnalités  nommé dans le cahier des charges. C' est à cette étapes que nous avons lister les éléments produit qui seront à testés et les éléments à exclure .

- **Constituer des jeux d'essai (intégration dans la bdd  de donnée réelle )**

  - Afin de mesurer la bonne réalisation, ou non, du résultat attendu, selon une donnée de tests (Jeux de données ou JDD). Cela permet de comparer la réalité avec le résultat attendu. De fait, la rédaction de chacun des cas de tests doit lister :
    - Le type de test à exécuter et son scénario d’exécution.
    - Les données de tests qui doivent être utilisées.
    - Le résultat attendu.

- **Exécution des tests** 

  - L' exécution des tests à effectuer sont principalement  déterminer par rapport au précédente états 

  

###### Acteur 

- **Test d'usine**  

- Tester l'application à  la fin du processus de développement et apporter quelque mesure correctives si nécessaire. 

- **Test utilisateur ( personne simulant le client )**

  - Se mettre à la place du client et utiliser l'application  afin de valider les différentes  fonctionnalités  donnés par le cahier des charges.

  

#### Plan test de niveau

ISTQB (International Software Testing Qualifications Board)



![](https://media-exp1.licdn.com/dms/image/C5112AQFA3pH29CBxTQ/article-inline_image-shrink_1000_1488/0/1520249393381?e=1621468800&v=beta&t=MQv3vU52dbrvnIJn9wNKbxiPvMH1DmF-bbxEa4vv88Q)



Détailler chaque étape en lie avec notre projet .

### Plan de test de niveau

 ##### Test d 'acceptation (IHM)

###### Définition 

- Permet de vérifier  si l' intégration des fonctionnalités  entre homme machine correspond bien au résultat souhaiter . 

  Ces test acceptation deviennent  de plus en plus automatise grâce à des outils comme  appuim et Selenium.

###### Projet

- Mise en place d'outil de test  (automatisé)
- Connexion 
- Inscription 
- Accéder au QR-code 

##### Tests Système (API)

###### Définition

- Permet de vérifier  si le web service d'une application fonctionne. Cela consiste a envoyer des requêtes HTTP vers la couche web service ,et ainsi de vérifier les résultats  attendu dans la réponse HTTP.

###### Projet

- A compléter 

- 
- 

##### Tests d'intégration

###### Définition

- Ils permettent de vérifier que la ou les  partie(s) du code qui a pour rôle de communiquer avec un composant externe à l'application fonctionne correctement.

###### Projet

- A Compléter 

- 
- 

##### Tests de composants(unitaire) 

###### Définition

- Permet de vérifier  les fonctions développer et de s'assurer  quelle fonctionne comme prévu. 

###### Projet

- Composant a tester  : Test du Qr-code , appel webservice, Récupération du coupon,Affichage du coupon.

### 

#### Script des tests 









