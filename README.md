# Pipeline BI : de AdventureWorks2025 à un tableau de bord Power BI

## Objectif général

Ce projet met en place une **pipeline BI complète** : extraire les données opérationnelles de la base **AdventureWorks2025**, les transformer et les charger dans un **entrepôt de données** (`LightAdventureWorksDW`) modélisé en étoile, puis les exploiter dans un **tableau de bord Power BI**.

Il couvre toute la chaîne de traitement :

1. **Source** : base OLTP AdventureWorks2025
2. **ETL** : packages SSIS développés sous Visual Studio
3. **Entrepôt de données** : LightAdventureWorksDW, hébergé sur SQL Server (géré avec SSMS)
4. **Restitution** : reporting et visualisation avec Power BI

Projet réalisé dans le cadre des TP2 et TP3 (ESI, 3A).

---

## Schéma de la pipeline

```mermaid
flowchart LR
    subgraph SRC["SOURCE"]
        A[("AdventureWorks2025<br/>(OLTP)")]
        A1["Sales.SalesOrderDetail<br/>Sales.SalesOrderHeader<br/>Sales.Customer"]
        A2["Person.Person, Address,<br/>EmailAddress, StateProvince,<br/>CountryRegion"]
        A3["Production.Product, ..."]
        A --- A1
        A --- A2
        A --- A3
    end

    subgraph ETL["ETL : Visual Studio (SSIS)"]
        E1["ETL Customer"]
        E2["ETL Product"]
        E3["ETL Date"]
        E4["ETL InternetSales<br/>(table de faits)<br/>Colonne dérivée + 3 Lookups"]
    end

    subgraph DW["ENTREPÔT : SQL Server (SSMS)"]
        D[("LightAdventureWorksDW")]
        D1["Customers"]
        D2["Products"]
        D3["Dates"]
        F["InternetSales<br/>(faits)"]
        D --- D1
        D --- D2
        D --- D3
        D --- F
    end

    subgraph BI["RESTITUTION"]
        P["Power BI Desktop<br/>Modèle + Dashboard"]
    end

    A2 --> E1 --> D1
    A3 --> E2 --> D2
    E3 --> D3
    A1 --> E4
    D1 -. "CustomerKey" .-> E4
    D2 -. "ProductKey" .-> E4
    D3 -. "DateKey" .-> E4
    E4 --> F
    D --> P
```

> Les flèches pointillées représentent les **Lookups** : le package de la table de faits récupère les clés de substitution des dimensions déjà alimentées.

---

## Outils utilisés

| Outil | Rôle |
|---|---|
| **SQL Server** | Hébergement des deux bases (source et entrepôt) |
| **SSMS** (SQL Server Management Studio) | Restauration de la source, création et administration de l'entrepôt, vérifications SQL |
| **Visual Studio + SSIS** | Développement des packages ETL (dimensions et table de faits) |
| **Power BI Desktop** | Modélisation et tableau de bord |

---

## 1. Source de données : AdventureWorks2025

La base **AdventureWorks2025** est l'exemple OLTP fourni par Microsoft (société fictive de vente de vélos et d'accessoires).

### Comment l'ingérer dans SQL Server

1. Télécharger la sauvegarde `AdventureWorks2025.bak` (version OLTP) depuis la documentation Microsoft : <https://learn.microsoft.com/sql/samples/adventureworks-install-configure>
2. Placer le fichier `.bak` dans le dossier de sauvegarde de l'instance SQL Server (par exemple `C:\Program Files\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Backup`).
3. Dans **SSMS** : clic droit sur **Bases de données → Restaurer la base de données…**
4. Choisir **Périphérique**, sélectionner le fichier `.bak`, puis **OK**.
5. Vérifier que la base apparaît et que les schémas `Sales`, `Person` et `Production` contiennent des données.

Alternative en T-SQL :

```sql
RESTORE DATABASE AdventureWorks2025
FROM DISK = N'C:\...\Backup\AdventureWorks2025.bak'
WITH RECOVERY;
```

> Le fichier `.bak` n'est pas versionné dans ce dépôt (trop volumineux).

---

## 2. Destination : LightAdventureWorksDW

`LightAdventureWorksDW` est un entrepôt de données **allégé en schéma en étoile**, créé dans SQL Server avec SSMS.

| Table | Type | Contenu |
|---|---|---|
| `Customers` | Dimension | Clients (nom, e-mail, adresse, ville, pays) |
| `Products` | Dimension | Produits, sous-catégories, catégories |
| `Dates` | Dimension | Calendrier (mois, trimestre, année) |
| `InternetSales` | Table de faits | Ventes Internet : `OrderQuantity`, `SalesAmount` + clés étrangères |

```mermaid
erDiagram
    Customers ||--o{ InternetSales : "CustomerKey"
    Products  ||--o{ InternetSales : "ProductKey"
    Dates     ||--o{ InternetSales : "DateKey"
    InternetSales {
        int InternetSalesKey PK
        int CustomerKey FK
        int ProductKey FK
        int DateKey FK
        int OrderQuantity
        numeric SalesAmount
    }
```

---

## 3. Processus ETL (Visual Studio / SSIS)

Chaque table de l'entrepôt est alimentée par **son propre package SSIS**. Ordre d'exécution à respecter :

1. **Dimensions** : `Customers`, `Products`, `Dates`
2. **Table de faits** : `InternetSales` (elle a besoin des clés des dimensions)

| Package | Cible | Principe |
|---|---|---|
| ETL Customer | `Customers` | Jointure de `Person`, `Address`, `EmailAddress`, `StateProvince`, `CountryRegion` et `Customer` ; tri des données |
| ETL Product | `Products` | Extraction des produits avec leur catégorie ; l'ID source est conservé comme clé |
| ETL Date | `Dates` | Alimentation du calendrier |
| ETL InternetSales | `InternetSales` | Colonne dérivée (`SalesAmount = UnitPrice * OrderQty`, cast de `DueDate` en `FullDateN`), puis 3 Lookups (Products, Dates, Customers) |

### Détail de chaque ETL avec captures

Le détail pas à pas de chaque package (requêtes, transformations, mappages, résultats d'exécution) est dans le dossier ETL :

**[etl/README.md](etl/README.md)**

### Points clés de la table de faits

- Les clés étrangères de la table de faits sont les **clés de substitution** récupérées par les Lookups, et non les ID de la source.
- `Dates` : jointure `FullDateN → FullDate` (le cast évite l'erreur de types différents), clé récupérée : `DateKey`.
- `Customers` : jointure `CustomerID → CustomerAlternateKey`, clé récupérée : `CustomerKey`.
- `InternetSalesKey` est auto-incrémentée (IDENTITY) et reste sur `<ignorer>` dans le mappage de la destination.
- **Résultat** : **31 368 lignes** chargées dans `InternetSales` (18 508 clients, 295 produits, 1 124 dates).

---

## 4. Visualisation : Power BI

Power BI se connecte directement à `LightAdventureWorksDW` (mode Importer). Les relations du modèle sont de type un-à-plusieurs, des dimensions vers la table de faits.

Mesures DAX :

```DAX
Total Ventes = SUM(InternetSales[SalesAmount])
Quantité Vendue = SUM(InternetSales[OrderQuantity])
```

Visuels du tableau de bord :

| Visuel | Information |
|---|---|
| Histogramme | Total des ventes par année |
| Anneau | Répartition des ventes par catégorie de produit |
| Barres | Produits les plus vendus (Top 10) |
| Carte | Ventes par ville |

![Dashboard Power BI](images/dashboard.png)

> Les dates du modèle proviennent de `DueDate` (date d'échéance de la commande) : les analyses temporelles reflètent donc cette date.

---

## Structure du dépôt

```
.
├── README.md                 ← ce fichier
├── etl/
│   ├── README.md             ← détail de chaque ETL
│   └── images/               ← captures des packages SSIS
├── images/
│   └── dashboard.png
└── (optionnel) sql/, powerbi/, ssis/
```

## Reproduire le projet

1. Restaurer **AdventureWorks2025** dans SQL Server (section 1).
2. Créer la base **LightAdventureWorksDW** et ses tables (SSMS).
3. Ouvrir la solution dans **Visual Studio** et exécuter les packages : dimensions d'abord, puis `InternetSales`.
4. Vérifier les volumes :
   ```sql
   SELECT COUNT(*) FROM LightAdventureWorksDW.dbo.InternetSales;
   ```
5. Ouvrir Power BI Desktop, se connecter à `LightAdventureWorksDW` et créer ou ouvrir le rapport.
