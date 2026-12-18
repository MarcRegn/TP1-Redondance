RUNBOOK D'ASTREINTE - OREADTRACK

Ce document explique quoi faire lorsqu'une alerte apparait sur OreadeTrack. Le but est de comprendre 
l'origine du probleme avant de modifier quoi que ce soit. 

=

OREADE - VIP INDISPONIBLE SUR N1
Severite : High

Signification :
La VIP n'est plus presente sur n1. Elle peut avoir bascule sur n2, ce qui n'est pas forcement une panne du site.

Impact possible :
Si la VIP fonctionne sur n2, le site peut rester accessible. Si elle n'est presente sur aucun noeud, 
le site risque d'etre inaccessible.

Commandes a utiliser :
Depuis adm, tester le site :
curl -sS --max-time 3 http://192.168.56.100/health
Le resultat attendu est : ok

Sur n1 et n2, verifier le cluster et la VIP :
sudo pcs status
ip -br addr
La VIP doit etre presente sur un seul noeud.

A ne pas faire :
Ne pas deplacer la VIP manuellement et ne pas redemarrer les ressources sans avoir identifie la cause.

Escalade :
Contacter le responsable infrastructure si le site ne repond plus ou si le probleme n'est pas compris 
apres quelques minutes.

=

OREADE - CLUSTER DEGRADE
Severite : Average

Signification :
Le cluster ne voit plus ses deux noeuds disponibles.

Impact possible :
Le site peut encore fonctionner, mais il n'y a plus de redondance complete. 

Commandes a utiliser :
Depuis adm, verifier le nombre de noeuds disponibles :
zabbix_get -s 192.168.56.11 -k cluster.nodes.online
Le resultat attendu est : 2

Sur n1 et n2, verifier le cluster :
sudo pcs status

Verifier aussi les services :
systemctl status corosync pacemaker --no-pager


A faire :
Regarder quel noeud ou quel service pose probleme et conserver les messages d'erreur.

A ne pas faire :
Ne pas redemarrer Corosync ou Pacemaker

Escalade :
Contacter le responsable infrastructure si un noeud reste hors ligne ou si le cluster ne retrouve pas
son fonctionnement normal.

=

OREADE - SPLIT-BRAIN SUSPECTE
Severite : High

Signification :
Les deux noeuds semblent posseder la VIP en meme temps. 
Normalement, elle ne doit etre presente que sur un seul noeud.

Impact possible :
Le site peut devenir instable et les reponses des serveurs peuvent etre incoherentes.

Commandes a utiliser :
Sur n1 puis n2, verifier les adresses IP :
ip -br addr

Verifier l'etat du cluster sur les deux noeuds :
sudo pcs status

Depuis adm, tester le site :
curl -sS --max-time 3 http://192.168.56.100/health
Le resultat attendu est : ok

A faire :
Garder les resultats des commandes et consulter les journaux pour comprendre la situation.

A ne pas faire :
Ne pas deplacer la VIP, ne pas relancer les ressources et ne pas redemarrer les machines sans consigne.

Escalade :
Contacter immediatement le responsable infrastructure. Il faut comprendre pourquoi 
les deux noeuds semblent posseder la VIP 

=

OREADE - SONDE ZABBIX N1 INDISPONIBLE
Severite : Average

Signification :
Le serveur Zabbix ne recoit plus les informations de l'agent installe sur n1.

Impact possible :
Le site peut continuer a fonctionner, mais la supervision de n1 n'est plus complete.

Commandes a utiliser :
Sur n1, verifier l'etat de l'agent :
systemctl status zabbix-agent2 --no-pager

Consulter les derniers messages du service :
journalctl -u zabbix-agent2 -n 30 --no-pager

Depuis adm, tester la communication avec l'agent :
zabbix_get -s 192.168.56.11 -k cluster.nodes.online
Si la communication fonctionne, la commande doit renvoyer : 2

A faire :
Verifier l'etat de l'agent, ses journaux et la communication avec le serveur Zabbix.

A ne pas faire :
Ne pas conclure directement que le site est en panne. Une panne de supervision ne signifie pas forcement 
que le site est indisponible.

Escalade :
Contacter le responsable de la supervision si l'agent ne repond toujours pas apres les premieres verifications.
