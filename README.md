Projet d'analyse de données SQL : Santé mentale des étudiants internationaux


Par Fabian Romain
Projet guidé inspiré d’un exercice DataCamp, adapté avec mes propres analyses SQL et interprétations statistiques.


⦁ Description :

Ce projet consiste à analyser une base de données contenant des informations sur des étudiants internationaux et domestiques d'une université japonaise. L'objectif était de déterminer si il y a ou non un impact causé par la durée de séjour (stay) sur les scores moyens de santé mentale des étudiants internationaux, mesurés à l'aide de trois test : 

- PHQ‑9 → score de dépression
- SCS → score de social connectedness
- ASISS → score de stress acculturatif



⦁ Mandat :

 Explorer et analyser les données étudiants internationaux
Étapes réalisées : 
- Filtrage des étudiants internationaux (WHERE inter_dom = 'Inter')
- Regroupement des données par durée de stay (GROUP BY stay)
- Calculer le nombre d'étudiants internationaux par catégorie (COUNT(*))
- Calculer le AVG des trois test et arrondir les moyenne à deux décimales (ROUND(AVG...,2))
- Éxécuter la commande SQL pour faire sortir un tableau de 9 lignes
- Utiliser les alias demandés à l'aide de AS
- Trier les résultats en ordre décroissant de durée stay (ORDER BY stay DESC)



⦁ Résultats :

Les résultats du tableau suggèrent que la durée de séjour (stay) joue effectivement un rôle  important dans l'adaptation culturelle et psychologique des étudiant internationaux.



⦁ Technologies utilisées:
- SQL
- Jupyter Notebook / DataLab





⦁ Commentaires personnels :

Ce projet m'a permis de renforcer mes compétences en rédaction de requêtes  SQL complexes (aggrégation, filtrage, alias et tri). Il m'a également permis de mieux analyser statistiquement des données réélles.




