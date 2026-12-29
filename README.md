# 📦 Analyse d'approvisionnement : distributeur régional
 
> Projet d'entraînement sur la gestion des stocks et l'approvisionnement, réalisé sous Excel.
> Je me suis mis dans la peau d'un approvisionneur chez un distributeur fictif (Entreprise X, 4 magasins).
 
---
 
## 🎯 Le contexte
 
L'objectif d'un approvisionneur : garder les rayons pleins sans immobiliser trop de trésorerie. Donc éviter à la fois les **ruptures** et les **surstocks**.
 
**Données :** 47 articles · 4 magasins (188 lignes article-magasin) · 90 jours de ventes · 92 commandes fournisseurs. Date d'analyse : 23/12/2026.
 
---
 
## 🔍 Ma démarche
 
- Calcul pour chaque article et chaque magasin : **consommation moyenne par jour**, **stock de sécurité** (7 jours), **point de commande** et **quantité à commander** pour couvrir 21 jours, arrondie au conditionnement.
- Prise en compte des **commandes déjà en route** : je compare le stock physique **plus** l'en-cours au point de commande, pour ne pas commander deux fois.
- Classement **ABC** (loi de Pareto) pour prioriser les articles.
- **Fiabilité des fournisseurs** mesurée par les retards de livraison.
- **Démarque** valorisée au prix d'achat HT, puis rapportée au chiffre d'affaires de chaque magasin.
- Recherche de la **cause probable de chaque rupture**.
 
---
 
## 📊 Résultats clés
 
| Indicateur | Valeur |
|---|---|
| Lignes article-magasin en rupture | **8** |
| Lignes article-magasin à commander | **33** |
| Unités à commander | **4 024** |
| Trésorerie en surstock (plus de 90 jours) | **2 385 €** |
| Démarque | **518 unités, 1 391 €** |
| Taux de démarque (sur le CA HT) | **0,44 %** |
| Retard moyen du fournisseur le moins fiable | **6,4 jours** |
 
---
 
## 💡 Ce que ça révèle
 
**Les 8 ruptures n'ont pas une seule cause.** Le total fait 9, car les chocolats en cumulent deux.
 
| Cause probable | Ruptures | Ce que je propose |
|---|---|---|
| Pic de demande (champagne, foie gras, chocolats, piles) | 4 | Préparer les fêtes plus tôt, avec les ventes de l'année précédente et le délai fournisseur |
| Stock informatique faux (bière dans 2 magasins, chocolats) | 3 | Recompter et corriger le stock, car le système croit qu'il en reste |
| Commande tardive ou insuffisante (papier toilette dans 2 magasins) | 2 | Commander plus tôt et en plus grande quantité : les 56 unités en route couvrent moins d'une semaine de ventes |
 
Je parle de pic quand les ventes des 15 derniers jours dépassent 1,75 fois la normale. Les ratios forment deux groupes bien séparés (0,74 à 1,08, puis 1,92 à 2,50), donc la conclusion ne dépend pas du seuil exact.
 
**La démarque est très concentrée.** Trois articles (chocolats, bière, eau) font **76 %** de la perte. Je propose un comptage hebdomadaire de ces articles, à espacer quand l'écart diminue. Les causes restent à vérifier sur le terrain : vol, casse, ou confusion entre le pack et l'unité.
 
**Les petits magasins sont les plus touchés.** En euros, les quatre magasins semblent proches. Rapporté au chiffre d'affaires, Arras (0,55 %) et Valenciennes (0,54 %) sont nettement au-dessus de Lille (0,32 %).
 
**2 385 €** dorment dans des produits d'été qui ne se vendent presque plus en décembre.
 
**Un fournisseur livre avec 6,4 jours de retard en moyenne**, mais seulement sur des articles de classe B et C. Une rupture sur 8 le concerne (les piles).
 
---
 
## 🛠️ Outils
 
`Excel` · SOMME.SI.ENS · RECHERCHEV · FILTRE · SI imbriqués · Tableaux croisés dynamiques · Mise en forme conditionnelle
 
---
 
## ⚠️ Limites
 
- Données fictives et modèle simplifié. L'objectif est de montrer le **raisonnement d'approvisionnement**, pas de reproduire un ERP.
- La consommation est une moyenne sur 90 jours, donc le modèle réagit mal aux produits saisonniers. Par exemple, il propose 60 unités de foie gras et de chocolats qui arriveraient vers le 6 janvier, après les fêtes. Je ne validerais pas ces lignes.
- Le franco de port n'est pas encore pris en compte dans les quantités.
- Les dates d'inventaire vont du 8 novembre au 20 décembre selon les lignes, donc la comparaison de la démarque entre magasins reste indicative.
