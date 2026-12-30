# Reconstruction CT à vues limitées (30 angles)

Projet réalisé à CentraleSupélec par Abdessamad Elkihel et Zakaria Ennoumi ,
encadré par Alexandre Bousse.

![Résultats](images_simples.png)

## Méthodes
Variation totale, ADMM, ADMM à rho adaptatif et ADMM linéarisé (Nien & Fessler), en PyTorch.

## Résultat
Erreur relative : de 11,5 % (sans régularisation) à 7,4 % (ADMM linéarisé), sur données simulées.

## Données
Le fichier XCAT2D_PETCT.mat n'est pas inclus.
