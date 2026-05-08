# Inventory Management System - Frontend (Blade Views)

This folder contains all Blade template views for the Inventory Management System.

## Structure

```
resources/views/
├── layouts/
│   ├── base.blade.php          # Main layout with navbar & sidebar
│   ├── _sidebar_nav.blade.php  # Sidebar navigation links
│   └── _alerts.blade.php       # Flash message alerts
├── auth/
│   ├── login.blade.php
│   └── register.blade.php
├── dashboard.blade.php
├── products/
│   ├── index.blade.php
│   ├── create.blade.php
│   └── edit.blade.php
├── suppliers/
│   ├── index.blade.php
│   ├── create.blade.php
│   └── edit.blade.php
├── users/
│   ├── index.blade.php
│   ├── create.blade.php
│   └── edit.blade.php
├── stock/
│   ├── stock-in.blade.php
│   ├── stock-out.blade.php
│   └── history.blade.php
└── reports/
    ├── current-stock.blade.php
    ├── stock-movement.blade.php
    └── stock-summary.blade.php
```

## Deployment Note
These views must be copied into the Laravel backend's `resources/views/` directory.
They use:
- **Bootstrap 5.3** (CDN) for responsive layout
- **Bootstrap Icons** (CDN) for icons
- **jQuery** (CDN) for AJAX interactions
- **Laravel Blade** templating syntax
