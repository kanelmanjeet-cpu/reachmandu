# HisabKitab - Order Management System

## Overview
HisabKitab is a modern POS-style order management system built for cafes and hotels in Nepal. All prices are in Nepali Rupees (NPR / Rs.) with support for VAT and service charge. Features secure authentication, role-based access control, audit logging, and data backup.

## Tech Stack
- **Frontend**: React + TypeScript + Tailwind CSS + Shadcn UI
- **Backend**: Express.js + TypeScript
- **Database**: PostgreSQL with Drizzle ORM
- **Routing**: Wouter (frontend), Express (backend)
- **State**: TanStack React Query
- **Auth**: bcryptjs + express-session (cookie-based)
- **Security**: Helmet.js (headers), RBAC middleware, rate-limited login

## Architecture
- `shared/schema.ts` - Database schema and TypeScript types (Drizzle ORM)
- `server/db.ts` - Database connection
- `server/storage.ts` - Data access layer (DatabaseStorage class)
- `server/routes.ts` - API endpoints with RBAC middleware
- `server/auth.ts` - Authentication (bcrypt, sessions, RBAC, login/logout)
- `server/seed.ts` - Demo data seeding (hashed passwords)
- `server/index.ts` - Express setup with Helmet security headers
- `client/src/pages/` - Page components
- `client/src/hooks/use-auth.ts` - Auth hook (login/logout/session)
- `client/src/components/app-sidebar.tsx` - Role-based navigation sidebar
- `client/src/lib/format.ts` - NPR formatting and status color utilities

## Key Features
1. **Authentication** - Secure login with bcrypt password hashing, session management, rate-limited login (5 attempts, 15-min lockout)
2. **RBAC** - Role-based access control (admin, manager, cashier, waiter, kitchen) enforced server-side on all APIs
3. **Dashboard** - Daily sales, active orders, table status
4. **Orders** - Create/manage orders (dine-in, takeaway, delivery) with status tracking
5. **Tables** - Visual table management with status colors (free/occupied/billed/reserved)
6. **Kitchen Display** - Real-time kitchen ticket view with item status management
7. **Billing** - Invoice generation with VAT/service charge, payment processing (cash/card/eSewa/Khalti)
8. **Menu Management** - Categories and items CRUD with availability toggle
9. **Settings** - Business info, VAT/service charge configuration (admin/manager only)
10. **Audit Logs** - Full activity trail: login/logout, order/payment/menu/settings changes
11. **Security & Backup** - Database backup (pg_dump), CSV data export (orders/payments/sales)
12. **Health Check** - GET /health endpoint for monitoring

## Database Tables
users, menu_categories, menu_items, tables, orders, order_items, payments, business_settings, audit_logs, backup_history

## API Endpoints
- POST /api/auth/login, POST /api/auth/logout, GET /api/auth/me
- GET/POST /api/users (admin/manager)
- GET/POST /api/menu/categories, PATCH/DELETE (admin/manager)
- GET/POST /api/menu/items, PATCH/DELETE (admin/manager)
- GET/POST /api/tables, PATCH/DELETE
- GET/POST /api/orders (auth required)
- GET /api/orders/active, /api/orders/kitchen, /api/orders/recent
- POST /api/payments (auth required)
- GET/PATCH /api/settings (admin/manager for PATCH)
- GET /api/dashboard (auth required)
- GET /api/audit-logs (admin/manager)
- GET /api/export/orders, /api/export/payments, /api/export/sales-report (admin/manager/cashier)
- GET /api/backup/history, POST /api/backup/create, GET /api/backup/download/:id (admin)
- GET /health (public)

## Seed Data
- 4 users with bcrypt-hashed passwords (admin/admin123, cashier/cash123, waiter1/wait123, kitchen/kit123)
- 5 categories with 19 menu items
- 12 tables (8 main floor, 4 patio)
- Business settings with VAT 13% and service charge 10%

## Important Notes
- apiRequest(method, url, data) signature - NOT (url, options)
- queryClient uses on401: "throw" by default; auth check uses on401: "returnNull"
- Session cookie: httpOnly + sameSite=lax, secure in production
- VAT calculation: service charge first, then VAT on (subtotal + service charge)
- Sidebar navigation filtered by user role
