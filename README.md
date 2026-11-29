# La Cafe Management System

Sistem operasional La Cafe: penjualan, inventory, purchasing, keuangan, karyawan, CRM & membership, website pelanggan, CMS, dan WhatsApp AI Bot (read-only).

> **Status: Phase 1 — Fondasi.** Autentikasi, profil, role & permission, outlet, RLS, audit log, dan shell dashboard. Modul operasional (Sales, Inventory, dst.) belum dibangun; halamannya menampilkan status "belum tersedia" tanpa angka dummy. Lihat [CHANGELOG.md](CHANGELOG.md).

## Stack

Next.js 15 (App Router) · TypeScript strict · Tailwind CSS 4 · komponen gaya shadcn/ui · React Hook Form + Zod · Supabase (PostgreSQL, Auth, RLS) · Vitest · Playwright.

## Mulai cepat (lokal)

Prasyarat: Node ≥ 20.18, pnpm 10, [Supabase CLI](https://supabase.com/docs/guides/cli), Docker.

```bash
pnpm install
supabase init            # sekali saja; membuat supabase/config.toml (folder migrations dipakai apa adanya)
supabase start           # Postgres + Auth lokal
supabase db reset        # menerapkan supabase/migrations/*
cp .env.example .env.local   # isi URL + anon key + service role key dari `supabase status`
pnpm dev
```

Buat Owner pertama (sekali):

1. Supabase Studio → Authentication → Add user (email + password), atau undang lewat email.
2. Jalankan di SQL editor (atau `psql`) sebagai service role / postgres:
   ```sql
   select public.bootstrap_first_owner('owner@lacafe.id');
   ```
   Fungsi ini menolak berjalan jika Owner sudah ada.
3. Masuk di `http://localhost:3000/admin/login`, buat outlet pertama, lalu undang staf.

## Perintah

| Perintah | Fungsi |
|---|---|
| `pnpm dev` / `build` / `start` | Next.js |
| `pnpm typecheck` | TypeScript |
| `pnpm lint` | ESLint |
| `pnpm test` | Unit test (Vitest) |
| `pnpm test:db` | Integrasi database: migrasi, RLS, audit, rollback (PostgreSQL 15+) |
| `pnpm test:e2e` | Playwright |
| `pnpm check` | typecheck + lint + unit + db |

## Struktur

```
src/
  app/
    page.tsx                 publik (website pelanggan menyusul di Phase 9)
    admin/                   aplikasi staf
      login, forgot-password, set-password, no-access, account-disabled
      (shell)/               layout dengan sidebar + permission
        dashboard, settings/{outlets,users,roles,audit}, [module] (placeholder phase berikutnya)
    api/v1/                  REST API (route handler tipis)
    auth/callback/           tautan email Supabase (invite, reset)
  services/                  aturan bisnis (tanpa dependensi framework)
  repositories/              interface + implementasi Supabase (validasi Zod)
  lib/
    api/                     handler, format respons, error, klien fetch
    rbac/                    katalog permission, evaluasi akses, navigasi
    validation/              skema Zod
    supabase/                klien server/browser/admin + middleware
  components/                ui primitives, shell, halaman settings
supabase/
  migrations/                skema + RLS (sumber kebenaran)
  rollbacks/                 skrip down untuk setiap migrasi
  tests/                     tes SQL (RLS, eskalasi, audit, RPC)
  local/supabase_stub.sql    stub auth Supabase untuk tes di Postgres biasa
tests/unit, tests/e2e
docs/                        dokumentasi lengkap
```

## Dokumentasi

[Arsitektur](docs/ARCHITECTURE.md) · [Skema database](docs/DATABASE_SCHEMA.md) · [API](docs/API_DOCUMENTATION.md) · [RBAC](docs/RBAC_MATRIX.md) · [Aturan bisnis](docs/BUSINESS_RULES.md) · [Spesifikasi WhatsApp AI](docs/WHATSAPP_AI_SPEC.md) · [Environment](docs/ENVIRONMENT_VARIABLES.md) · [Deployment](docs/DEPLOYMENT.md) · [Testing](docs/TESTING.md) · [ADR 0001](docs/adr/0001-phase1-architecture.md)
