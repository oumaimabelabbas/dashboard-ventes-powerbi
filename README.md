# Dashboard Ventes (Power BI)

Pipeline ETL et tableau de bord Power BI de pilotage de la performance commerciale.

## Objectif
Suivre les ventes par fournisseur, par produit et par mois.

## Pipeline ETL
Les données sont extraites de fichiers Excel, nettoyées et transformées avec Power Query, puis chargées dans le modèle de données Power BI. Une colonne calculée « Montant » a été créée en DAX.

## Visuels
Treemap du montant par fournisseur, diagrammes à barres du montant par mois et du pourcentage des ventes par produit, diagramme circulaire de la quantité vendue par fournisseur, filtres (slicers) par fournisseur et par produit.

## Constats clés
Better bodies est le premier fournisseur avec 141 425 de montant, devant harbinger (85 812).
Les vestes représentent 28,81 % des ventes, suivies des tapis de sol souples (18,59 %).
Le montant mensuel est le plus élevé en janvier (35 981).

## Outils
Power BI, Power Query, DAX

## Aperçu
![Dashboard Ventes](dashboard-ventes.png)

## Fichier
dashboard-ventes.pbix
