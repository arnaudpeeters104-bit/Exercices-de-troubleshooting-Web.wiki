# Exercices de troubleshooting Web 1
* Auteur(s) : Arnaud Peeters
* Date : 13-01-26

## 1. Bug repport

* L'URL blog.woodytoys.lab affiche le contenu du site principal (www) au lieu du blog
* OS:Linux 6.8.0-45-generic
* Voici le schéma représentant l'infrastructure analysée, avec son adressage IP :
<img width="991" height="684" alt="Screenshot 2026-01-13 221216" src="https://github.com/user-attachments/assets/a3ca36a3-a4e2-474e-b139-b7a2013582c6" />


## 2. Collecte des symptômes

### Connectivité réseau et Résolution DNS

* **nslookup blog.woodytoys.lab** 

=> Résultat attendu :

    Server:     192.168.0.2
    Address:    192.168.0.2#53
    Name:       blog.woodytoys.lab
    Address:    192.168.0.4

=> Résultat obtenu : 

<img width="752" height="231" alt="Screenshot 2026-01-13 222039" src="https://github.com/user-attachments/assets/f8f31392-63c0-4e82-8c1f-5d5c20b6bcec" />

* **Ping 192.168.0.4 (Serveur Web)**

=> Résultat attendu : 

    PING 192.168.0.4 (192.168.0.4) 56(84) bytes of data. 64 bytes from 192.168.0.4: icmp_seq=1 ttl=64 time=0.5 ms

=> Résultat obtenu : 

<img width="698" height="220" alt="image" src="https://github.com/user-attachments/assets/322df5d0-90cc-4dbb-b4bb-a9ed97e720b1" />

###Test d'accessibilité HTTP 
* **links http://blog.woodytoys.lab**

=> Résultat attendu :

    La page devrait afficher le titre "Blog Woodytoys"

=> Résultat obtenu : 

<img width="804" height="557" alt="Screenshot 2026-01-13 230259" src="https://github.com/user-attachments/assets/d4eadaab-b438-4c2e-b92f-3cffc82edf36" />

 Conclusion :

-Le DNS fonctionne correctement.

-Il renvoie un CNAME pointant vers www.woodytoys.lab avec l'adresse IP 192.168.0.4.

## 3. Identification et description du problème

Au vu des symptômes précédents, le problème provient très probablement de la configuration du serveur Web qui ne différencie pas les requêtes entrantes.

Dans le fichier "/etc/apache2/sites-enabled/blog-woodytoys-lab.conf" :

<img width="972" height="750" alt="Screenshot 2026-01-13 231628" src="https://github.com/user-attachments/assets/d3e71708-6c6c-4d21-b28b-742059250233" />

ici,on remarque que le site est configuré pour écouter sur le port 8000 or que les navigateurs des clients envoient leurs requêtes HTTP sur le port standard 80.

## 4. Proposition de solution

En modifiant le port le blog devrait être accessible avec links http://blog.woodytoys.lab 
  
<img width="1084" height="740" alt="Screenshot 2026-01-13 232038" src="https://github.com/user-attachments/assets/4ed0baf1-aeb3-4acf-872f-b355110e1653" />


Après avoir modifié et redémarré le serveur www, il est désormais possible d’accéder au blog avec "links http://blog.woodytoys.lab" 


<img width="801" height="569" alt="Screenshot 2026-01-13 232244" src="https://github.com/user-attachments/assets/c280b871-6efb-4949-9994-e303362f0e07" />




