LOT 4 - CONTROLE SUPPLEMENTAIRE

Choix du probleme : Saurez-vous si la sonde elle-meme s'arrete ?

Dans un service reparti, l'application peut continuer a fonctionner alors que la supervision d'un noeud
ne remonte plus aucune information. Detecter l'arret de l'agent permet donc d'identifier une perte de supervision.

La surveillance est effectuee sur l'hote n1 a l'aide de l'item interne Zabbix zabbix[host,agent,available], 
qui mesure la disponibilite de l'agent Zabbix. 

Un declencheur nomme "Oreade - Sonde Zabbix n1 indisponible" a ete ajoute avec une severite Average. 
Il signale une indisponibilite de l'agent qui dure depuis trois minutes, afin de detecter une perte de supervision.

L'expression utilisee est :
max(/n1/zabbix[host,agent,available],3m)=0

Un test a ete effectue en arretant l'agent Zabbix sur n1 avec la commande systemctl stop zabbix-agent2. 
L'alerte est alors passee en PROBLEM. Apres le redemarrage de l'agent avec systemctl start zabbix-agent2, 
l'alerte est passee en RESOLVED.

Ce test permet de verifier que Zabbix peut signaler une perte de supervision meme lorsque le site continue de
fonctionner.
