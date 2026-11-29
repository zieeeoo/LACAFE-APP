# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/). Versi mengikuti phase pengembangan.

## [0.1.0] — 2026-11-29 — Phase 1: Fondasi

### Ditambahkan
- Proyek Next.js 15 App Router + TypeScript strict + Tailwind 4, struktur `app → services → repositories`.
- Migrasi database: `profiles`, `outlets`, `permissions` (51), `roles` (Owner, Admin, Head Bar, Cashier), `role_permissions`, `user_outlet_roles`, `audit_logs`, beserta skrip rollback.
- RLS di semua tabel; fungsi otorisasi `app.has_permission` dkk.; aturan anti-eskalasi hak; perlindungan Owner terakhir.
- Audit log append-only (trigger + `record_audit_event`), login tercatat.
- RPC: `get_my_access`, `set_role_permissions`, `can_i_grant_role`, `set_staff_active`, `bootstrap_first_owner`.
- API `/api/v1`: health, me, outlets, roles, role permissions, users, invite, status staf, user-outlet-roles, audit-logs — format respons konsisten, validasi Zod, cek Origin, error aman.
- Auth: login, lupa password, set password (undangan/reset), callback email, logout; middleware refresh sesi.
- UI: shell dashboard (16 menu difilter permission, drawer mobile), dashboard tanpa angka dummy, placeholder modul per phase, Settings → Outlet, User & Role, Permission role (matriks), Audit log.
- Tes: 66 unit, 120 pemeriksaan database, E2E Playwright.
- Dokumentasi lengkap + ADR 0001.

### Diverifikasi di lingkungan pengembangan
- `pnpm test:db` — 120 lulus / 0 gagal (PostgreSQL 16.15 + stub auth Supabase).
- Unit test — 66 lulus / 0 gagal (via `test:offline`; lingkungan tanpa akses instal paket).
- Typecheck inti (`tsconfig.offline.json`) bersih; seluruh aplikasi typecheck bersih terhadap shim tipe longgar; semua file TS/TSX lolos parse esbuild.

### Belum diverifikasi (perlu `pnpm install` di mesin dengan internet)
- `pnpm build`, `pnpm lint`, typecheck penuh dengan tipe asli Next/React/Supabase.
- Unit test dengan Vitest asli; E2E Playwright terhadap build berjalan.
- Login/undangan terhadap Supabase sungguhan.

### Belum dikerjakan (sengaja, phase berikutnya)
- Phase 2+: semua modul operasional (Sales, Inventory, dst.).
- Pemilih outlet yang memfilter data (menunggu data outlet-scoped di Phase 2).
- Rate limiting API, Content-Security-Policy dengan nonce, background job/outbox (Phase 5), generate tipe Supabase, upgrade ke Next 16.
