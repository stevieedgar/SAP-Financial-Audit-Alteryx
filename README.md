# 🚀 SAP Financial Audit & Data Reconciliation (Alteryx)

Ce projet présente une solution automatisée d'audit comptable développée avec **Alteryx**. Il permet de transformer des extractions brutes du système **SAP** en un Grand Livre auditable et de réaliser un rapprochement automatique avec la Balance Générale.

##  Objectifs du Projet
1. **Construction d'un Grand Livre enrichi** : Fusionner les données transactionnelles et référentielles pour obtenir une vision complète (Libellés, Codes Users, Noms d'entités).
2. **Contrôle de Cohérence (Data Integrity)** : Identifier instantanément les écarts de solde entre le Grand Livre (GL) et la Balance Générale (BG) par compte et par entité.

## Architecture des Données (Sources SAP)
Le workflow traite les tables standards de l'ERP SAP :
* **ACDOCA (Universal Journal)** : Lignes de pièces comptables (Montants, Comptes, Sens S/H).
* **BKPF (Header)** : En-têtes de pièces (Dates, Utilisateurs, Statuts `BSTAT`).
* **SKAT / T001 / T003T** : Référentiels pour les libellés de comptes, noms de sociétés et types de journaux.
* **USR02** : Analyse des types d'utilisateurs pour classifier les écritures en **Manuel** vs **Automatique**.

##  Logique du Workflow Alteryx
Le traitement est divisé en 4 étapes clés :
1.  **Ingestion & Data Cleaning** : Filtrage des statuts de pièces pertinents et normalisation des formats de date (yyyy-mm-dd).
2.  **Jointures Complexes (Blended Data)** : Utilisation de l'outil `Join` pour réassocier les lignes (`ACDOCA`) à leurs en-têtes (`BKPF`) et aux référentiels métiers.
3.  **Moteur de Calcul** : Conversion des indicateurs de sens (Débit/Crédit) en valeurs numériques pour calculer le solde net par compte.
4.  **Audit de Rapprochement** : Comparaison ligne à ligne entre le calcul issu du GL et les montants de la BG.

## Aperçu du Workflow
![Workflow Alteryx](./Screenshots/TP1.PNG)
*(Capture d'écran montrant l'enchaînement des outils de préparation et de jointure)*

##  Résultats & Livrables
Le projet génère en sortie un fichier de contrôle prêt pour l'audit :
* **Grand Livre Enrichi** : Contient l'analyse Manuel/Auto et tous les libellés nécessaires à l'analyse.
* **Table de Réconciliation (Output Final)** : Un tableau de bord listant les écarts. 
    * *Exemple de résultat obtenu :*
| Entité | N° Compte | Libellé Compte | Solde_GL | Solde_BG | Ecart | Statut |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| F183 | 0005149907 | Banques décompensation | -15442.31 | 15442.31 | 0 | **OK** |
| F027 | 0007818005 | Repr Prov pr autr risques | -1850.66 | 1850.66 | 0 | **OK** |

**Note :** Le statut **OK** garantit une intégrité parfaite des données pour la clôture comptable.
