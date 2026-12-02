# Web by Aftar — Restaurant OS

A responsive restaurant operations dashboard for managing restaurant workspaces, menus, table occupancy, orders and printable kitchen tickets/bills. The frontend connects to the configured Supabase project.

## Run and deploy

Serve the repository over HTTPS using GitHub Pages or another static host. Open the published site and sign in or create an owner account. Supabase email confirmation may be required before the first sign-in. On supported mobile browsers, use **Install app** / **Add to Home screen**.

## Included

- Supabase email/password authentication and restaurant workspace selection.
- Menu editing and availability controls, dining tables, orders and order status updates.
- Supabase Realtime refresh for menu, table and order changes.
- Printable KOT and customer bill pages.
- Responsive layout, web app manifest, SVG app icon and service worker.

## Security and production readiness

The browser uses a Supabase publishable key, which is intended to be public; never place a service-role key in frontend code. Keep Row Level Security enabled and verify every table has correct tenant-scoped policies and owner bootstrap behavior. Before using real customer or payment information, configure email verification, password recovery, backups, audit/monitoring, applicable tax/payment rules and a production security review. This prototype does not implement staff invitations, public customer ordering, payment processing, or a full inventory ledger. Hosting and Supabase free-tier limits can change.
