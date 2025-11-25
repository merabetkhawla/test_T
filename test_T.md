#Données d'étalonnage :
#Concentrations BSA (mg/ml) : [0.05 0.1  0.15 0.2  0.25 0.3  0.35 0.4  0.45 0.5 ]
#DO mesurées : [0.056 0.081 0.128 0.185 0.23  0.281 0.327 0.36  0.422 0.41 ]

#---Résultats de la régression linéaire---
#Équation de la droite : DO = 0.8739 × [BSA] + 0.007667
#Coefficient de corrélation (R²) : 0.9855
#P-value : 0.000000
#---Densités optiques mesurées---
#Groupe Tm : [2.042 2.321 2.224 2.169 2.16  2.5   2.311]
#Groupe D1 : [2.319 1.503 1.68  1.679 1.414]
#Groupe D2 : [1.525 2.319 1.532 1.802 1.838]

#---Concentrations calculées (mg/ml)---
#Groupe Tm : [2.32777393 2.64701803 2.53602635 2.47309293 2.46279473 2.85183773
# 2.63557559]
# Moyenne : 2.562 ± 0.168

#Groupe D1 : [2.64472954 1.71102635 1.91355756 1.91241331 1.60918863]
# Moyenne : 1.958 ± 0.406

#Groupe D2 : [1.73619972 2.64472954 1.74420943 2.05315534 2.09434813]
# Moyenne : 2.055 ± 0.370

#============================================================
#TEST T DE STUDENT : Tm vs D1
#============================================================

#Statistique t : 3.5833
#P-value : 0.0050

#Statistique t : -0.3924
#P-value : 0.7050

#✓ Résultat SIGNIFICATIF (p < 0.05)
# → Les concentrations de BSA sont significativement différentes entre Tm et D1

#✗ Résultat NON significatif (p ≥ 0.05)
# → Pas de différence significative entre Tm et D2

#Moyenne Tm : 2.562 mg/ml
#Moyenne D1 : 1.958 mg/ml
#Différence : 0.604 mg/ml
#Moyenne D2 : 2.055 mg/ml
#Différence : 0.507 mg/ml