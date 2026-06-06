# AL-RISALA Restoran Menüsü

Çok dilli (Türkçe, İngilizce, Amharca, Oromo) dijital menü ve restoran yönetim sistemi. Müşteriler masa QR kodu ile menüye erişir; personel garson ve admin panelinden siparişleri takip eder.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — API sunucusunu çalıştır (port 8080)
- `pnpm --filter @workspace/restoran-menu run dev` — Frontend'i çalıştır (port 24236)
- `pnpm run typecheck` — Tüm paketlerde tip kontrolü
- `pnpm run build` — Tip kontrolü + derleme
- `pnpm --filter @workspace/api-spec run codegen` — OpenAPI şemasından hook ve Zod şemalarını yeniden oluştur
- Required env: `DATABASE_URL` — Postgres bağlantı dizisi (şu an in-memory store kullanılıyor)

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5 (in-memory store, veritabanı yok)
- Frontend: React + Vite, Tailwind CSS, TanStack Query, Framer Motion, Wouter
- Kimlik doğrulama: PIN tabanlı (admin PIN: 1234, garson PIN: 1234)
- Build: esbuild (CJS bundle)

## Where things live

- `artifacts/restoran-menu/src/` — React frontend
  - `pages/menu.tsx` — Müşteri menü sayfası (`/masa/:tableId`)
  - `pages/admin.tsx` — Admin paneli (`/admin`) — PIN: 1234
  - `pages/waiter.tsx` — Garson paneli (`/garson`) — PIN: 1234
  - `App.tsx` — Router ve Staff landing sayfası (`/`)
- `artifacts/api-server/src/routes/` — Express rotaları
  - `store.ts` — In-memory veri deposu (menü, kategoriler, masalar, ayarlar)
  - `data/initial-data.ts` — Başlangıç menü ve kategori verileri
  - `menu.ts`, `categories.ts`, `tables.ts`, `waiter-calls.ts`, `bundle.ts`, `settings.ts`, `upload.ts`, `auth.ts`
- `lib/api-spec/openapi.yaml` — OpenAPI sözleşmesi
- `artifacts/restoran-menu/public/images/` — Yüklenen görseller

## Architecture decisions

- In-memory store kullanılıyor (veritabanı yok) — sunucu yeniden başlatıldığında veriler sıfırlanır.
- PIN tabanlı kimlik doğrulama — JWT yok, basit token ("admin-token-alrisala").
- Bundle endpoint (`/api/bundle`) — müşteri menüsü için tek istekte menü + kategori + ayarlar.
- Çok dilli: tr, en, or (Oromo), am (Amharca) dil desteği.
- Resim yükleme: `artifacts/restoran-menu/public/images/` dizinine multer ile kaydedilir.

## Product

- **Müşteri Menüsü** (`/masa/:tableId`): QR kodu ile erişim, kategori filtreleme, öğe detay modalı, garson çağırma butonu.
- **Garson Paneli** (`/garson`): Gerçek zamanlı garson çağrı takibi, ses bildirimi, "Geldim" butonu.
- **Admin Paneli** (`/admin`): Menü CRUD, kategori CRUD, masa CRUD + QR kod indirme, ayarlar (restoran adı, logo, PIN değiştirme).

## User preferences

- Türkçe iletişim tercih ediliyor.

## Gotchas

- Sunucu yeniden başlatıldığında tüm veriler (eklenen menü öğeleri, masalar vb.) sıfırlanır (in-memory).
- Görsel yükleme sadece dev modunda çalışır; production'da statik dizin farklı yerde.
- Admin ve garson PIN varsayılanı "1234".

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
