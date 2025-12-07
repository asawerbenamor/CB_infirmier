## ** CodeBleu_Infirmier**
#  CodeBleu_Infirmier - Application Client Infirmier

##  Description
Application client permettant aux infirmiers de déclarer des urgences médicales. Communique avec le serveur central via CORBA pour transmettre les informations d'urgence.

## Rôle Principal
- **Déclaration d'urgences** : Formulaire de saisie des informations
- **Communication CORBA** : Envoi des données au serveur
- **Interface intuitive** : Facilité d'utilisation en contexte médical
##  Fonctionnalités
1. **Interface graphique** : Formulaire de déclaration d'urgence
2. **Champs de saisie** :
-chambre
-type
-déclarant
##  Lancement
# 1. S'assurer que le serveur CORBA est démarré
# 2. Compiler le client
# 3. Démarrer l'application
java -cp . ui.InfirmierMainUI
