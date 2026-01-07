# Waze Churn Prediction — Proof of Concept (PoC)
**Responsible AI for Decision Support**

---

## 1. Contexte du projet

Waze est une application de navigation communautaire dont la valeur repose fortement sur l’engagement et la rétention de ses utilisateurs. Dans un contexte de croissance, la prévention du churn (abandon de l’application) constitue un enjeu stratégique majeur.

Ce projet s’inscrit dans une initiative visant à explorer comment l’intelligence artificielle peut **soutenir les équipes produit** dans l’identification précoce des utilisateurs à risque, afin de proposer des actions de rétention ciblées et améliorer l’expérience utilisateur.

---

## 2. Problème d’affaires

Les équipes produit disposent de données comportementales riches, mais peinent à :

- Identifier rapidement les utilisateurs susceptibles de churn  
- Prioriser les actions de rétention de manière efficace  
- Comprendre les signaux comportementaux associés au churn  

L’enjeu n’est pas d’automatiser les décisions, mais de **mieux orienter les efforts humains** à l’aide d’outils analytiques.

---

## 3. Objectif de la preuve de concept (PoC)

> **Ce PoC vise à construire un modèle de prédiction de churn mensuel pour aider l’équipe produit à identifier les utilisateurs à risque, afin de proposer des actions de rétention ciblées.**

L’objectif principal est d’évaluer la **faisabilité**, la **pertinence** et les **limites** d’une approche basée sur l’IA dans un cadre d’aide à la décision.
Dans le cadre de ce PoC, le score vise notamment à **identifier un sous-ensemble prioritaire d’utilisateurs** (par exemple les **20 % présentant le risque de churn le plus élevé**), afin de concentrer les efforts d’analyse et de rétention.

---

## 4. Hypothèse du PoC

L’hypothèse est que **certains signaux comportementaux liés à l’engagement et à la régularité d’utilisation** permettent d’anticiper un risque accru de churn à court terme.

---

## 5. Périmètre du PoC

### Inclus
- Production d’un **score de churn par utilisateur** (probabilité de churn)  
- Analyse exploratoire des données (EDA) à un niveau PoC  
- Modélisation **simple et interprétable**  
- Analyse des risques et limites (IA responsable)

### Exclu
- Déploiement en production  
- Automatisation des décisions  
- Mise en œuvre de campagnes de rétention  
- Optimisation business ou temps réel  

Le PoC est volontairement limité afin de **réduire les risques** et **faciliter la prise de décision**.

---

## 6. Critères de succès du PoC

Le PoC est considéré comme concluant si :

- le score est jugé **utile** par l’équipe produit pour la priorisation des analyses,  
- les résultats sont **compréhensibles et explicables** pour des parties prenantes non techniques,  
- le score peut être utilisé **sans automatisation des décisions**.
Ces critères visent à évaluer la valeur du PoC avant toute décision d’investissement ou d’industrialisation

---

## 7. Données utilisées

Le PoC s’appuie sur un jeu de données comportementales mensuelles comprenant environ **15 000 utilisateurs**.

### Variable cible
- `label` :
  - `retained` — utilisateur actif  
  - `churned` — utilisateur ayant cessé d’utiliser l’application  

La distribution est **déséquilibrée** (environ **82 % retained / 18 % churned**), ce qui est représentatif des problématiques de churn réelles.

### Exemples de variables explicatives
- `sessions` : niveau d’engagement mensuel  
- `activity_days` : régularité d’utilisation  
- `drives` : nombre de trajets effectués  
- `n_days_after_onboarding` : ancienneté de l’utilisateur  

---

## 8. Exploration des données (EDA)

Une exploration préliminaire des données a été réalisée afin d’évaluer leur **qualité**, leur **structure** et leurs **limites** dans un contexte PoC.

Principales observations :
- Présence d’environ **700 valeurs manquantes** sur la variable cible  
- Quelques valeurs nulles sur certaines variables comportementales  
- Données **exploitables pour un PoC**, mais **bloquantes pour un déploiement direct** sans analyses complémentaires  

Ces limites sont compatibles avec un PoC exploratoire et constituent un **signal de maturité méthodologique**, justifiant une utilisation prudente des résultats.

Dans le cadre de ce PoC, les observations sans valeur de churn (label) sont exclues de l’analyse, ce qui est acceptable à un stade exploratoire mais nécessiterait un traitement dédié avant toute industrialisation.
---

## 9. Approche IA proposée

- Modèle de classification binaire produisant un **score de churn**  
- Priorité donnée à des **modèles interprétables** (ex. régression logistique)  
- Absence volontaire d’optimisation poussée afin d’éviter toute illusion de performance  
- Utilisation de variables comportementales **compréhensibles par les équipes métier**

L’objectif n’est pas la performance maximale, mais la **compréhension, l’explicabilité et la faisabilité**.

---

## 10. IA responsable — Principes appliqués

### Biais potentiels
Les utilisateurs peu actifs peuvent être classés à risque de churn alors qu’ils utilisent l’application de manière occasionnelle mais satisfaisante.

### Rôle de l’humain
Le score de churn est utilisé comme un **outil d’aide à la priorisation**, la décision finale d’intervention restant à la discrétion de l’équipe produit.

### Transparence et explicabilité
Le recours à des variables comportementales simples permet d’expliquer les scores de churn à partir de facteurs compréhensibles par les équipes métier.

### Risques d’usage
Une surconfiance dans le score de churn pourrait conduire à des actions inadaptées si les limites du modèle ne sont pas prises en compte.

---

## 11. Résultats attendus et usage produit

Le PoC permet de :
- Identifier des utilisateurs à risque de churn  
- Prioriser les efforts de rétention  
- Mieux comprendre les facteurs associés au churn  
- Tester la valeur ajoutée de l’IA à **faible risque**

Dans un contexte opérationnel, le score pourrait être utilisé pour **prioriser des analyses produit**, orienter des **investigations ciblées** ou alimenter des **tests exploratoires**, **sans déclencher automatiquement d’actions** auprès des utilisateurs.

---

## 12. Conclusion du PoC

Cette preuve de concept démontre qu’il est faisable de construire un score de churn mensuel à partir de données comportementales afin de soutenir les équipes produit dans l’identification des utilisateurs à risque.

Toutefois, les limites liées à la qualité et à la représentativité des données, ainsi que les risques de biais et de surinterprétation, justifient une utilisation prudente du score dans un cadre d’aide à la décision.

**Décision PoC : poursuivre avec ajustements (GO conditionnel)**  
Ce PoC constitue une **base de réflexion pertinente** avant toute décision d’industrialisation.

---

## 13. Schéma conceptuel

**Flux conceptuel :**  
<img width="1065" height="323" alt="image" src="https://github.com/user-attachments/assets/8f6eeb16-d9f5-4175-a9dd-a1467ffd5458" />


---

## 14. Prochaines étapes possibles

- Enrichissement des données  
- Analyse plus fine des segments utilisateurs  
- Encadrement formel de l’usage du score  
- Évaluation continue des risques et impacts  

---
