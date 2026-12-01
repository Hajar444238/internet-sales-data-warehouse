# Processus ETL (Visual Studio / SSIS)

Ce dossier détaille les **4 packages SSIS** qui alimentent l'entrepôt `LightAdventureWorksDW` à partir de la base source `AdventureWorks2025`.

| Package | Table cible | Type | Flux |
|---|---|---|---|
| [ETL Product](#2-dimension-products) | `Products` | Dimension | Extract → Sort → Load |
| [ETL Customer](#3-dimension-customers) | `Customers` | Dimension | Extract → Colonne dérivée → Load |
| [ETL Date](#4-dimension-dates) | `Dates` | Dimension | Extract → Colonne dérivée → Load |
| [ETL InternetSales](#5-table-de-faits-internetsales) | `InternetSales` | Faits | Extract → Colonne dérivée → 3 Lookups → Load |

> **Ordre d'exécution** : les trois dimensions d'abord, la table de faits ensuite (elle a besoin des clés des dimensions).

---

## 1. Préparation du projet

Création d'un projet **Integration Services** dans Visual Studio, puis de deux gestionnaires de connexions OLE DB :

- **Source** : `localhost\SQLEXPRESS.AdventureWorks2025`
- **Destination** : `localhost\SQLEXPRESS.LightAdventureWorksDW`

| Création du projet | Configuration |
|---|---|
| ![Création](images/00_creation_projet.png) | ![Configuration](images/00_configuration_projet.png) |

| Connexion source | Connexion destination |
|---|---|
| ![Source](images/00_connexion_source.png) | ![Destination](images/00_connexion_destination.png) |

---

## 2. Dimension Products

**Flux** : `Extract Product Data` → `Sort Data` → `Load Product Data`

![Flux ETL Product](Job_dim_produit.jpeg)

### Étapes
1. **Extraction** : requête SQL sur la source AdventureWorks2025 (produit, couleur, taille, sous-catégorie, catégorie).
2. **Tri (Sort)** : tri sur `ProductID` avec **suppression des doublons**.
3. **Chargement** : insertion dans `dbo.Products`. L'identifiant source est conservé comme clé (`ProductKey`), ce qui simplifie le Lookup de la table de faits.

| Source | Tri |
|---|---|
| ![Source](images/product_01_source.png) | ![Tri](images/product_02_tri.png) |

| Destination | Mappage |
|---|---|
| ![Destination](images/product_03_destination.png) | ![Mappage](images/product_04_mappage.png) |

### Vérification
```sql
SELECT * FROM LightAdventureWorksDW.dbo.Products;
```
![Vérification](images/product_05_verification_sql.png)

---

## 3. Dimension Customers

**Flux** : `Extract Customer Data` → `Colonne dérivée` → `Load Customer Data`

![Flux ETL Customer](Job_dim_customer.jpeg)

### Étapes
1. **Extraction** : requête construite avec le générateur de requêtes. Elle joint `Customer`, `Person`, `EmailAddress`, `BusinessEntityAddress`, `Address`, `StateProvince` et `CountryRegion` :

```sql
SELECT Sales.Customer.CustomerID, Person.Person.FirstName, Person.Person.MiddleName,
       Person.Person.LastName, Person.EmailAddress.EmailAddress,
       Person.CountryRegion.Name, Person.Address.AddressLine2, Person.Address.AddressLine1,
       Person.Address.City, Person.StateProvince.Name AS Expr1
FROM   Person.Address, Person.BusinessEntityAddress, Person.BusinessEntity, Person.Person,
       Person.EmailAddress, Person.StateProvince, Person.CountryRegion, Sales.Customer
WHERE  Person.Address.AddressID = Person.BusinessEntityAddress.AddressID
  AND  Person.BusinessEntityAddress.BusinessEntityID = Person.BusinessEntity.BusinessEntityID
  AND  Person.BusinessEntity.BusinessEntityID = Person.Person.BusinessEntityID
  AND  Person.Person.BusinessEntityID = Person.EmailAddress.BusinessEntityID
  AND  Person.Address.StateProvinceID = Person.StateProvince.StateProvinceID
  AND  Person.StateProvince.CountryRegionCode = Person.CountryRegion.CountryRegionCode
  AND  Person.Person.BusinessEntityID = Sales.Customer.PersonID
```

2. **Colonne dérivée** :
   - `FullName` : concaténation de `FirstName`, `MiddleName` (si renseigné) et `LastName`.
   - `Address` : `AddressLine1`, complétée par `AddressLine2` lorsqu'elle existe.
3. **Chargement** : insertion dans `dbo.Customers`. `CustomerID` est mappé sur `CustomerAlternateKey` (clé métier), et `CustomerKey` est générée par l'entrepôt.

| Générateur de requêtes | Source |
|---|---|
| ![Générateur](images/customer_01_generateur_requete.png) | ![Source](images/customer_02_source.png) |

| Colonnes dérivées | Mappage |
|---|---|
| ![Dérivées](images/customer_03_colonnes_derivees.png) | ![Mappage](images/customer_04_mappage.png) |

### Vérification
```sql
USE LightAdventureWorksDW;
SELECT * FROM dbo.Customers;
```
![Vérification](images/customer_05_verification_sql.png)

---

## 4. Dimension Dates

**Flux** : `Extract Date Data` → `Colonne dérivée` → `Load Date Data`

![Flux ETL Date](Job_dim_date.jpeg)

### Étapes
1. **Extraction** : on récupère les dates de la table des commandes.

```sql
SELECT DueDate
FROM   Sales.SalesOrderHeader
```

2. **Colonnes dérivées** à partir de `DueDate` :

| Colonne | Expression | Type |
|---|---|---|
| Année | `(DT_I2)YEAR(DueDate)` | `DT_I2` |
| Mois | `(DT_WSTR,30)MONTH(DueDate)` | `DT_WSTR` |
| Trimestre | `(DT_UI1)DATEPART("qq", DueDate)` | `DT_UI1` |
| Date complète | `(DT_DBDATE)DueDate` | `DT_DBDATE` |

3. **Chargement** : insertion dans `dbo.Dates` (`FullDate`, `MonthNumberName`, `CalendarQuarter`, `CalendarYear`). `DateKey` est générée par l'entrepôt.

| Source | Colonnes dérivées |
|---|---|
| ![Source](images/date_01_source.png) | ![Dérivées](images/date_02_colonnes_derivees.png) |

| Mappage | Vérification SQL |
|---|---|
| ![Mappage](images/date_03_mappage.png) | ![Vérification](images/date_04_verification_sql.png) |

Résultat : **1 124 dates** chargées.

---

## 5. Table de faits InternetSales

**Flux** : `Source OLE DB` → `Colonne dérivée` → `Recherche_Products` → `Recherche_Dates` → `Recherche_Customer` → `Destination OLE DB`

![Flux ETL InternetSales](Job_fact_table.jpeg)

### Étape 1 : Extraction
Requête sur `SalesOrderDetail`, `SalesOrderHeader` et `Customer` (champs : `OrderQty`, `ProductID`, `UnitPrice`, `DueDate`, `CustomerID`).

```sql
SELECT Sales.SalesOrderDetail.OrderQty, Sales.SalesOrderDetail.ProductID,
       Sales.SalesOrderDetail.UnitPrice, Sales.SalesOrderHeader.DueDate,
       Sales.Customer.CustomerID
FROM   Sales.Customer, Sales.SalesOrderHeader, Sales.SalesOrderDetail
WHERE  Sales.Customer.CustomerID = Sales.SalesOrderHeader.CustomerID
  AND  Sales.SalesOrderHeader.SalesOrderID = Sales.SalesOrderDetail.SalesOrderID
```

![Source](images/fact_01_source.png)

### Étape 2 : Colonnes dérivées

| Colonne | Expression | Rôle |
|---|---|---|
| `SalesAmount` | `UnitPrice * OrderQty` | Calcul de la mesure montant des ventes |
| `FullDateN` | `(DT_DBDATE)DueDate` | Cast pour pouvoir joindre `FullDate` de la dimension Dates |

![Colonnes dérivées](images/fact_02_colonnes_derivees.png)

### Étape 3 : Lookups (récupération des clés de substitution)

| Composant | Table de référence | Jointure | Clé récupérée |
|---|---|---|---|
| `Recherche_Products` | `dbo.Products` | `ProductID` → `ProductKey` | `ProductKey` |
| `Recherche_Dates` | `dbo.Dates` | `FullDateN` → `FullDate` | `DateKey` |
| `Recherche_Customer` | `dbo.Customers` | `CustomerID` → `CustomerAlternateKey` | `CustomerKey` |

| Lookup Products | Lookup Dates | Lookup Customer |
|---|---|---|
| ![Product](images/fact_03_lookup_product.png) | ![Dates](images/fact_04_lookup_dates.png) | ![Customer](images/fact_05_lookup_customer.png) |

Chaque Lookup est relié au suivant par la **« Sortie de recherche avec correspondance »** :

![Sortie avec correspondance](images/fact_06_sortie_correspondance.png)

### Étape 4 : Destination
Les clés de substitution récupérées sont mappées sur les clés étrangères de `InternetSales`. `InternetSalesKey` est auto-incrémentée (IDENTITY) et reste sur `<ignorer>`.

| Colonne d'entrée | Colonne de destination |
|---|---|
| `CustomerKey` | `CustomerKey` |
| `ProductKey` | `ProductKey` |
| `DateKey` | `DateKey` |
| `OrderQty` | `OrderQuantity` |
| `SalesAmount` | `SalesAmount` |

![Mappage destination](images/fact_07_mappage_destination.png)

### Exécution et résultat

![Flux exécuté](images/fact_08_flux_execute.png)

```sql
SELECT COUNT(*) FROM LightAdventureWorksDW.dbo.Customers;      -- 18 508
SELECT COUNT(*) FROM LightAdventureWorksDW.dbo.Products;       -- 295
SELECT COUNT(*) FROM LightAdventureWorksDW.dbo.Dates;          -- 1 124
SELECT COUNT(*) FROM LightAdventureWorksDW.dbo.InternetSales;  -- 31 368
```

![Comptage](images/fact_09_comptage_sql.png)

La table de faits contient plus de lignes que chaque dimension : c'est normal, car une dimension stocke des entités uniques alors que la table de faits stocke un événement par ligne de commande.

---

## Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| Erreur de types sur la dimension Dates | `DueDate` (datetime) différent de `FullDate` (date) | Cast `(DT_DBDATE)DueDate` dans la colonne dérivée `FullDateN` |
| Customer non retrouvé par le Lookup | `CustomerID` n'est pas la clé primaire de la dimension | Jointure sur `CustomerAlternateKey`, récupération de `CustomerKey` |
| `Cannot insert NULL into InternetSalesKey` | Colonne clé non auto-incrémentée | Passage de `InternetSalesKey` en IDENTITY ; « Conserver l'identité » décochée dans la destination |
| Boîte « Sélection entrée et sortie » lors du chaînage des Lookups | Un Lookup possède plusieurs sorties | Choix de « Sortie de recherche avec correspondance » |

[Retour au README principal](../README.md)
