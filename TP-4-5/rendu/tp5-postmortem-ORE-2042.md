POSTMORTEM - ORE-2042

1. RESUME
- On a fait un test pour simuler un problème de VIP entre les deux serveurs.
- Zabbix a bien détecté le problème et affiché une alerte.

2. IMPACT
- Le site est resté accessible pendant le test.
- Aucun service n'a été arrêté.

3. CHRONOLOGIE
- Au départ, tout fonctionnait normalement et la VIP était sur n1.
- J'ai ajouté temporairement la VIP sur n2, ce qui a déclenché l'alerte.

4. CAUSE
- Le test a fait croire à Zabbix que les deux serveurs possédaient la VIP.
- Il s'agissait d'une simulation et non d'une vraie panne du réseau.

5. CE QUI A BIEN FONCTIONNE
- Zabbix a détecté le problème.
- Après avoir retiré l'adresse temporaire, la situation est revenue à la normale.

6. CE QUI PEUT ETRE AMELIORE
- Il faudrait mieux sécuriser la gestion de la VIP.
- Il faudrait aussi améliorer la configuration du cluster.

7. ACTIONS A PREVOIR
- Vérifier la configuration de sécurité du cluster.
- Garder une procédure simple pour réagir à ce type d'alerte.

8. CONCLUSION
- Le test a permis de vérifier que notre alerte fonctionne.
- Il reste des améliorations à faire pour rendre le cluster plus sûr.
