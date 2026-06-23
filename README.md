# 📦 Book Selling Inventory System
 
> A web-based bookstore management system built with **Java** and **HTML/CSS**, using **CSV files** for lightweight data storage. Supports complete inventory control, billing, and sales reporting — no database setup required.
 
---
 
## 🖥️ Overview
 
The Book Selling Inventory System is a full-featured bookstore management application designed for small to medium bookshops. It enables store owners to manage their book catalog, track stock levels, generate customer bills, and analyze sales performance through daily and monthly reports — all through a clean web interface powered by a Java backend.
 
---
 
## ✨ Features
 
- 📖 **Book Management** — Add, edit, and delete books from the catalog
- 📦 **Inventory Control** — Track and update stock quantities in real time
- 🧾 **Billing System** — Generate and print customer bills at point of sale
- 📊 **Sales Reports** — View daily and monthly sales summaries
- 💾 **CSV Storage** — File-based data persistence, zero database configuration
- 🔍 **Search & Filter** — Quickly find books by title, author, or category
---
 
## 🛠️ Tech Stack
 
| Layer | Technology |
|---|---|
| Backend | Java (Servlets / Core Java) |
| Frontend | HTML5, CSS3 |
| Data Storage | CSV Files |
| Server | Apache Tomcat (or built-in Java HTTP Server) |
 
---
 
## 📁 Project Structure
 
```
BookInventorySystem/
├── src/
│   └── main/
│       └── java/
│           ├── BookController.java       # Handles book CRUD operations
│           ├── BillingController.java    # Billing and invoice logic
│           ├── ReportController.java     # Sales report generation
│           ├── InventoryManager.java     # Stock management logic
│           └── CSVHandler.java           # CSV read/write utilities
├── web/
│   ├── index.html                        # Dashboard / Homepage
│   ├── books.html                        # Book catalog page
│   ├── billing.html                      # Billing interface
│   ├── reports.html                      # Sales reports page
│   └── css/
│       └── style.css
├── data/
│   ├── books.csv                         # Book catalog data
│   ├── sales.csv                         # Sales transaction records
│   └── inventory.csv                     # Stock level records
└── README.md
```
 
---
 
## 🚀 Getting Started
 
### Prerequisites
 
- [Java JDK 11+](https://www.oracle.com/java/technologies/downloads/)
- [Apache Tomcat 9+](https://tomcat.apache.org/) *(if using Servlets)*
- Any modern web browser
- IDE: IntelliJ IDEA, Eclipse, or NetBeans
### Installation & Run
 
1. **Clone the repository**
```bash
   git clone https://github.com/your-username/BookInventorySystem.git
   cd BookInventorySystem
```
 
2. **Open in your IDE**
   - IntelliJ: `File → Open → select the project folder`
   - Eclipse: `File → Import → Existing Project`
3. **Configure the server** *(if using Tomcat)*
   - Add Tomcat to your IDE's server configuration
   - Deploy the project to Tomcat
4. **Run the application**
   - Start the server from your IDE, or run directly:
```bash
     javac src/main/java/*.java
     java Main
```
 
5. **Open in browser**
```
   http://localhost:8080/BookInventorySystem
```
 
> All data is stored automatically in the `/data` folder as CSV files. No database setup required.
 
---
 
## 📋 CSV Data Format
 
**books.csv**
```
ID, Title, Author, Category, Price, Stock
1, Clean Code, Robert C. Martin, Programming, 850, 12
2, The Pragmatic Programmer, Hunt & Thomas, Programming, 950, 8
```
 
**sales.csv**
```
SaleID, BookID, Title, Quantity, TotalPrice, Date
1001, 1, Clean Code, 2, 1700, 2026-05-10
```
 
---
 
## 📊 Application Modules
 
| Module | Description |
|---|---|
| **Dashboard** | Overview of total books, stock alerts, and recent sales |
| **Book Catalog** | Add, edit, delete books with title, author, category, and price |
| **Inventory** | Monitor stock levels; update quantities after purchases |
| **Billing** | Select books, enter quantities, generate printable invoices |
| **Reports** | Filter sales by day or month; view totals and top-selling books |
 
---
 
## 🧪 Sample Workflow
 
```
1. Add books to catalog → books.csv updated
2. Customer selects books → Billing module
3. Generate bill → sales.csv records the transaction
4. Inventory auto-decrements stock quantity
5. Owner views Daily/Monthly Report → sales.csv aggregated
```
 
---
 
## 🔮 Future Enhancements
 
- [ ] MySQL/PostgreSQL database migration
- [ ] User authentication (Admin / Cashier roles)
- [ ] Barcode scanner integration
- [ ] Export reports to PDF
- [ ] Low stock alerts and notifications
- [ ] REST API for mobile app integration
---
 
## 👨‍💻 Author
 
**Muhammad Awais**  
BS Computer Science — 4th Semester (2024–2028)  
The University of Faisalabad  
 
---
 
## 📄 License
 
This project is developed for academic and personal portfolio purposes.  
© 2026 Muhammad Awais
 
---
 
> *Built with ☕ Java and a passion for clean, practical software*
