# Architecture

This MVP is intentionally static and configuration-driven.

- `index.html`: application shell
- `src/app.js`: customer/template loading, Word import, photos, local save and PDF export
- `src/styles.css`: responsive presentation and print styling
- `config/customers/`: customer-specific branding
- `templates/`: reusable inspection definitions
- `reference/`: original sample retained for migration

## Recommended production evolution

1. Add schema validation for templates.
2. Move inspections and images to a backend API.
3. Add user authentication and permissions.
4. Add offline-first storage with IndexedDB and synchronization.
5. Add automated tests for imports, report generation and template compatibility.
