<p align="center">
  <h1 align="center">Gestion de Stock Laravel (Inventory Management System)</h1>
</p>

## About The Project

This is a comprehensive **Inventory & Stock Management System (Gestion de Stock)** designed as a Final Year Project (PFE) and built using the powerful **Laravel 11** PHP framework. 

The application is engineered to help businesses easily track products, manage suppliers and clients, and generate critical financial documents like Purchase Orders (Bons de Commande) and Delivery Notes (Bons de Livraison). The application also incorporates a complete Role-Based Access Control (RBAC) architecture to securely divide responsibilities.

### Built With

* **Backend:** [Laravel 11](https://laravel.com)
* **Frontend:** Blade Templates, [Tailwind CSS](https://tailwindcss.com/)
* **Build Tool:** [Vite](https://vitejs.dev/)
* **Database:** MySQL
* **Alerts & UI:** [SweetAlert2](https://sweetalert2.github.io/)
* **PDF Generation:** [barryvdh/laravel-dompdf](https://github.com/barryvdh/laravel-dompdf)

---

## Core Features

### 🔐 1. Authentication & Role-Based Access Control
The application supports multiple user tiers with restricted permissions to protect sensitive data:
- **Admin**: Full system access (Dashboard, User Activity, Configuration).
- **Gestionnaire (Manager)**: Manage categories, products, inventory limits, and broad reports.
- **Magasin (Storekeeper)**: Focused on daily operations, logging purchases (inbound stock) and sales (outbound stock).
- **Profile Management**: Users can log in, edit their profile details, and upload avatars.

### 📦 2. Inventory & Catalog Management
- **Products**: Manage the core catalog. Add images, assign categories, and track total available stock.
- **Categories**: Group products logically.
- **Suppliers (Fournisseurs)**: Maintain details of vendors from whom stock is purchased.
- **Clients**: Maintain a directory of customers who purchase stock.

### 💼 3. Transactions (Inbound & Outbound)
- **Purchases (Achats)**: Register incoming products from suppliers to automatically increase your available stock balance.
- **Sales (Ventes / POS)**: Register outgoing products sold to clients, which automatically updates and decrements stock.

### 📄 4. PDF Generation & Documents
Dynamically generate legally compliant PDF documents using DOMPDF:
- Generate and download **Purchase Orders (Bons de commande)** for Suppliers.
- Generate and download **Delivery Notes (Bons de livraison)** for Clients.
- **Bulk Exports**: Select date ranges to print entire historical batches of sales and purchases.

### 🔔 5. Notifications & Activity Logging
- The system automatically triggers internal notifications.
- When an action is taken (like creating a new product, deleting a sale, etc.), detailed logs are recorded to maintain an audit trail of who did what and when.

---

## Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing.

### Prerequisites

Ensure you have the following installed on your primary machine:
* **PHP >= 8.2**
* **Composer**
* **Node.js & NPM**
* **MySQL** (via XAMPP, WAMP, Laravel Herd, etc.)
* **PHP GD Extension**: Must be enabled in your `php.ini` file (required for PDF image generation).

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/alierrahmany/PFE_gestion-stock_Laravel.git
   ```

2. **Navigate to the project directory**
   ```bash
   cd PFE_gestion-stock_Laravel
   ```

3. **Install PHP Dependencies**
   ```bash
   composer install
   ```

4. **Install NPM Dependencies**
   ```bash
   npm install
   ```

5. **Set up Environment Variables**
   Duplicate `.env.example` and rename it to `.env`. Update your database configurations to match your local MySQL setup:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=gestion_stock
   DB_USERNAME=root
   DB_PASSWORD=
   ```

6. **Generate Application Key**
   ```bash
   php artisan key:generate
   ```

7. **Link Storage (Crucial for Images)**
   Create a symbolic link to securely serve avatar and product images from your storage folder.
   ```bash
   php artisan storage:link
   ```

8. **Migrate and Seed Database**
   Build your database structure and populate it with the default testing data:
   ```bash
   php artisan migrate:fresh --seed
   ```

9. **Compile Frontend Assets**
   Use Vite to compile the Tailwind CSS files.
   ```bash
   npm run build
   # Or for active development: npm run dev
   ```

10. **Start the Local Development Server**
    ```bash
    php artisan serve
    ```
    The application will now be running at `http://127.0.0.1:8000`.

---

## Default Demo Accounts

After successfully running the migrations and seeders (`php artisan migrate:fresh --seed`), you can log in to the application using the following default test accounts:

| Role | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@example.com` | `password` |
| **Gestionnaire** | `gestionnaire@example.com` | `password` |
| **Magasin** | `magasin@example.com` | `password` |

---

## Troubleshooting

- **`Target machine actively refused it` (MySQL Error)**: Your MySQL server is stopped. Open XAMPP (or equivalent) and ensure the MySQL service is running on Port 3306.
- **`The PHP GD extension is required` (PDF Error)**: You tried to export a PDF, but GD is missing. Open your `php.ini`, look for `;extension=gd`, remove the semicolon `;` at the front, and restart your server.
- **Images are broken or missing**: You forgot to run `php artisan storage:link`.
