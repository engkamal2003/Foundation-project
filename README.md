# Fund & Aid-Convoy Accounting System

Web system for nonprofits to manage donations, expenses, aid convoys, vehicles and warehouse stock, with reports and an activity log. Built for two charities supporting relief convoys.

**Stack:** TypeScript · Hono · Cloudflare Pages Functions · Cloudflare D1 (SQLite) · Vite · Wrangler

## Highlights
- **Convoys end to end:** convoys, trucks, cars, drivers, supervisors, contractors and suppliers, with cost calculations per convoy, pallet and truck
- **Accounting:** donors, associations, credits, cashbox, car billing and payment installments, combined entries
- **Warehouse:** locations, stock items, stock in / out / transfer / damaged
- **Users and roles:** session-based login, admin-managed users, role-based access
- **Audit:** activity log of every change; backup create and list endpoints
- **Schema migrations:** 7 versioned D1 migrations (`migrations/`)
- **Generic CRUD API:** one handler (`/api/:panel`) serves all registers, keeping the API small and consistent

## Run locally
```bash
npm install
npm run db:migrate:local
npm run build
npm run dev          # http://localhost:3000
```
Deploy: `npm run deploy` (Cloudflare Pages) after `npm run db:migrate:prod`.

## Author
**Kamal Abu Al-Reesh** · [Portfolio](https://kamal-software.kamalabualreesh221.workers.dev/en/)
