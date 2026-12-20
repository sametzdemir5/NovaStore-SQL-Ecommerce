# NovaStore · E-commerce database

**SQL Server** · **T-SQL** · **Relational data modeling**

Which customers spend the most? Which products appear in each order? NovaStore uses a small Turkish retail dataset to answer both questions, from the first table definition to a reusable sales report.

[SQL script](./NovaStore) · [Project report (DOCX)](./SametOzdemir_NovaStore_Proje.docx)

## Data model

| Table | Sample rows | Purpose |
| --- | ---: | --- |
| `Categories` | 5 | Groups products by category |
| `Products` | 12 | Stores unit prices, stock and category references |
| `Customers` | 6 | Records names, cities and unique email addresses |
| `Orders` | 10 | Stores the customer, date and total for each purchase |
| `OrderDetails` | 16 | Links each order to its products and quantities |

One order can contain several products. The `vw_SiparisOzet` view returns one row per order line. For customer spending, sum `Orders.TotalAmount` before joining to line items to avoid counting an order more than once.

## Run the example

1. Connect SQL Server Management Studio to a development instance where `NovaStoreDB` does not exist. You need permission to create a database.
2. Open the extensionless [NovaStore](./NovaStore) file as a SQL script, or copy its contents into a new query window. Keep the `GO` batch separators.
3. Select and run the script **through the view test** (`SELECT * FROM vw_SiparisOzet;`). The script creates the database with `Turkish_CI_AS` collation and inserts sample data. Run it only once.

> [!WARNING]
> The final backup block is optional. It uses `WITH FORMAT, INIT` and can overwrite an existing backup at `C:\Yedek\NovaStoreDB.bak`. Leave it out of the walkthrough. For a separate backup, choose a new file in a directory writable by the SQL Server service.

## Check the results

```sql
USE NovaStoreDB;
SELECT COUNT(*) AS OrderCount FROM Orders;
SELECT COUNT(*) AS LineCount FROM vw_SiparisOzet;

SELECT TOP (5) UrunAdi, SUM(Adet) AS UnitsSold
FROM vw_SiparisOzet
GROUP BY UrunAdi
ORDER BY UnitsSold DESC, UrunAdi;
```

The sample returns **10 orders** and **16 order lines**. The last query ranks products by units sold. The script also includes a category count, a customer spending report and a calculation of days since each order.
