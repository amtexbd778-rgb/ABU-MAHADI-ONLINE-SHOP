# ABU-MAHADI ONLINE SHOP — ERP Website

This is a responsive static website for an online shop and business ERP.

## Included now
- Responsive interface with English, Bengali and Arabic direction support
- Local demo mode for dashboard, products, customers, sales and inventory
- Supabase email/password login
- Dashboard counts for products, customers, sales and stock
- Product creation and product listing
- SQL schema for products, customers, sales, sale items, purchases, expenses and profiles
- Starter Row Level Security policies

## Important: not yet a complete production ERP
Sales checkout, customer storefront, supplier workflows, stock movement ledger, accounting ledger, tax configuration, printable invoices, reports, role administration, password reset and WhatsApp automation still need implementation and testing. Do not use for live financial records yet.

## Setup
1. Create a Supabase project.
2. Open Project Settings → API. Copy the Project URL and the publishable key (or legacy anon key).
3. Edit `config.js` and replace the two placeholder values.
4. In Supabase SQL Editor, run `supabase_setup.sql`.
5. In Authentication → Users, create the first admin user.
6. Copy that user's UUID. Run:
   `insert into public.profiles (id, full_name, role) values ('USER_UUID', 'Admin', 'admin');`
7. Upload `index.html`, `config.js`, and `supabase_setup.sql` to the GitHub repository. For GitHub Pages, enable Pages from the `main` branch and `/ (root)`.

## Security
- Never expose Supabase `service_role` or secret keys in browser code.
- The starter policies are a baseline, not a completed authorization audit.
- Restrict public storefront access separately before opening customer registration.
- Back up the database and test with non-production accounts before launch.
