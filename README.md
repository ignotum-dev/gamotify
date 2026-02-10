# Medical Inventory Platform (Full Stack)

A full‑stack pharmaceutical inventory management system built for healthcare operations. It combines a modern React frontend with a robust Laravel API for real‑time inventory control, role‑based access, and operational reporting.

## Repositories

- Frontend (React + Vite): https://github.com/ignotum-dev/medical-inventory-app
- Backend (Laravel API): https://github.com/ignotum-dev/medicine-inventory-system

## App Overview

The platform helps pharmacies and medical supply teams manage medicines, suppliers, orders, and stock levels with real‑time updates and secure access. It supports multiple user roles and provides analytics to track inventory performance.

### Key Features

- Role‑based access for Admin, Encoder, Pharmacist, and Viewer
- Medicine catalog with variants, images, and advanced filtering
- Real‑time inventory updates via WebSocket broadcasting
- Purchase and order tracking with audit trails
- Reporting dashboards for top‑selling items and inventory status
- Low‑stock alerts and activity logging for compliance

### Frontend Highlights

- React 18 + Vite
- Mantine UI with a clean, professional layout
- Redux Toolkit for app state and TanStack Query for server data
- JWT‑based authentication with protected routes

### Backend Highlights

- Laravel 10 REST API with structured resource controllers
- Laravel Sanctum authentication for token‑based access
- Role‑based access control with Spatie Permissions
- Activity logging with Spatie Activity Log for audit trails
- Low‑stock alerts with automated email notifications
- Advanced filtering and sorting via Spatie Query Builder
- API coverage for medicines, categories, suppliers, brands, users, purchases, and orders
- Auto‑generated API documentation with Scramble

## Tech Stack

- **Frontend:** React, Vite, Mantine UI, Redux Toolkit, TanStack Query
- **Backend:** Laravel 10, PHP 8.1+, Laravel Sanctum, Spatie Permissions, Spatie Activity Log
- **Database:** MySQL
- **Real‑time:** Laravel Echo, Pusher

## Summary

This project demonstrates end‑to‑end delivery of a production‑ready inventory system with secure access control, real‑time data flow, and scalable architecture.
