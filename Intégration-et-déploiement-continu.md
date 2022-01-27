
# Intégration et déploiement continu
 
Il est important que, lors de la création d'une `nouvelle fonctionnalité`, celle-ci soit évidemment approuvée par le client et éventuellement modifiée si nécessaire. 
Pour pouvoir le faire rapidement et de manière efficace, il est essentiel de disposer d'un système où l'intégration et le déploiement se font `automatiquement`. 

Lorsqu'une modification, quelle qu'en soit la raison, a été effectuée, une **_GitHub actions_** sera lancée avec les phases suivantes :

1) Lancement d'un fichier script bash qui permet de compiler l'ensemble du code
2) Création éventuel des variables d'environnement
3) Envoie du code au complet vers le serveur
4) Exécution des différents services à l'aide de docker

✅ Si toutes les étapes ci-dessous se font sans problèmes, le déploiement s'effectue correctement.

❌ Si l'une des étapes ci-dessous ne s'effectuent pas comme attendu, alors le déploiement n'a pas lieu.

![DevOps](https://github.com/ikramjaujate/TFE/blob/main/docs/images/Devops.png)
