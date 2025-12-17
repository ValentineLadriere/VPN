**Mise en place d'un VPN sur PfSense**

![alt text](OpenVPN_logo.svg-1.png)

**I) Creation de l'autorité**


Rendez vous sur System -> Certificates
![alt text](1-1.png)


En étant situé sur "Autorities", cliquez sur Add en bas à droite
![alt text](2-1.png)

Créez votre certificat -> Donnez lui un nom et laissez les autres paramètres par défaut. Ajoutez uniquement les informations du pays à la fin selon votre situation.
![alt text](3-1.png)

![alt text](4-1.png)

Appuyez sur Save

Voici votre autorité créée.

![alt text](5-1.png)

**II) Création du certificat pour le serveur VPN**

Il y a déjà un certificat, c'est celui par défaut de PFSENSE pour le mode https

En étant situé sur Certificates, cliquez sur Add/Sign en bas à droite

Modifiez les paramètres de votre certificat:

-Certificate authority est l'autorité que nous avons créé juste avant

-common name doit être créé par nous

![alt text](8-1.png)

![alt text](6-1.png)

![alt text](7-1.png)

![alt text](9-1.png)

Sauvegardez.

Nous avons maintenant deux certificats

![alt text](10-1.png)

Il faut maintenant le certificat de l'utilisateur qui va se connecter

Allez dans System -> User Manager

![alt text](11-1.png)

Faites "Add" en bas à droite

Créez votre utilisateur en lui attribuant un Username et un Password, ensuite suivez ces étapes:

![alt text](12-1.png)

![alt text](13-1.png)

Laissez les autres paramètres/les autres valeurs par défaut puis "Save"

![alt text](14-1.png)

Retournez dans System -> Certificates -> Certificates

![alt text](15-1.png)

Nous avons désormais 3 certificats, le troisième qui est apparu est le certificat utilisateur

**III) Configuration OpenVPN**

![alt text](16-1.png)

Allez sur "Wizard" et suivez ces étapes:

![alt text](17-1.png)

![alt text](18-1.png)

![alt text](19-1.png)

![alt text](20-1.png)

![alt text](21-1.png)

![alt text](22-1.png)

![alt text](23-1.png)

Validez à la fin

Le wizard crée 2 règles: une pour se connecter au serveur openvpn depuis l'extérieur et une qui va permettre au client de passer à travers le "Tunnel"

![alt text](24-1.png)

Cliquez sur Finish

![alt text](25-1.png)

En allant dans Firewall, vous verrez que, dans WAN, le wizard a créé une règle permettant à toutes les adresses IP de se connecter sur le WAN via le port 1194

![alt text](26-1.png)

Dans OpenVPN, on a une règle qui permet à toutes les clients connectés d'accéder à tout.

**IV) Configuration du client**

Retournez dans le menu VPN -> OpenVPN -> Client Export

(pour avoir client export il suffit d'installer le package openvpn dans system -> package manager)

![alt text](27-1.png)

Laissez les paramètres par défaut, descendez jusqu'à OpenVPN Clients

Si mon client (vpnuser) a une machine Windows, alors j'exporte le package Windows 64bits

![alt text](28-1.png)

Il suffira ensuite d'exporter ce package dans la machine externe au réseau (celle de notre client qui souhaite se connecter à distance au réseau via le vpn).

Vous pouvez installer le client OpenVPN par défaut: https://openvpn.net/client/

Il faudra ensuite installer sa configuration

Lancez OpenVPN puis vous pourrez le connecter

![alt text](29-1.png)



LADRIERE VALENTINE - BTS SIO 2

![alt text](sio-1.png)