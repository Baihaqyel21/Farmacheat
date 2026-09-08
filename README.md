# Farmacheat

A planned web-based pharmacy operations system for managing medicines, inventory, customers, and sales workflows with Laravel.

## Repository status

> **Source recovery in progress.** The current repository contains the Laravel 12 project scaffold and frontend build configuration, but the domain modules (`app/`, `routes/`, `database/`, `resources/`, and tests) are not present in this snapshot. The repository is therefore not yet runnable as the complete Farmacheat application.

Publishing this limitation keeps the portfolio accurate while the original application source is recovered or rebuilt.

## Intended capabilities

- Medicine and category catalogue.
- Batch, stock, and expiry tracking.
- Customer and supplier records.
- Sales transactions and reporting.
- Role-aware administrative workflows.
- Audit-friendly inventory adjustments.

## Intended architecture

```mermaid
flowchart LR
    U[Pharmacy staff] --> L[Laravel application]
    L --> DB[(Relational database)]
    L --> V[Vite + Tailwind interface]
    L --> R[Inventory and sales reports]
```

## Available foundation

- PHP 8.2+
- Laravel 12
- Vite and Tailwind CSS
- Alpine.js
- PHPUnit configuration
- SQLite-ready environment template

## Recovery checklist

- [ ] Restore application models, controllers, services, and policies.
- [ ] Restore routes, migrations, seeders, and views.
- [ ] Add authorization and transaction tests.
- [ ] Document the data model and business rules.
- [ ] Add anonymized screenshots and a demo dataset.
- [ ] Validate medicine and sales workflows end to end.

## Setup after source recovery

```bash
composer install
npm install
copy .env.example .env
php artisan key:generate
php artisan migrate --seed
composer run dev
```

## Security note

Never commit real patient, customer, prescription, or transaction data. Production use would require access controls, audit logs, backups, encryption, and review against applicable health-data and pharmacy regulations.

## Portfolio status

Keep this repository unpinned until the missing domain source and tests have been restored. The transparent status is preferable to presenting framework boilerplate as a finished product.
