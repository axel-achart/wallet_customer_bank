# Customer Wallet Bank - Risk Scoring System

## English Version

### Project Overview

This project demonstrates a comprehensive risk assessment system for banking clients using SQL-based analysis on a real-world banking dataset. The goal is to evaluate client financial health and automatically assign risk ratings that would guide lending decisions and support strategies.

### Context & Objectives

In banking operations, understanding client risk profiles is essential for making informed decisions about credit products, loan approvals, and customer support. This project applies data analysis techniques to transform raw banking data into actionable insights.

The primary objectives are:

1. Analyze comprehensive banking data to identify key risk indicators
2. Develop a quantitative scoring system based on multiple financial factors
3. Classify clients into five distinct risk categories (A through E)
4. Provide actionable recommendations for each risk segment
5. Demonstrate practical SQL and data analysis capabilities

### What's Included

The project consists of two main analytical notebooks:

**analyse.ipynb** - Data Analysis & Risk Scoring
- Data exploration and quality assessment
- Statistical analysis of key financial metrics
- Development of the risk scoring algorithm
- Creation of the comprehensive risk classification system
- Multi-variable analysis to identify correlations between client characteristics and risk levels

**conclusion.ipynb** - Strategic Insights & Recommendations
- Executive summary of the portfolio risk distribution
- Detailed analysis by age groups and account types
- Identification of priority clients requiring immediate intervention
- Strategic recommendations for each risk category
- Key performance indicators and expected ROI

### Dataset

The dataset consists of over 1,000 anonymized banking client records containing:
- Personal information (age, gender, contact details)
- Account data (account type, balance, opening date)
- Transaction history (type, amount, dates)
- Loan information (amount, status, interest rate, approval date)
- Credit card data (limit, balance, payment history)
- Customer feedback and satisfaction metrics

Source: Kaggle - Comprehensive Banking Database (Public Dataset)
Note: All data is fictional and used for educational purposes only.

### Risk Classification System

The system evaluates clients across five dimensions:

- **Score de Solde (0-15 points)**: Account health assessment
- **Score de Prêt (0-20 points)**: Loan history evaluation
- **Score de Crédit (0-20 points)**: Credit utilization patterns
- **Score Feedback (0-15 points)**: Customer satisfaction signals
- **Score Transaction (0-5 points)**: Transaction pattern analysis

Classification:
- Class A (0-20): Highly reliable clients
- Class B (21-40): Reliable clients
- Class C (41-60): Acceptable risk clients
- Class D (61-80): Clients requiring monitoring
- Class E (81-100): High-risk clients requiring intervention

### How to Run

Prerequisites:
- Python 3.8+

Installation:
```bash
pip install -r requirements.txt
```

Execution:
1. Start with `analyse.ipynb`
2. Follow with `conclusion.ipynb`

The notebooks are fully documented with French commentary and can be executed independently after the initial analysis run.

### Key Features

- SQL-based analysis for data manipulation and querying
- Automated risk scoring with weighted criteria
- Comprehensive statistical reporting
- Strategic recommendations by client segment
- Production-ready risk classification system

### Personal Learning Objectives

This project represents a practical exploration into data analysis, SQL optimization, and business intelligence. It combines technical skill development with domain knowledge in financial risk assessment. The project demonstrates the ability to transform complex data into meaningful business insights that drive decision-making.

---

# Wallet Customer Bank - Système de Notation de Risque

## Version Française

### Vue d'ensemble du projet

Ce projet démontre un système complet d'évaluation des risques clients bancaires basé sur l'analyse SQL de données bancaires réelles. L'objectif est d'évaluer la santé financière des clients et d'attribuer automatiquement des notations de risque qui guident les décisions de crédit et les stratégies de support client.

### Contexte et objectifs

Dans les opérations bancaires, comprendre les profils de risque des clients est essentiel pour prendre des décisions éclairées concernant les produits de crédit, l'approbation des prêts et le support client. Ce projet applique des techniques d'analyse de données pour transformer les données bancaires brutes en informations exploitables.

Les objectifs principaux sont :
1. Analyser les données bancaires complètes pour identifier les indicateurs clés de risque
2. Développer un système de notation quantitatif basé sur plusieurs facteurs financiers
3. Classifier les clients en cinq catégories de risque distinctes (A à E)
4. Fournir des recommandations exploitables pour chaque segment de risque
5. Démontrer les compétences pratiques en SQL et analyse de données

### Contenu du projet

Le projet comprend deux carnets d'analyse principaux :

**analyse.ipynb** - Analyse des données et notation de risque
- Exploration et évaluation de la qualité des données
- Analyse statistique des métriques financières clés
- Développement de l'algorithme de notation de risque
- Création du système complet de classification des risques
- Analyse multivariée pour identifier les corrélations entre les caractéristiques des clients et les niveaux de risque

**conclusion.ipynb** - Insights stratégiques et recommandations
- Résumé exécutif de la distribution des risques du portefeuille
- Analyse détaillée par groupes d'âge et types de compte
- Identification des clients prioritaires nécessitant une intervention immédiate
- Recommandations stratégiques pour chaque catégorie de risque
- Indicateurs clés de performance et ROI attendu

### Dataset
L'ensemble de données comprend plus de 1 000 dossiers clients bancaires anonymisés contenant :
- Informations personnelles (âge, sexe, coordonnées)
- Données de compte (type de compte, solde, date d'ouverture)
- Historique des transactions (type, montant, dates)
- Informations sur les prêts (montant, statut, taux d'intérêt, date d'approbation)
- Données de carte de crédit (limite, solde, historique de paiement)
- Retours et métriques de satisfaction client

Source : Kaggle "Comprehensive Banking Database (Dataset public)"
Note : Toutes les données sont fictives et utilisées à des fins éducatives uniquement.

### Système de classification des risques

Le système évalue les clients selon cinq dimensions :

- **Score de Solde (0-15 points)** : Évaluation de la santé du compte
- **Score de Prêt (0-20 points)** : Évaluation de l'historique des prêts
- **Score de Crédit (0-20 points)** : Modèles d'utilisation du crédit
- **Score Feedback (0-15 points)** : Signaux de satisfaction client
- **Score Transaction (0-5 points)** : Analyse des modèles de transaction

Classification :
- Classe A (0-20) : Clients très fiables - Accès prioritaire
- Classe B (21-40) : Clients fiables - Conditions standards
- Classe C (41-60) : Clients à risque acceptable - Conditions normales
- Classe D (61-80) : Clients à surveiller - Suivi mensuel recommandé
- Classe E (81-100) : Clients à haut risque - Intervention requise

### Comment utiliser

Prérequis :
- Python 3.8+

Installation :
```bash
pip install -r requirements.txt
```

Exécution :
1. Commencez par `analyse.ipynb`
2. Poursuivez avec `conclusion.ipynb`

Les carnets sont entièrement documentés avec des commentaires en français et peuvent être exécutés indépendamment après la première analyse.

### Caractéristiques principales

- Analyse basée sur SQL pour la manipulation et l'interrogation des données
- Notation de risque automatisée avec critères pondérés
- Rapports statistiques complets
- Recommandations stratégiques par segment de client
- Système de classification des risques prêt pour la production

### Objectifs d'apprentissage personnels

Ce projet représente une exploration pratique de l'analyse de données, de l'optimisation SQL et de l'intelligence d'affaires. Il combine le développement de compétences techniques avec une connaissance du domaine dans l'évaluation des risques financiers. Le projet démontre la capacité à transformer des données complexes en informations commerciales significatives qui pilotent la prise de décision.

Ce travail reflète ma curiosité pour les applications concrètes des données, mon ambition de maîtriser les outils d'analyse modernes, et ma volonté d'apprendre des domaines complexes comme la gestion des risques financiers. C'est une étape dans mon développement professionnel en tant qu'analyste de données.