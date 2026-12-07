# Shopping Cart Management System — Java & Oracle

An individual Java Swing desktop project using JDBC and an Oracle database to manage products, customers, shopping carts, and orders.

## Features
- Swing dashboard and navigation for products, customers, and carts/orders
- Product create, read, update, and delete operations
- Customer registration and listing
- Add items to a cart, calculate totals, and place orders
- Oracle stored-procedure/function integration for cart operations

## Tech stack
Java, Swing, JDBC, Oracle Database, SQL/PLSQL.

## Project structure
- `src/com/shopping/Main.java`: application entry point
- `src/com/shopping/ui/Dashboard.java`: Swing interface
- `src/com/shopping/dao/`: product and cart database operations
- `src/com/shopping/model/`: data models
- `src/com/shopping/DBConnection.java`: Oracle connection configuration

## Prerequisites
- JDK 11+ (or a compatible JDK)
- Oracle Database with the expected application schema
- Oracle JDBC driver (`ojdbc11.jar`), obtained from an official Oracle/Maven source

**Database setup is not included in the original archive.** You must supply tables such as `PRODUCTS`, `CUSTOMERS`, `SHOPPING_CART`, `CART_ITEMS`, and the PL/SQL routines `sp_add_to_cart`, `fn_cart_total`, and `sp_place_order` matching the Java DAO queries. Without these, database features will not work. This repository does not claim to provide a complete database installer.

## Configuration (Windows PowerShell)
Set credentials in your current terminal session (replace placeholders with your own):

```powershell
$env:SHOP_DB_URL = "jdbc:oracle:thin:@localhost:1521/xepdb1"
$env:SHOP_DB_USER = "your_oracle_username"
$env:SHOP_DB_PASSWORD = "your_oracle_password"
```

Never commit real passwords. `.env.example` is documentation only; the Java code reads environment variables directly.

## Build and run (Windows PowerShell)
Place your legally obtained Oracle JDBC driver in `lib/ojdbc11.jar` (the `lib` folder can be created locally).

```powershell
New-Item -ItemType Directory -Force out | Out-Null
javac -encoding UTF-8 -cp "lib/ojdbc11.jar" -d out (Get-ChildItem -Recurse src -Filter *.java).FullName
java -cp "out;lib/ojdbc11.jar" com.shopping.Main
```

Alternatively, open the `src` folder as a Java project in IntelliJ IDEA, add the Oracle JDBC driver as a library, set the environment variables in the run configuration, and run `com.shopping.Main`.

## Security
The original project contained embedded database credentials. This version removes them from the Java source and does not distribute the old compiled files or connection notes. **If those credentials were real or reused elsewhere, rotate them.**

## Limitations
- Database schema and PL/SQL scripts were not supplied in the original ZIP.
- A live Oracle integration test was not performed.
- Screenshots can be added under `screenshots/` after running the application.

## Author
Individual academic project. Add your preferred public name and contact information here.
