# Entrepôt de données : LightAdventureWorksDW

Ce dossier présente la **source** (AdventureWorks2025) et la **destination** (LightAdventureWorksDW), ainsi que le **schéma en étoile** de l'entrepôt. Les deux bases sont hébergées sur SQL Server (instance `localhost\SQLEXPRESS`) et administrées avec **SSMS**.

```mermaid
flowchart LR
    A[("AdventureWorks2025<br/>Source OLTP")] -- "ETL SSIS" --> B[("LightAdventureWorksDW<br/>Entrepôt en étoile")] --> C["Power BI"]
```

---

## 1. Source : AdventureWorks2025

Base OLTP de Microsoft (société fictive de vente de vélos et d'accessoires). Les schémas utilisés dans ce projet :

| Schéma | Tables utilisées | Utilisation |
|---|---|---|
| `Sales` | `SalesOrderDetail`, `SalesOrderHeader`, `Customer` | Table de faits, dates, clients |
| `Person` | `Person`, `Address`, `EmailAddress`, `BusinessEntityAddress`, `StateProvince`, `CountryRegion` | Dimension Customers |
| `Production` | Produits, sous-catégories, catégories | Dimension Products |

![Source AdventureWorks2025](Data_source.jpeg)

### Restauration de la base
1. Télécharger `AdventureWorks2025.bak` (version OLTP) : <https://learn.microsoft.com/sql/samples/adventureworks-install-configure>
2. Dans **SSMS** : clic droit sur **Bases de données → Restaurer la base de données…**
3. Choisir **Périphérique**, sélectionner le fichier `.bak`, puis **OK**.

---

## 2. Destination : LightAdventureWorksDW

Base créée dans SSMS (**clic droit sur Bases de données → Nouvelle base de données**), puis les tables de dimensions et de faits.

![Destination LightAdventureWorksDW](Data_destination.jpeg)

---

## 3. Schéma en étoile

Une table de faits centrale (`InternetSales`) reliée à trois dimensions par des clés de substitution.

![Schéma en étoile](Schema_etoile.jpeg)

```mermaid
erDiagram
    Customers ||--o{ InternetSales : "CustomerKey"
    Products  ||--o{ InternetSales : "ProductKey"
    Dates     ||--o{ InternetSales : "DateKey"

    Customers {
        int CustomerKey PK
        int CustomerAlternateKey
        string FullName
        string Address
        string EmailAddress
        string City
        string StateProvince
        string CountryRegion
    }
    Products {
        int ProductKey PK
        string ProductName
        string Color
        string Size
        string SubcategoryName
        string CategoryName
    }
    Dates {
        int DateKey PK
        date FullDate
        string MonthNumberName
        int CalendarQuarter
        int CalendarYear
    }
    InternetSales {
        int InternetSalesKey PK
        int CustomerKey FK
        int ProductKey FK
        int DateKey FK
        int OrderQuantity
        numeric SalesAmount
    }
```

### Dimensions

| Table | Clé primaire | Clé métier (source) | Principaux attributs | Lignes |
|---|---|---|---|---|
| `Customers` | `CustomerKey` | `CustomerAlternateKey` (= `CustomerID`) | Nom complet, adresse, e-mail, ville | 18 508 |
| `Products` | `ProductKey` (ID source conservé) | `ProductID` | Nom, couleur, taille, sous-catégorie, catégorie | 295 |
| `Dates` | `DateKey` | `FullDate` | Mois, trimestre, année | 1 124 |

### Table de faits

| Table | Clé primaire | Clés étrangères | Mesures | Lignes |
|---|---|---|---|---|
| `InternetSales` | `InternetSalesKey` (IDENTITY) | `CustomerKey`, `ProductKey`, `DateKey` | `OrderQuantity`, `SalesAmount` | 31 368 |

- **Granularité** : une ligne par ligne de commande (`SalesOrderDetail`).
- `SalesAmount` est calculée dans l'ETL : `UnitPrice * OrderQty`.
- La date du modèle provient de `DueDate` (date d'échéance de la commande).

---

## 4. Clés de substitution

Les clés étrangères de la table de faits ne sont pas les ID de la source. Elles sont récupérées par les **Lookups** SSIS :

| Dimension | Jointure dans le Lookup | Clé récupérée |
|---|---|---|
| Products | `ProductID` → `ProductKey` | `ProductKey` |
| Dates | `FullDateN` → `FullDate` | `DateKey` |
| Customers | `CustomerID` → `CustomerAlternateKey` | `CustomerKey` |

Le détail est dans [ETL/README.md](../ETL/README.md).

---

## 5. Requêtes de vérification

```sql
USE LightAdventureWorksDW;

SELECT COUNT(*) FROM dbo.Customers;      -- 18 508
SELECT COUNT(*) FROM dbo.Products;       -- 295
SELECT COUNT(*) FROM dbo.Dates;          -- 1 124
SELECT COUNT(*) FROM dbo.InternetSales;  -- 31 368

-- Contrôle d'intégrité : aucune ligne de faits sans dimension correspondante
SELECT COUNT(*)
FROM dbo.InternetSales f
LEFT JOIN dbo.Customers c ON f.CustomerKey = c.CustomerKey
LEFT JOIN dbo.Products  p ON f.ProductKey  = p.ProductKey
LEFT JOIN dbo.Dates     d ON f.DateKey     = d.DateKey
WHERE c.CustomerKey IS NULL OR p.ProductKey IS NULL OR d.DateKey IS NULL;  -- doit renvoyer 0
```

[Retour au README principal](../README.md)
