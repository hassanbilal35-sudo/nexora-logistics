# NEXORA Free Starter Edition

A local-first logistics management starter application. It runs in a browser and does not require Lovable credits, an AI API key, a database subscription, or a build step.

## Run it
1. Extract `nexora-free-starter.zip`.
2. Open `index.html` in Chrome, Edge or Firefox.
3. Start using the sample data, or delete the sample records and enter your own.
4. Visit **Settings & backup** regularly and download a JSON backup.

## Included
- Overview dashboard
- Fleet and driver registers
- Customers
- Transport jobs and dispatch board
- Saved route records and an honest offline route-estimate placeholder
- Proof-of-delivery records
- Maintenance register
- Invoices and expenses
- Air and sea freight shipment records
- Reports
- Local rules-based operations assistant
- JSON backup and restore
- Responsive layout

## Important limitations
This edition stores data in the browser's local storage on the device where it is opened. It is not a cloud-hosted, multi-user production system. Do not store sensitive personal or financial data in this starter until proper authentication, server-side authorization, encryption, and backups have been added.

The assistant is a deterministic local helper, not a generative language model. It does not use AI credits. Live GPS, road routing, airline/shipping integrations, email/SMS, online payments, and multi-device synchronisation are not connected. The route page deliberately does not invent road distances.

## Suggested free development tools
- VS Code: https://code.visualstudio.com/
- GitHub: https://github.com/
- GitHub Pages (static hosting): https://pages.github.com/
- Ollama (optional local AI runtime): https://ollama.com/

Optional services may have changing free-tier limits. Check their current terms before commercial use.

## Next production steps
1. Move browser data into a server database such as PostgreSQL/Supabase.
2. Add real authentication and database-level company isolation.
3. Add private document storage and audit logging.
4. Integrate a routing provider and verify truck restrictions.
5. Add real telematics, email, payment and carrier APIs only when credentials are available.
6. Test all workflows and security before handling customer data.
