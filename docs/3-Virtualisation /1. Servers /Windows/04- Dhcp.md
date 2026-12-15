# Configuration du dhcp

## 1. Installer le service

- Sur l'active directory, rendez vous dans le gestionnaire de serveur cliquer sur 

``` 
Ajouter des rôles et des fonctionnalités
``` 

> Au lancement de l’assistant, cliquer sur le bouton Suivant 


- Sélectionner: 

``` 
Installation basée sur un rôle ou une fonctionnalité 
``` 

> Puis cliquer sur le bouton Suivant 

- Sélectionner le serveur où le rôle Serveur DHCP va être installé. Dans mon cas :

``` 
trs-dc1
``` 
> Puis cliquer sur Suivant

- Dans la liste des rôles cocher la case:

``` 
Serveur DHCP
``` 

> Cliquer sur le bouton Ajouter des fonctionnalités puis sur suivant


- Passer les fonctionnalités disponibles sur Windows Serveur 2022

> Cliquer sur le bouton Suivant 

- Une description du rôle DHCP s’affiche

> Cliquer sur le bouton Suivant

- Pour démarrer l’installation de rôle DHCP sur le serveur

> Cliquer sur Installer 

- Une fois l’installation terminée, quitter l’assistant d’Ajout de rôle et de fonctionnalité en cliquant sur le bouton Fermer 

## 2. Configuration DHCP

- Sur le Gestionnaire de serveur, vous devez avoir une notification

> Cliquer sur la drapeau puis sur Terminer la configuration DHCP

- L’assistant de configuration post-installation DHCP s’ouvre, 

> Cliquer sur Suivant pour passer la description.

- Sélectionner un compte privilégié pour autoriser l'utilisation du serveur dhcp dans les services AD DS

> Dans mon cas trs\morgan

- Depuis le menu Démarrer, rechercher 

> DHCP et lancer la console.

- Faites un clic droit sur IPv4 puis cliquer sur Nouvelle étendue. Puis l’assistant se lance

> Cliquer sur Suivant 

- Nommer l’étendue puis cliquer sur le bouton Suivant 

``` 
dhcp client
``` 

## 3. Pool d'adresse et configuration ip

- Établissez la pool d'adresse distribuer par le serveur dhcp.
Quitter l’assistant en cliquant sur Terminer 
``` 
Adresse ip de début: 172.28.64.1
Adresse ip de fin: 172.28.64.253

Longeur du masque: 24
Masque de sous-réseau: 255.255.255.0
``` 

- Si vous souhaitez exclure des adresses de la distribution de la plage configurée précédemment, établissait la pool d'adresse ip exclus.

> Dans mon cas je n'exclue aucune ip

- Configurer la durée du bail DHCP (c’est à dire le temps pour laquelle l’adresse est attribué à un équipement)

> Pour mon cas 3j et cliquer sur Suivant 

- Sélectionner l’option: Oui, je veux configurer ces options maintenant 

> Puis cliquer sur le bouton Suivant 

- Entrer l’adresse IP qui fera office de gateway et cliquer sur le bouton Ajouter

> Dans mon cas 172.28.64.254

- Entrer le nom de domaine puis indiquer l'ip du serveur DNS et cliquer sur le bouton Suivant

> Dans mon cas trs-tours.sportludique.fr et 172.28.65.120

- Si un serveur WINS est présent, ajouter le de la même manière que le routeur, sinon cliquer sur Suivant

- Sélectionner l’option: 

> Oui, je veux activer cette étendue maintenant 1 puis cliquer sur Suivant

- Quitter l’assistant en cliquant sur Terminer 

## 4. Configuration de l'ip helper adress

``` 
switch_tours#conf t
switch_tours(config)#interface vlan231
switch_tours(config-if)#ip helper-address 172.28.65.120
switch_tours#write memory
Building configuration...
[OK]
``` 

- Sur la machine cliente, établissait la configuration ip 

``` 
Dans *panneau de configuration* > *Réseau et internet* > *Centre réseau et partage* > *Ethernet* > *Propriétés* > *Protocole internet version 4 (TCP/IPv4)* > *Obtenir une adresse IP automatiquement*
``` 

- Dans le même onglet, établissait comme dns  l'adresse

> 172.28.65.120

- Puis effectuer 

``` 
ipconfig/renew sur la machine
``` 

- La machine doit obtenir une ip en cohérence avec la pool d'adresse