# 📦 Analyse d'approvisionnement — distributeur régional

> Projet d'entraînement sur la gestion des stocks et l'approvisionnement, réalisé sous Excel.
> Je me suis mis dans la peau d'un approvisionneur chez un distributeur fictif (Entreprise X, 4 magasins).

---

## 🎯 Le contexte

L'objectif d'un approvisionneur : garder les rayons pleins sans immobiliser trop de trésorerie. Donc éviter à la fois les **ruptures** et les **surstocks**.

**Données :** ~45 articles · 4 magasins · 90 jours de ventes · historique des commandes fournisseurs.

---

## 🔍 Ma démarche

- Calcul pour chaque article et magasin : **consommation moyenne/jour**, **stock de sécurité**, **point de commande** et **quantité à commander** (arrondie au conditionnement).
- Classement **ABC** (loi de Pareto) pour prioriser les articles.
- Évaluation de la **fiabilité des fournisseurs** via les retards de livraison.
- Détection des **surstocks** et du **stock dormant**.
- Page de **synthèse** avec les indicateurs clés.

---

## 📊 Résultats clés

| Indicateur | Valeur |
|---|---|
| Articles en rupture | **8** |
| Articles à commander | **55** |
| Trésorerie en surstock | **2 385 €** |
| Retard max fournisseur | **6,4 j** |

---

## 💡 Ce que ça révèle

- Un fournisseur livre avec **6 jours de retard** en moyenne, mais seulement sur des articles secondaires (classe B et C). Son impact réel est **limité**.
- Les ruptures sont concentrées sur le **plus gros fournisseur, pourtant fiable**. Le problème n'est donc pas la livraison mais la **prévision de la demande** (pic de fêtes mal anticipé). Une rupture vient aussi de la **démarque**.
- **2 385 €** de trésorerie dorment dans des **produits d'été**, invendus en décembre.

---

## 🛠️ Outils

`Excel` · SOMME.SI.ENS · RECHERCHEV · SI · Tableaux croisés dynamiques · Mise en forme conditionnelle

---

## ⚠️ Limites

Données fictives et modèle simplifié. L'objectif était de montrer le **raisonnement d'approvisionnement** et la manipulation des données, pas de reproduire un ERP.
