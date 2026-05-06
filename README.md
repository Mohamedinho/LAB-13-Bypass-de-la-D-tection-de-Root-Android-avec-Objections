# LAB-13-Bypass-de-la-D-tection-de-Root-Android-avec-Objections
## Preuve d’installation et de connexion :

<img width="1071" height="880" alt="1" src="https://github.com/user-attachments/assets/66428d14-0abe-410e-8b80-cad8417331a3" />

<img width="1467" height="382" alt="2" src="https://github.com/user-attachments/assets/af066513-0b07-4c39-908e-0a7b9be0618d" />

<img width="734" height="182" alt="3" src="https://github.com/user-attachments/assets/2d53f31a-f7b3-4029-a1b0-db466fae19f0" />

<img width="1258" height="667" alt="4" src="https://github.com/user-attachments/assets/c6e93470-1319-4927-a122-73f6319ddf1e" />

## Démarrage et visibilité :

<img width="1385" height="575" alt="image" src="https://github.com/user-attachments/assets/290f1d99-f0a4-4274-906c-e0afffd8e3fa" />

lancez Objection en explore

<img width="1412" height="302" alt="5" src="https://github.com/user-attachments/assets/7c765014-7c23-4431-9974-c1adf64bff7a" />


## Bypass Java avec Objection:

<img width="424" height="711" alt="5 (1)" src="https://github.com/user-attachments/assets/958cbaff-617b-405e-bdc0-f82be2d622f1" />

Avant le bypass, l’application détecte que l’environnement Android est rooté. Elle affiche une alerte indiquant que le root est détecté et annonce la fermeture de l’application.

<img width="1287" height="512" alt="6" src="https://github.com/user-attachments/assets/18832f22-4a50-4738-8272-7f12f032df15" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3f40bdb0-d776-44e6-b186-47e5bfc341a5" />

Après l’exécution de `android root disable`, le job de bypass est bien enregistré. Cependant, l’application Uncrackable1 se termine parfois car certaines vérifications sont exécutées très tôt au démarrage. Dans ce cas, l’injection au démarrage ou un script Frida personnalisé est nécessaire.

La commande `android root disable` a été exécutée dans la console Objection.  
Objection a enregistré un job nommé `root-detection-disable`, ce qui indique que le contournement de la détection root a été activé.
